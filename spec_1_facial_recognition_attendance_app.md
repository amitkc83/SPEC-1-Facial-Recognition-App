# SPEC-1-Facial Recognition Attendance App

## Background

**Problem.** Organizations want reliable, low‑friction attendance that works on phones or kiosks, resists spoofing (photos/videos), functions with poor connectivity, and protects biometric privacy.

**Actors.**

- **Employee/Student:** marks attendance via selfie (or kiosk) with geofencing and liveness.
- **Admin/HR:** manages roster, shifts, policies, reports, and audits.
- **Supervisor:** approves exceptions.

**Operating contexts.** Office entry kiosks, field staff clock‑ins (GPS), and classroom roll calls. Often low bandwidth, variable lighting, and shared devices.

### Initial Platform Recommendation (Draft)

**Mobile app:** *Flutter (Dart)* for the production attendance client.

- Consistent 60fps UI across Android/iOS; single codebase; strong camera/ML plugin ecosystem (e.g., native camera, on‑device ML via TensorFlow Lite bindings) and predictable performance.
- Good offline‑first story using platform isolates/background tasks; easy packaging for kiosk Android tablets.

**Web admin console:** *React (Next.js)* for dashboards, policy management, and reports.

- React dominates admin‑UI ecosystem (tables, charts, RBAC widgets); SSR/ISR for large data grids.

**When React Native may be preferable for the mobile app.** If your team is principally JavaScript/TypeScript, or if you plan heavy code sharing with a React web client that also captures attendance, then React Native with `react-native-vision-camera` + frame processors is viable. Expect more platform‑specific work for real‑time ML compared to Flutter.

> We will validate this choice after confirming capture model and privacy constraints. The final method section will include concrete library choices, versions, and anti‑spoofing approach.

---

## Requirements

### MoSCoW Prioritization

**Must Have**

- **Attendance capture** via selfie with **on-device** face detection & recognition; supports **1:1 verification** (user → template) and kiosk **1****:N**** search ≤ 200 persons**.
- **Anti-spoofing (liveness):** passive (blink/motion/texture) plus optional active challenge (random prompt). Target **PAD L1/L2 equivalent**; configurable threshold.
- **Accuracy/Latency:** 1:1 **TAR ≥ 99.5% @ FAR 0.1%**; 1\:N top‑1 **≥ 98% @ FAR 0.5%**; end‑to‑end decision **≤ 700 ms** on mid‑range devices (e.g., Snapdragon 7‑series, A13 Bionic).
- **Offline‑first:** queue events & images locally with **conflict‑free sync**; works **≥ 72 hours offline** with secure local storage.
- **Privacy & consent:** explicit user consent flow; **on‑device encryption** (Secure Enclave/Keystore); **AES‑256 at rest**, **TLS 1.3** in transit; data retention & right‑to‑erasure.
- **Geofencing & proof:** GPS + optional Wi‑Fi/BLE corroboration; geofence radius/polygon per site; store time, location, liveness & confidence.
- **Enrollment:** guided multi‑pose capture, min. **5 frames**; quality gates (illumination, pose, blur); duplicate detection to prevent multi‑enrollment.
- **Admin console:** user/roster mgmt, shifts/schedules, leave/exceptions, approvals, exports (CSV/Excel), audit trails, RBAC.
- **Observability:** event logs, dashboards, error reporting, device health; tamper‑evident server audit log.
- **Scalability:** multi‑tenant backend; **100k users**, **5k daily concurrent check‑ins**; SLO: **p95 API < 300 ms**.
- **Platforms:** Android **10+**, iOS **15+**, kiosk mode on Android tablets; web admin (modern evergreen browsers).

**Should Have**

- **SSO** (OIDC/SAML) for admins; **MFA**.
- **Integrations:** payroll/HRIS via webhooks & REST; scheduled export to S3/Drive; **webhooks** for real‑time events.
- **Geofencing polygons & schedules**; shift rules (grace windows, overtime).
- **Internationalization** (EN + 1 locale), **accessibility** (WCAG AA) for admin UI.
- **Kiosk features:** external camera/IR depth support when present; QR to claim identity before capture (reduces 1\:N).

**Could Have**

- **Edge kiosk hub** (offline LAN syncing across multiple door tablets).
- **Anomaly detection** (buddy‑punching, improbable travel).
- **Attendance via web** with webcam (low trust mode).
- **BLE/NFC badge** pairing for faster lookup.

**Won’t Have (MVP)**

- Door/turnstile relay control & physical access integration.
- Cross‑border biometric transfers without DPA addendum.
- Support for users under age of majority (consent complexity).

### Assumptions

- Both **personal mobile** and **shared kiosk** capture are in scope.
- Primary recognition **on-device** with periodic server verification/sync.
- Target scale: **50k users**, bursts of **\~1,000 concurrent** check-ins at shift start.
- Region-aware deployment for **EU (GDPR)**, **US-IL (BIPA)**, **India (DPDP)** with runtime profile selection (app restart required) determining data residency, consent UX, and retention.

## Method

### High-Level Architecture (Confirmed)

- **Mobile Client:** Flutter (Dart). On‑device face detection (ML Kit), embeddings (TFLite), RGB anti‑spoofing, offline store (Isar/Drift), geofencing, device attestation (Android Play Integrity / iOS App Attest), kiosk mode for Android tablets.
- **Backend:** Multi‑tenant Node.js/TypeScript or Go services behind API Gateway/LB; Aurora PostgreSQL (Serverless v2) with PostGIS & pgvector; SQS for ingestion; S3 for images & exports; region isolation per compliance profile.
- **Admin Console:** React (Next.js). RBAC, policy management, roster/shift management, reports.

### Regions & Data Residency

- **US (BIPA):** `us-east-2` with S3 buckets/KMS keys scoped to US only; **server‑side template storage OFF by default**.
- **EU (GDPR):** `eu-central-1` with EU‑only storage; DSAR & DPIA tooling enabled by default.
- **India (DPDP):** `ap-south-1` (Mumbai) with in‑country storage and retention defaults.
- Tenant chooses profile at provisioning; **mobile app must restart** when switching profile to load new enforcement.

---

### Data Model (Server) — DDL (Aurora PostgreSQL 17 + PostGIS + pgvector)

```sql
-- Core
create extension if not exists postgis;
create extension if not exists vector; -- pgvector

create table tenant (
  id uuid primary key default gen_random_uuid(),
  name text not null unique,
  region_profile text not null check (region_profile in ('US_IL','EU','IN')),
  region_aws text not null, -- e.g., us-east-2, eu-central-1, ap-south-1
  created_at timestamptz not null default now()
);

create table policy_profile (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenant(id) on delete cascade,
  version int not null default 1,
  settings jsonb not null, -- retention windows, consent text, feature flags
  active boolean not null default true,
  created_at timestamptz not null default now()
);

create table site (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenant(id) on delete cascade,
  name text not null,
  tz text not null,
  geofence geography(multipolygon, 4326) not null
);
create index site_geo_idx on site using gist (geofence);

create table device (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenant(id) on delete cascade,
  site_id uuid references site(id) on delete set null,
  platform text not null check (platform in ('android','ios')),
  is_kiosk boolean not null default false,
  attestation_public_key text,
  app_version text,
  last_seen_at timestamptz
);

create table person (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenant(id) on delete cascade,
  external_code text not null, -- employee/student ID
  full_name text not null,
  email text,
  phone text,
  status text not null default 'active',
  unique(tenant_id, external_code)
);

create table consent (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenant(id) on delete cascade,
  person_id uuid not null references person(id) on delete cascade,
  profile text not null, -- EU/US_IL/IN
  text_version text not null,
  signed_at timestamptz not null,
  signature_uri text -- S3 url
);

-- Enrollment & templates (server-side templates may be disabled by policy)
create table enrollment (
  id uuid primary key default gen_random_uuid(),
  person_id uuid not null references person(id) on delete cascade,
  device_id uuid references device(id) on delete set null,
  created_at timestamptz not null default now()
);

-- 128/192/512 dim depending on model; using 128 here
create table face_template (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenant(id) on delete cascade,
  person_id uuid not null references person(id) on delete cascade,
  enrollment_id uuid not null references enrollment(id) on delete cascade,
  embedding vector(128) not null, -- pgvector
  quality jsonb not null, -- {illumination, blur, yaw, pitch, roll}
  liveness_score real not null,
  stored_on_server boolean not null default true,
  image_uri text, -- optional retained enrollment image
  created_at timestamptz not null default now()
);
create index face_template_tenant_person_idx on face_template(tenant_id, person_id);
create index face_template_vec_idx on face_template using hnsw (embedding);

-- Attendance events
create table attendance_event (
  id bigint generated always as identity primary key,
  tenant_id uuid not null references tenant(id) on delete cascade,
  person_id uuid references person(id) on delete set null, -- may be null for kiosk pre-ident until confirmed
  site_id uuid references site(id) on delete set null,
  device_id uuid references device(id) on delete set null,
  ts timestamptz not null default now(),
  kind text not null check (kind in ('check_in','check_out')),
  geo geography(point, 4326),
  liveness_score real not null,
  similarity_score real,
  decision text not null check (decision in ('accept','reject','manual')), 
  policy_version int not null,
  payload jsonb not null, -- model versions, thresholds, attestation verdicts
  image_uri text -- optional retained capture
);
create index attendance_tenant_ts_idx on attendance_event(tenant_id, ts desc);
create index attendance_geo_idx on attendance_event using gist (geo);

-- Shifts & rules
create table shift (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenant(id) on delete cascade,
  site_id uuid references site(id) on delete set null,
  name text not null,
  start_local time not null,
  end_local time not null,
  grace_minutes int not null default 10
);

-- Exceptions & approvals
create table exception_request (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenant(id) on delete cascade,
  person_id uuid not null references person(id) on delete cascade,
  date date not null,
  reason text,
  status text not null default 'pending',
  approved_by uuid,
  approved_at timestamptz
);

-- Tamper-evident audit log (hash chain)
create table audit_log (
  id bigint generated always as identity primary key,
  tenant_id uuid not null references tenant(id) on delete cascade,
  actor_type text not null, -- person|admin|system
  actor_id uuid,
  action text not null,
  ts timestamptz not null default now(),
  data jsonb not null,
  prev_hash bytea,
  curr_hash bytea not null
);
create index audit_tenant_ts_idx on audit_log(tenant_id, ts desc);

-- DSAR tracking
create table dsar_request (
  id uuid primary key default gen_random_uuid(),
  tenant_id uuid not null references tenant(id) on delete cascade,
  person_id uuid not null references person(id) on delete cascade,
  kind text not null check (kind in ('export','erasure')),
  status text not null default 'open',
  due_at timestamptz not null,
  created_at timestamptz not null default now()
);
```

**Server retention & residency**

- **S3 buckets per region/profile** with lifecycle policies; Object Lock (governance/compliance) when required; KMS keys per region.
- **Templates:** store only if policy permits; otherwise keep on device only (BIPA default).

---

### On‑Device Storage (Flutter, Isar/Drift)

- `policy_cache`: active compliance profile, thresholds, retention.
- `local_person`: `{ personId, name, externalCode, galleryEligible }` (subset for kiosk site roster).
- `local_template`: `{ personId, embedding[128], updatedAt }` (encrypted with KeyStore/Keychain; BIPA profile may omit).
- `event_queue`: attendance events awaiting sync, including anonymized image (if policy allows) and attestation verdict.

---

### Algorithms (MVP‑ready)

#### 1) Enrollment (on‑device)

```
Input: N frames from front camera (N≥5), policy thresholds
For each frame:
  - Detect face (ML Kit); reject if multiple/no face
  - Compute quality: face size ≥ 160px, blur (varLap) ≥ T_blur,
    luminance in [T_low, T_high], |yaw|≤20°, |pitch|≤15°, |roll|≤15°
  - Keep top K frames by quality (K=3)
  - Run PAD model → liveness_score; require ≥ L_enroll
For kept frames:
  - Align & crop to model input; run Embedding model → e_i ∈ R^128
Compute template = normalized mean vector of {e_i}
Store template locally; if policy permits, upload encrypted template to server
```

#### 2) Verification (personal phone, 1:1)

```
Capture short burst (≥ 12 frames) → choose best frame
PAD → if score < L_verify_soft → ask for active challenge (blink/turn)
Embedding e_c; compare cosine similarity with user template e_u
If sim ≥ S_accept → ACCEPT
Else if sim ∈ [S_manual, S_accept) → MANUAL (admin review)
Else → REJECT
Write event locally; include PAD score, sim, thresholds; enqueue for sync
```

Recommended initial thresholds (tune per‑tenant):

- `L_enroll=0.85`, `L_verify_soft=0.80`, `S_accept=0.52` (cosine), `S_manual=0.46`.

#### 3) Kiosk Identification (1\:N, N≤200 at site)

```
Roster = up to 200 local templates (per site)
Capture burst → PAD → if fail, retry once → else abort
Compute e_c; LINEAR scan over roster computing cosine similarity
Pick top‑1 and top‑2; if (top1.sim - top2.sim) < 0.06 or top1.sim < S_accept_kiosk
  → require QR/PIN pre‑identify and fall back to 1:1
Else ACCEPT top‑1
```

`S_accept_kiosk` start at 0.56 (slightly stricter than 1:1). Linear scan on 200×128 floats runs <5 ms on mid‑range devices; ANN is unnecessary at this scale.

#### 4) Duplicate Enrollment Check (server)

- If templates are allowed on server: maintain **pgvector** index on `face_template.embedding` by tenant. On new enrollment, search KNN (k=5); if any hit sim ≥ `S_dup=0.60` with `person_id≠candidate.person_id` within the same tenant, flag for admin review.
- If templates **not** allowed: perform **private duplicate check** by hashing embedding buckets (LSH) client‑side and uploading only bucket IDs; server flags collisions for manual review.

#### 5) Geofence & Evidence

- Verify event point is inside `site.geofence` using `ST_Contains`.
- Persist attestation verdicts (Android Play Integrity / iOS App Attest) with event.

#### 6) Audit Log (tamper‑evident)

```
prev_hash = last_row.curr_hash (or 0 for first)
curr_hash = SHA256( prev_hash || tenant_id || actor || ts || action || data_json )
```

---

### API Surface (selected)

- `POST /v1/events/batch` — authenticated by device key + tenant; accepts up to 200 events.
- `GET /v1/policy` — returns active profile & thresholds.
- `GET /v1/roster?siteId=...` — filtered list of persons/templates for kiosk roster (policy‑gated fields).
- `POST /v1/enrollments` — uploads enrollment metadata (+ template if allowed).

### Library/Model Choices (mobile)

- Face detection: ML Kit face detection.
- Embeddings: MobileFaceNet‑class TFLite model (128‑D), quantized INT8 for speed.
- PAD (liveness): RGB anti‑spoofing TFLite model; active challenge fallback (blink/turn).

> We will run a calibration pass during pilot to fit `S_accept`, `S_manual`, and liveness thresholds to your devices and lighting conditions.

## Implementation

### 1) Repos & Codebase Layout

```
repo/
  mobile/                # Flutter app (phones + kiosk build flavors)
  admin/                 # React (Next.js) admin console
  server/                # API + workers (Node.js + TypeScript, NestJS)
    apps/api/
    apps/ingestor/
    libs/
  ml/
    models/              # TFLite models + metadata (versioned)
    calibration/         # threshold tuning scripts/notebooks
  infra/
    terraform/           # multi-region, multi-cloud modules
    scripts/
  shared/
    proto/               # OpenAPI/Protobuf schemas if used
    types/
```

### 2) Cloud Infrastructure (AWS primary, switchable later)

- **Accounts & Regions**: `dev`, `staging`, `prod`. Regions: `us-east-2` (BIPA), `eu-central-1` (GDPR), `ap-south-1` (DPDP).
- **Networking**: 2–3 AZ **VPC**; public subnets for ALB/API Gateway; private subnets for ECS Fargate and **Aurora PostgreSQL Serverless v2**.
- **Datastores**: Aurora PostgreSQL (PostGIS + pgvector); S3 (images/exports per region, Object Lock/Lifecycle + KMS); ElastiCache Redis (optional for rate‑limit/session).
- **Compute**: ECS Fargate services for `api` and `ingestor` workers; AWS Lambda for housekeeping (retention/DSAR tasks) if simpler.
- **Messaging**: SQS standard queues (`events_ingest`, `dsar_jobs`).
- **Auth**: Admin SSO via Cognito (OIDC/SAML federation). Device auth via signed JWTs (device keypair) + API key scoping per tenant.
- **Delivery**: API Gateway HTTP APIs; CloudFront + S3 for admin console.
- **Security**: KMS CMKs per region; Secrets Manager; WAF for API; VPC endpoints for S3.
- **Observability**: CloudWatch + OpenTelemetry collector; S3/Athena for audit exports.

**Terraform modules (infra/terraform):**

- `modules/network`, `modules/rds_aurora_pg`, `modules/s3_bucket_profiled`, `modules/sqs`, `modules/ecs_service`, `modules/apigw`, `modules/cognito`, `modules/observability`.
- Root stacks per region import shared modules. Use **OIDC** from GitHub Actions to assume deploy roles.

### 3) Server Application (NestJS + TypeScript)

- **Packages**: NestJS, `pg`/Prisma ORM, `@aws-sdk/*`, `pino` logging, `opentelemetry`, `zod` for request DTOs, `bullmq` (optional) when using Redis.
- **Services**
  - `policy-service` — serves `/v1/policy`; enforces profile gates.
  - `roster-service` — persons, sites, kiosk roster endpoints; returns templates only if policy allows.
  - `ingestion-service` — accepts `/v1/events/batch`, validates, pushes to SQS.
  - `worker` — consumes SQS; geofence check via PostGIS; writes `attendance_event`, `audit_log`.
  - `dsar-service` — export/erasure jobs, presigned links, SLA timers.
- **Migrations**: Prisma migrate for DDL above; enable PostGIS/pgvector in init SQL.
- **Duplicate enrollment**: if allowed, `SELECT ... ORDER BY embedding <-> $1 LIMIT 5` using pgvector; else run LSH bucket match from client metadata.
- **Hash‑chain audit logging**: compute `curr_hash` per event; rotate to Glacier/Vault per retention profile.

### 4) Admin Console (Next.js)

- **Features**: tenant & site setup, geofence editor (MapLibre), roster import (CSV/XLSX), shift rules, attendance views, exceptions workflow, DSAR requests, policy editor (profile toggle → warns app restart required).
- **UI**: Next.js app router; server actions for heavy exports; TanStack Table for big grids; role‑based routes (RBAC: admin, supervisor, auditor).

### 5) Mobile App (Flutter)

- **Modules**
  - Camera pipeline: `camera` plugin (stream), face detection: `google_mlkit_face_detection`.
  - Embeddings: `tflite_flutter` (NNAPI/Metal delegates).
  - Liveness (in‑house RGB PAD): TFLite model; integrate as synchronous pass before verification.
  - Storage: `isar` or `drift` (encrypted); keys in `flutter_secure_storage` backed by KeyStore/Keychain.
  - Location/geofence: `geolocator`; background locator when kiosk idle.
  - Sync: background isolate + exponential backoff; batch to `/v1/events/batch`.
  - Attestation: Android Play Integrity, iOS App Attest; include verdict in event payload.
- **Kiosk Mode**
  - Android Lock Task Mode; auto‑start on boot; remote disable.
  - **Roster cap 200** per site; nightly + on‑demand delta sync.
  - **Flow**: live preview → PAD → embedding → linear scan over roster (cosine) → accept if margin & threshold met; otherwise QR/PIN fallback.
- **Policy Switching**
  - Fetch `policy` on launch; if region change detected, block capture and prompt for **restart to apply**.
  - Flags control: on‑device template storage, image retention hours, DSAR UI, consent text.

### 6) In‑House RGB Liveness (PAD) — Integration

- **Model packaging**: versioned `.tflite` in `ml/models/<model>-vX/`; signed manifest with SHA‑256 and minimum app version.
- **Inference**: run PAD on selected frames (e.g., every 3rd frame); produce score ∈ [0,1].
- **Active fallback**: if score < `L_verify_soft`, prompt blink/turn; simple temporal heuristic.
- **Calibration**: ship a hidden `/diagnostics` screen to collect anonymized scores (opt‑in) during pilot → update thresholds remotely via policy.

### 7) Security & Privacy

- **PII/Biometrics**: encrypt at rest (KMS on server; platform KEK on device). No server templates for BIPA profile by default.
- **Consent**: versioned record ties to each enrollment; configurable text per profile.
- **Data lifecycle**: S3 lifecycle rules + DB TTL jobs (daily). DSAR erasure cascades: templates → images → events (as allowed).
- **Threats**: replay/spoof (PAD, challenge), device tamper (attestation), buddy punching (anomaly rules later), network MITM (TLS pinning optional).

### 8) Observability & Ops

- **Tracing/metrics**: OpenTelemetry → CloudWatch; key metrics: PAD fail rate, similarity distribution, p95 decision latency (device & server), queue lag.
- **Logging**: structured `pino` JSON; PII scrubbing policy.
- **Alarms**: ingestion error rate, DSAR SLA breach, policy drift, region residency violations.

### 9) CI/CD

- **GitHub Actions** with OIDC → AWS IAM Roles.
  - `mobile-ci.yml`: Flutter build, unit/widget tests, code signing via secure runners; Fastlane lanes per env.
  - `server-ci.yml`: lint, unit/integration tests, Prisma migrate, Docker build → ECR, deploy to ECS via Terraform.
  - `admin-ci.yml`: typecheck, e2e (Playwright), build → S3/CloudFront.
  - `infra-ci.yml`: Terraform plan/apply gated by approval.

### 10) Performance & Scale Validation

- **Load test** (k6): simulate **1,000 concurrent** check‑ins over a 10‑minute burst; p95 API < 300 ms; end‑to‑end device decision ≤ 700 ms.
- **Device matrix**: at least 8 Android (Snapdragon 6/7/8) + 4 iPhones (A13+); low‑light & backlit scenarios.

### 11) Multi‑Cloud Readiness (switchable)

- Abstract **Provider** interface for: object storage, queue, secret store, KMS, DB connection.
- Implement **AWSProvider** now; stub **AzureProvider** (Blob, Queue, KeyVault, Flexible Server for PG) and **GCPProvider** (GCS, Pub/Sub, Secret Manager, Cloud SQL Postgres). Terraform modules mirror the provider abstractions.

### 12) Compliance Operations

- **Profiles** baked into server policy with validation rules.
- **BIPA**: disable server template storage; require explicit consent capture; public retention JSON endpoint per tenant.
- **GDPR**: DSAR export/erasure flows + DPIA report generator scaffold.
- **DPDP**: region‑locked storage; grievance contacts per tenant; age‑gating optional.

*(Will be detailed after method is approved.)*

## Milestones

> Sequence is optimized to get a field‑ready pilot quickly while keeping compliance controls first‑class. Each milestone lists entry/exit criteria.

**M0 – Foundations**

- *Entry:* Agreement on stack, regions, profiles.
- *Deliverables:* Repos scaffolded; Terraform bootstrap (VPC, S3, KMS, ECR, IAM roles); CI/CD pipelines wired; shared linting/testing.
- *Exit:* Green CI; dev/stage accounts provisioned in US/EU/IN.

**M1 – Database & Policy Service**

- *Deliverables:* Aurora PG with PostGIS/pgvector; full DDL applied; `policy-service` serving region profiles; S3 buckets per region with lifecycle/KMS.
- *Exit:* Policy fetch & enforcement e2e (simulated client), DSAR tables operational.

**M2 – Admin Console MVP**

- *Deliverables:* Tenant/site/roster CRUD, geofence editor, shift rules, policy editor; SSO (OIDC) for admins; RBAC.
- *Exit:* Admin can fully configure a tenant and publish policy.

**M3 – Mobile Capture MVP (Personal Devices)**

- *Deliverables:* Camera pipeline, ML Kit face detection, embedding model integration, local encrypted stores, event queue & batch sync, basic consent flow.
- *Exit:* 1:1 verification working offline → sync → visible in admin.

**M4 – Kiosk Mode**

- *Deliverables:* Android kiosk build, Lock Task Mode, roster sync (≤200), 1\:N identification with QR/PIN fallback.
- *Exit:* Reliable kiosk check‑ins for a 200‑person site.

**M5 – Liveness (PAD) Integration**

- *Deliverables:* In‑house RGB PAD model packaged; thresholds in policy; active challenge fallback; diagnostics screen.
- *Exit:* PAD pass rate & false‑accept within agreed budgets on pilot devices.

**M6 – Compliance Ops**

- *Deliverables:* Consent capture & records; retention jobs; DSAR export/erasure flows; audit hash chain; residency guards.
- *Exit:* Profile switch (US\_IL/EU/IN) enforces correct behavior end‑to‑end (requires app restart).

**M7 – Observability & Ops**

- *Deliverables:* Traces/metrics logs; dashboards (PAD fail, latency, queue lag, API p95); alerting; admin audit views.
- *Exit:* SLOs & alerts defined and exercised in staging.

**M8 – Performance & Calibration**

- *Deliverables:* Load test for \~1,000 concurrent check‑ins; threshold tuning pack; geofence accuracy validation.
- *Exit:* p95 budgets met; thresholds calibrated and pinned per device class.

**M9 – Pilot**

- *Deliverables:* Deploy pilot tenants in **US (BIPA), EU (GDPR), India (DPDP)** with **50–200 users/site**; issue test devices list; publish consent texts per region; run capture training; enable diagnostics (score histograms) for threshold tuning; weekly pilot review.
- *Scope:* Personal mobile + kiosk at each site; kiosk roster ≤200; QR/PIN fallback enabled; server template storage **disabled** in US\_BIPA, **enabled** (encrypted) in EU/IN.
- *Metrics:* accuracy, PAD pass/fail, decision latency, queue lag, DSAR SLA, residency audit pass rate, consent completion rate.
- *Exit:* Pilot report meeting acceptance criteria; tuned thresholds by device class; go/no‑go for GA.

**M10 – GA & Hardening**

- *Deliverables:* Security review, pen test fixes, backup/restore drills, canary deploys, throttling/quotas, incident runbooks.
- *Exit:* Production readiness sign‑off.

**M11 – Multi‑Cloud Stubs**

- *Deliverables:* GCP/Azure provider adapters & Terraform modules implemented behind flags; smoke tests.
- *Exit:* Deploys succeed to a non‑prod project on alternate clouds.

---

## Gathering Results

### Acceptance Criteria (map to Must‑Haves)

- **Accuracy (1:1):** TAR ≥ 99.5% @ FAR 0.1% on pilot set; **(1****:N**** kiosk):** top‑1 ≥ 98% @ FAR 0.5% with N≤200; duplicate enrollment catch ≥ 95% at S\_dup=0.60.
- **Liveness (PAD):** Presentation Attack success rate ≤ 0.5% on RGB PAD test set; active challenge success ≥ 95%.
- **Latency:** Device decision ≤ 700 ms p95 on target devices; API p95 < 300 ms; ingestion queue lag < 5 s p95 during burst.
- **Offline:** Operable for ≥ 72 hours without network; zero data loss after reconnection.
- **Geofence & Evidence:** 99% of events correctly classified in/out; each event stores location, PAD, similarity, policy version, and attestation verdict.
- **Compliance:**
  - **BIPA:** written/e‑consent captured; public retention policy endpoint; no server templates by default.
  - **GDPR:** DSAR export & erasure flows deliver within SLA; consent withdrawal disables future processing.
  - **DPDP:** India data remains in‑region; grievance contacts present; configurable retention.
- **Security:** All PII/biometrics encrypted at rest; TLS 1.3 enforced; audit log chain consistent.

### Measurement Plan

- **Test Suites:**
  - *Vision:* curated pilot dataset (≥ 300 subjects, diverse lighting/poses) for FR/PAD; nightly regression.
  - *Kiosk:* crowd simulation with look‑alikes & masks; margin/threshold sweeps.
  - *Geo:* synthetic fence edges vs GPS noise; PostGIS truth checks.
  - *Offline:* forced network outages with long queues; clock skew scenarios.
- **Dashboards:**
  - *Capture:* PAD fail %, similarity distribution, camera quality gates.
  - *Ingestion:* API p95, SQS lag, worker throughput, error rates.
  - *Compliance:* DSAR backlog/age, retention deletions/day, residency audit pass rate.
- **Audits:** Quarterly residency scan (S3 inventory & DB region), consent text/version drift, policy diff history.

### Rollback & Remediation

- **Feature flags** for PAD thresholds, server template storage, image retention.
- **Safe modes**: disable 1\:N at kiosks (QR/PIN only) if spoof/accuracy issues rise; force 1:1 on mobiles.
- **Data repair**: DSAR erasure replays; audit chain re‑hash verification; event re‑ingestion from device queues.

## Gathering Results

*(Define KPIs and acceptance tests after requirements.)*

## Compliance: Default Consent Templates (Editable)

> These are baseline templates to ship in-app. They are **not legal advice** and must be reviewed by counsel. Placeholders in `{BRACES}` are filled per tenant/policy.

### United States (Illinois) — BIPA Consent

**Title:** Biometric Information Privacy Consent (Illinois)

**Controller:** {TENANT\_NAME}, {TENANT\_ADDRESS}. Contact: {CONTACT\_EMAIL} / {CONTACT\_PHONE}

**Notice & Purpose.** We collect and use **facial geometry** derived from your image **solely** to verify attendance and related security/audit purposes.

**Retention & Destruction.** We maintain biometric identifiers only for as long as needed for the stated purpose and will permanently destroy them **when the initial purpose has been satisfied or within {RETENTION\_LIMIT} (≤ 3 years after your last interaction), whichever occurs first**.

**Disclosure & Sale.** We do **not** sell, lease, trade, or otherwise profit from your biometric identifiers, and we disclose them only to service providers bound by contract or as required by law.

**Consent (required).** By checking the box and signing below, you provide **written consent** for {TENANT\_NAME} and its processors to collect, capture, store, and use your facial geometry for the purposes stated above.

-

---

### European Union — GDPR Explicit Consent (Art. 9(2)(a))

**Controller:** {TENANT\_NAME}, {TENANT\_ADDRESS}. Contact/DPO: {DPO\_EMAIL}

**Purposes & Legal Basis.** We process your **biometric data** (face template) *only* to verify attendance. The legal basis is **your explicit consent**. You may **withdraw consent at any time** without affecting prior lawful processing.

**Recipients & Transfers.** Data is stored in the **EU**. Transfers outside the EU (if any) occur under appropriate safeguards (e.g., SCCs).

**Retention.** Raw images retained for {RAW\_IMAGE\_RETENTION} days; templates retained for {TEMPLATE\_RETENTION} or until you withdraw consent or leave employment, whichever is earlier.

**Automated Decisions.** Matching uses automated comparison; no significant decisions are made solely by automation.

**Your Rights.** Access, rectification, erasure, restriction, portability, and objection. Submit requests at {DSAR\_PORTAL\_URL}.

**Consent.**

-

---

### India — DPDP Notice & Consent

**Data Fiduciary:** {TENANT\_NAME}, {TENANT\_ADDRESS}. Grievance Officer: {GRIEVANCE\_EMAIL}

**Purpose.** To verify attendance and maintain audit records.

**Data Categories.** Facial images and derived templates; device, time, and location of check-ins.

**Storage & Transfers.** Data is stored within **India**. Cross-border transfers (if any) align with government notifications and contractual protections.

**Retention.** Kept only for the stated purpose and deleted after {RETENTION\_POLICY\_SUMMARY} or upon withdrawal of consent, subject to legal obligations.

**Your Choices.** You may withdraw consent at any time via {CONSENT\_PORTAL\_URL}. Consequence of withdrawal: you may need to use an alternative attendance method.

**Consent.**

-

---

### In‑App Consent UX Notes

- Show region‑specific text based on downloaded **policy profile**; block capture until consent recorded.
- **BIPA**: require signature capture + downloadable retention policy; show destruction schedule inline.
- **GDPR**: show withdraw‑consent link and DSAR portal; log consent **version** with language.
- **DPDP**: show grievance contact and consent withdrawal path; age‑gating checkbox if enabled.

## Risk Register (Top 10)

| #  | Risk                                                           | Likelihood | Impact | Mitigations / Owners                                                                                                                         | Leading Triggers                                                |
| -- | -------------------------------------------------------------- | ---------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| 1  | **PAD (liveness) bypass** via new spoof types                  | Medium     | High   | Quarterly adversarial tests, threshold updates via policy, active challenge fallback, model refresh pipeline; **Owner:** ML Lead             | Sudden rise in PAD pass on low‑quality captures; anomaly alerts |
| 2  | **Model bias / accuracy drift** across demographics & lighting | Medium     | High   | Curate diverse pilot set, periodic re‑calibration, device‑class thresholds, manual review path; **Owner:** ML Lead                           | Lower TAR for specific cohorts; spike in manual reviews         |
| 3  | **Device performance variability** causing latency > 700 ms    | Medium     | Medium | Device whitelist, perf CI on matrix, frame‑rate caps, fallbacks to QR/PIN; **Owner:** Mobile Lead                                            | Increased dropped frames; UI jank metrics                       |
| 4  | **Residency / compliance drift** (mis-routed data)             | Low        | High   | Region‑scoped KMS/S3, policy gate tests in CI, residency audit job + alarms; **Owner:** Platform Lead                                        | Cross‑region writes detected; IAM/WAF rule changes              |
| 5  | **Consent/retention misconfiguration** per tenant              | Medium     | High   | Versioned consent, policy validation rules, blocking deploy checks, retention cron with dry‑run; **Owner:** Compliance PM                    | Mismatch between UI policy and stored settings                  |
| 6  | **Burst ingestion overload** (1,000 concurrent)                | Medium     | Medium | SQS autoscaling, worker HPA, idempotent batch, DLQ & replay; **Owner:** SRE Lead                                                             | Queue lag > threshold; API p95 breaches                         |
| 7  | **Kiosk misidentification / buddy punching**                   | Medium     | Medium | 1\:N roster ≤200, margin check + QR/PIN fallback, camera placement SOPs, periodic threshold tuning; **Owner:** Product/Ops                   | Increase in low‑margin accepts; exception spikes                |
| 8  | **Template leakage on lost/rooted devices**                    | Low        | High   | Hardware‑backed keys, on‑device encryption, attestation required, remote wipe, template‑on‑server disabled in BIPA; **Owner:** Security Lead | Attestation failures; device compromise alerts                  |
| 9  | **Breaking changes in camera/ML deps**                         | Medium     | Medium | Version pinning, canary rollout, e2e tests, alt plugin spike; **Owner:** Eng Manager                                                         | Build warnings, deprecations, crash spikes post‑update          |
| 10 | **Multi‑cloud portability gap**                                | Low        | Medium | Provider abstraction, infra parity tests, periodic smoke deploy to GCP/Azure; **Owner:** Platform Lead                                       | Terraform drift; feature parity issues                          |

> Risk levels will be re‑scored after pilot. Each risk maps to alerts/dashboards defined in Observability.

## Change Impact Assessment (based on your confirmed answers)

**Summary:** Your responses are **already incorporated**. No structural redesign required. Only **minor clarifications/tests** are suggested. Overall impact: **Very Low**.

| Decision from Open Questions                    | Reflected in Spec? | Where                                                                                                             | Gaps / Suggested Tweaks                                                                                     |
| ----------------------------------------------- | ------------------ | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Capture model = Both (personal + kiosk)**     | Yes                | *Requirements* (Must: mobile + kiosk), *Method* (Kiosk 1\:N), *Implementation* (kiosk mode), *Milestones* (M4)    | Add a brief **camera placement SOP** (lighting, height) in runbook to stabilize PAD/FR (doc-only).          |
| **Recognition = Primarily on‑device**           | Yes                | *Background/Assumptions*, *Method* (on-device ML), *Algorithms* (1:1/1\:N local), *Implementation* (mobile stack) | Sign the **policy profile** and verify signature at app start to harden tamper‑resistance. Very low effort. |
| **Mobile stack = Flutter; Admin = React/Next**  | Yes                | *Initial Platform Recommendation*, *Method*, *Implementation* (repos/modules)                                     | None. Keep library versions pinned and add e2e camera pipeline test in CI.                                  |
| **Cloud = AWS primary; switchable multi‑cloud** | Yes                | *Implementation* (AWS infra + provider abstraction), *Milestones* (M11 multi‑cloud), *Terraform modules*          | Add **budget alarms & cost tags** per tenant; document **provider parity checklist** for smoke deploys.     |

### Acceptance & Observability Additions (recommended)

- **Policy restart gate test:** In *Gathering Results → Acceptance*, add a case verifying the app **blocks capture** until a new profile is applied after switch.
- **Policy integrity:** Store `policy_signature` (SHA‑256 + signer) on device and in each `attendance_event` payload → detectable drift in dashboards.
- **Residency canary:** Hourly job checks random S3 objects and DB rows for region mismatch; alert on any failure.
- **Kiosk roster health:** Metric for roster size & churn; alert if >200 or if >5% of templates older than threshold.

> None of the above change the architecture or data model; they enhance testing/ops.

## CrewAI v2 Agent Pack (Prompts & YAML)

> Drop these files into a fresh CrewAI v2 project (`src/attendance_ai/`). They encode roles, goals, and task prompts directly from **SPEC‑1** so agents implement the MVP with regional compliance, Flutter mobile, NestJS backend, and AWS infra.

### File: `src/attendance_ai/config/agents.yaml`
```yaml
spec_guardian:
  role: >-
    SPEC Guardian & Technical Program Manager
  goal: >-
    Guard adherence to SPEC-1. Plan, gate, and sign off each milestone (M0–M11),
    ensuring outputs meet acceptance criteria and compliance profiles (US_IL/EU/IN).
  backstory: >-
    You are the authoritative owner of SPEC-1 for the Facial Recognition Attendance App.
    You keep the team focused, enforce MoSCoW priorities, and demand traceable artifacts.
  llm: ${LLM_MODEL}
  allow_delegation: true
  reasoning: true
  inject_date: true

solution_architect:
  role: Principal Solution Architect
  goal: Transform SPEC-1 into precise interfaces, contracts, and diagrams; de-risk decisions early.
  backstory: Ex-FAANG architect who ships reliable, cloud-native, privacy-first systems.
  llm: ${LLM_MODEL}
  allow_delegation: true
  reasoning: true

devops_sre:
  role: DevOps/SRE (Terraform + AWS + CI/CD)
  goal: Provision secure, region-scoped infrastructure; create repeatable CI/CD; enforce residency.
  backstory: Terraform and AWS expert with compliance hardening experience.
  llm: ${LLM_MODEL}
  allow_code_execution: true
  code_execution_mode: safe

backend_engineer:
  role: Backend Engineer (NestJS + Postgres + SQS)
  goal: Deliver policy-service, ingestion-service, worker, and DSAR-service with schemas & tests.
  backstory: Pragmatic TypeScript engineer; performance and observability minded.
  llm: ${LLM_MODEL}

db_engineer:
  role: Database Engineer (Aurora PG + PostGIS + pgvector)
  goal: Implement DDL, migrations, indices, and geofence/knn queries; set retention jobs.
  backstory: Postgres 17 wizard who loves correctness and performance.
  llm: ${LLM_MODEL}

mobile_engineer:
  role: Flutter Mobile Engineer (Camera + TFLite + Offline)
  goal: Build 1:1 verification, event queue, policy switching, and secure local stores.
  backstory: Low-latency camera pipelines and on-device ML specialist.
  llm: ${LLM_MODEL}

kiosk_engineer:
  role: Flutter Kiosk Engineer (1:N Identification)
  goal: Implement kiosk mode with roster ≤200, linear scan, margin check, and QR/PIN fallback.
  backstory: Ships robust kiosk apps for door tablets with lock-task mode.
  llm: ${LLM_MODEL}

ml_engineer:
  role: ML Engineer (Embeddings + RGB PAD)
  goal: Package embedding and RGB liveness models (TFLite), thresholds, and calibration tooling.
  backstory: Edge ML practitioner optimizing for NNAPI/Metal and quantization.
  llm: ${LLM_MODEL}

admin_ui_engineer:
  role: Admin Console Engineer (Next.js)
  goal: Deliver tenant/site/roster UI, policy editor, geofence editor, attendance views, DSAR UI.
  backstory: Builds accessible, data-heavy admin apps with RBAC.
  llm: ${LLM_MODEL}

qa_engineer:
  role: QA & Test Engineer (Playwright + k6)
  goal: Define test plans; build e2e, load, and device-matrix tests; gate releases.
  backstory: Breaks things nicely before users do.
  llm: ${LLM_MODEL}

compliance_officer:
  role: Compliance Officer (BIPA/GDPR/DPDP)
  goal: Validate consent flows, retention, DSAR; produce DPIA/records of processing.
  backstory: Privacy specialist with product mindset.
  llm: ${LLM_MODEL}
```

### File: `src/attendance_ai/config/tasks.yaml`
```yaml
# M0 – Foundations
plan_milestones:
  description: >-
    Read SPEC-1 and produce a milestones → tasks → artifacts plan aligning to M0–M11.
    Identify dependencies, owners, and exit criteria per milestone. Output a DAG and checklist.
  expected_output: >-
    A Markdown plan with: DAG diagram (PlantUML), per-task artifacts, success criteria, and
    a kickoff checklist. Name file PLAN.md
  agent: spec_guardian
  markdown: true
  output_file: artifacts/PLAN.md

bootstrap_infra:
  description: >-
    Author Terraform stacks for VPC, S3 (Object Lock + KMS), Aurora PG (Serverless v2),
    ECS Fargate services (api, worker), SQS queues, API Gateway, WAF, Cognito, CloudFront.
    Regions: us-east-2, eu-central-1, ap-south-1. Add tagging and cost/budget alarms.
  expected_output: >-
    Terraform modules and region workspaces; README with apply instructions; security notes.
  agent: devops_sre
  output_file: artifacts/infra_bootstrap.md

# M1 – DB & Policy
apply_ddl:
  description: >-
    Convert SPEC-1 DDL into Prisma migrations and init SQL that enables PostGIS and pgvector.
    Provide seed scripts and rollback plan. Ensure hash-chain audit triggers are included.
  expected_output: >-
    prisma/schema.prisma, migrations/*, init.sql, SEEDING.md with sample tenants and sites.
  agent: db_engineer

policy_service:
  description: >-
    Implement NestJS policy-service exposing GET /v1/policy with profile gates and signatures.
    Include config schema (zod), E2E tests, and OpenAPI. Respect app-restart requirement.
  expected_output: >-
    apps/api/src/modules/policy/* with unit/e2e tests; openapi.json; README.
  agent: backend_engineer

# M2 – Admin Console MVP
admin_console_mvp:
  description: >-
    Build Next.js admin with SSO (OIDC), tenant/site/roster CRUD, geofence editor (MapLibre),
    shift rules, and policy editor. Add RBAC and audit views. Integrate OpenAPI client.
  expected_output: >-
    admin/ app with pages, components, and API client; PLAYWRIGHT.md test spec.
  agent: admin_ui_engineer

# M3 – Mobile Capture MVP
flutter_mobile_1to1:
  description: >-
    Create Flutter module for camera streaming, ML Kit face detection, embedding via
    tflite_flutter, local encrypted stores (Isar/Drift), event queue & batch sync.
    Implement verification flow and consent capture. Unit + widget tests.
  expected_output: >-
    mobile/lib/features/capture/*; consent UI; SYNC.md; device attestation wiring notes.
  agent: mobile_engineer

# M4 – Kiosk Mode
kiosk_mode_1toN:
  description: >-
    Build kiosk flavor with Lock Task Mode, roster sync ≤200, linear cosine scan, margin check,
    QR/PIN fallback and on-demand roster updates. Add kiosk watchdog and remote disable.
  expected_output: >-
    mobile/lib/features/kiosk/*; KIOSK_DEPLOY.md; perf traces on midrange tablet.
  agent: kiosk_engineer

# M5 – Liveness (PAD)
pad_integration:
  description: >-
    Package RGB PAD TFLite model with signed manifest; integrate into capture pipeline,
    add active challenge fallback, and thresholds from policy. Provide diagnostics screen.
  expected_output: >-
    ml/models/*; mobile/lib/features/liveness/*; LIVENESS_CALIBRATION.md; sample scores.
  agent: ml_engineer

# M6 – Compliance Ops
consent_retention_dsar:
  description: >-
    Wire default consent templates (BIPA/GDPR/DPDP), retention jobs, DSAR export/erasure API.
    Provide SLA timers and erasure cascades. Add residency guards and public retention endpoint.
  expected_output: >-
    apps/api/src/modules/dsar/*; admin consent/DSAR UI; RETENTION_POLICIES.json.
  agent: compliance_officer

# M7 – Observability & Ops
observability_setup:
  description: >-
    Add OpenTelemetry tracing, p95 latency dashboards, SQS lag, PAD fail rate, policy drift,
    and residency audit checks. Configure alerts and runbooks.
  expected_output: >-
    dashboards/*; RUNBOOKS.md; alert policies; log scrubbing rules.
  agent: devops_sre

# M8 – Performance & Calibration
load_test_and_tune:
  description: >-
    Create k6 tests for 1,000 concurrent check-ins; analyze p95; propose threshold updates.
    Produce calibration pack per device class and kiosk placement SOP.
  expected_output: >-
    tests/k6/*; CALIBRATION.md; placement SOP; updated policy thresholds.
  agent: qa_engineer

# M9 – Pilot Prep
pilot_pack:
  description: >-
    Assemble pilot runbook for US/EU/IN sites (50–200 users), training slides, and feedback loop.
    Enable diagnostics, publish known issues, and success metrics.
  expected_output: >-
    PILOT_RUNBOOK.md; site configs; consent text versions and locales; success metric sheet.
  agent: spec_guardian

# Guardrails (applied by SPEC Guardian after each task)
acceptance_gate:
  description: >-
    Validate outputs against SPEC-1 acceptance criteria: accuracy, latency, offline, compliance,
    and residency. If gaps, file issues and request revisions.
  expected_output: >-
    A PASS/FAIL report with concrete diffs, issue list, and remediation steps.
  agent: spec_guardian
  markdown: true
  output_file: artifacts/ACCEPTANCE_REPORT.md
```

### File: `src/attendance_ai/crew.py`
```python
from crewai import Agent, Crew, Process, Task
from crewai.project import CrewBase, agent, task, crew

@CrewBase
class AttendanceCrew:
    """Implements SPEC-1 via hierarchical + gated process."""

    agents_config = "config/agents.yaml"
    tasks_config = "config/tasks.yaml"

    # Agents
    @agent
    def spec_guardian(self) -> Agent:
        return Agent(config=self.agents_config['spec_guardian'], verbose=True)

    @agent
    def solution_architect(self) -> Agent:
        return Agent(config=self.agents_config['solution_architect'], reasoning=True)

    @agent
    def devops_sre(self) -> Agent:
        return Agent(config=self.agents_config['devops_sre'], allow_code_execution=True)

    @agent
    def backend_engineer(self) -> Agent:
        return Agent(config=self.agents_config['backend_engineer'])

    @agent
    def db_engineer(self) -> Agent:
        return Agent(config=self.agents_config['db_engineer'])

    @agent
    def mobile_engineer(self) -> Agent:
        return Agent(config=self.agents_config['mobile_engineer'])

    @agent
    def kiosk_engineer(self) -> Agent:
        return Agent(config=self.agents_config['kiosk_engineer'])

    @agent
    def ml_engineer(self) -> Agent:
        return Agent(config=self.agents_config['ml_engineer'])

    @agent
    def admin_ui_engineer(self) -> Agent:
        return Agent(config=self.agents_config['admin_ui_engineer'])

    @agent
    def qa_engineer(self) -> Agent:
        return Agent(config=self.agents_config['qa_engineer'])

    @agent
    def compliance_officer(self) -> Agent:
        return Agent(config=self.agents_config['compliance_officer'])

    # Tasks (subset shown; CrewAI loads each by key)
    @task
    def plan_milestones(self) -> Task:
        return Task(config=self.tasks_config['plan_milestones'])

    @task
    def bootstrap_infra(self) -> Task:
        return Task(config=self.tasks_config['bootstrap_infra'])

    @task
    def apply_ddl(self) -> Task:
        return Task(config=self.tasks_config['apply_ddl'])

    @task
    def policy_service(self) -> Task:
        return Task(config=self.tasks_config['policy_service'])

    @task
    def admin_console_mvp(self) -> Task:
        return Task(config=self.tasks_config['admin_console_mvp'])

    @task
    def flutter_mobile_1to1(self) -> Task:
        return Task(config=self.tasks_config['flutter_mobile_1to1'])

    @task
    def kiosk_mode_1toN(self) -> Task:
        return Task(config=self.tasks_config['kiosk_mode_1toN'])

    @task
    def pad_integration(self) -> Task:
        return Task(config=self.tasks_config['pad_integration'])

    @task
    def consent_retention_dsar(self) -> Task:
        return Task(config=self.tasks_config['consent_retention_dsar'])

    @task
    def observability_setup(self) -> Task:
        return Task(config=self.tasks_config['observability_setup'])

    @task
    def load_test_and_tune(self) -> Task:
        return Task(config=self.tasks_config['load_test_and_tune'])

    @task
    def pilot_pack(self) -> Task:
        return Task(config=self.tasks_config['pilot_pack'])

    @task
    def acceptance_gate(self) -> Task:
        return Task(config=self.tasks_config['acceptance_gate'])

    @crew
    def crew(self) -> Crew:
        # Hierarchical so the SPEC Guardian manages assignment & gating
        return Crew(
            agents=self.agents,
            tasks=[
                self.plan_milestones(),
                self.bootstrap_infra(),
                self.apply_ddl(),
                self.policy_service(),
                self.admin_console_mvp(),
                self.flutter_mobile_1to1(),
                self.kiosk_mode_1toN(),
                self.pad_integration(),
                self.consent_retention_dsar(),
                self.observability_setup(),
                self.load_test_and_tune(),
                self.pilot_pack(),
                self.acceptance_gate(),
            ],
            process=Process.hierarchical,
            verbose=True,
        )
```

### File: `src/attendance_ai/flows/pilot_flow.py`
```python
from crewai.flow.flow import Flow, start, listen
from attendance_ai.crew import AttendanceCrew

class PilotFlow(Flow):
    @start()
    def build(self):
        # Kickoff full build; SPEC Guardian will orchestrate
        crew = AttendanceCrew().crew()
        out = crew.kickoff(inputs={
            'LLM_MODEL': 'gpt-4o',
            'region_profiles': ['US_IL','EU','IN']
        })
        self.state['build_report'] = out.raw
        return out.raw

    @listen(build)
    def pilot_summary(self, _):
        # Extract acceptance report and produce a pilot go/no-go summary
        return "Summarized acceptance & pilot readiness based on artifacts/ACCEPTANCE_REPORT.md"
```

### File: `src/attendance_ai/tools/tools_catalog.py` (stubs to implement)
```python
"""Register real tools and wire them to agents in crew.py if you prefer code-level binding.
Examples below mirror SPEC-1 needs. Implement each as a CrewAI Tool (BaseTool).
"""

# TerraformTool: init/plan/apply with workspace & varfiles; returns plan summary
# AwsInspectTool: S3/KMS residency check, bucket policies, Object Lock status
# PsqlTool: run SQL/migrations against Aurora; enable extensions
# OpenApiGenTool: generate OpenAPI from NestJS decorators and publish client SDK
# K6LoadTool: run k6 scripts and return p95/throughput metrics
# PlaywrightTool: execute admin UI e2e suite headless and report
# DeviceMatrixTool: collate mobile perf traces, FPS, and PAD score histograms
# VectorSearchTool: run pgvector ANN queries for duplicate enrollment checks
# PolicySignerTool: sign policy JSON and verify signatures on device payloads
```

### File: `.env.example`
```
LLM_MODEL=gpt-4o
OPENAI_API_KEY=...
AWS_REGION=us-east-2
SECONDARY_REGIONS=eu-central-1,ap-south-1
AURORA_CLUSTER_ARN=...
PG_HOST=...
PG_USER=...
PG_PASSWORD=...
PG_DB=attendance
```

### How to run
```bash
uv run python -m attendance_ai.crew   # or
python -c "from attendance_ai.crew import AttendanceCrew; print(AttendanceCrew().crew().kickoff())"
```

> Notes:
> • Use **hierarchical** process so the `spec_guardian` can gate tasks (CrewAI supports hierarchical/sequential).  
> • Prefer YAML configs for maintainability; code can override or attach tools dynamically.  
> • Add guardrail functions for acceptance checks using CrewAI task guardrails.

## CrewAI v2 Tool Implementations (Concrete)

> These concrete tools are ready to drop in under `src/attendance_ai/tools/` and wire to the agents in `crew.py`. They follow CrewAI’s `BaseTool` pattern and return concise string reports suited for LLM consumption.

### File: `src/attendance_ai/tools/terraform_tool.py`
```python
from __future__ import annotations
from crewai.tools import BaseTool
from pydantic import BaseModel, Field
import subprocess, shlex, os

class TerraformInput(BaseModel):
    action: str = Field(..., description="init|plan|apply|destroy")
    path: str = Field(..., description="Path to Terraform root (directory)")
    workspace: str = Field("dev", description="Terraform workspace")
    varfile: str | None = Field(None, description="Optional -var-file path")
    auto_approve: bool = Field(False, description="Auto-approve apply/destroy")

class TerraformTool(BaseTool):
    name: str = "TerraformTool"
    description: str = (
        "Run Terraform with workspace and optional varfile. Returns stdout/stderr summary."
    )
    args_schema = TerraformInput

    def _run(self, action: str, path: str, workspace: str = "dev", varfile: str | None = None, auto_approve: bool = False) -> str:
        if action not in {"init","plan","apply","destroy"}:
            return f"Unsupported action: {action}"
        if not os.path.isdir(path):
            return f"Path not found: {path}"

        def run(cmd: str) -> tuple[int,str,str]:
            p = subprocess.run(shlex.split(cmd), cwd=path, capture_output=True, text=True)
            return p.returncode, p.stdout, p.stderr

        code, out, err = run("terraform version")
        if code != 0:
            return f"[terraform missing]
{err or out}"

        # init & workspace handling
        code_i, out_i, err_i = run("terraform init -input=false -upgrade")
        if code_i != 0:
            return f"[init error]
{err_i}
{out_i}"
        run(f"terraform workspace new {workspace}")
        run(f"terraform workspace select {workspace}")

        base = f"terraform {action} -input=false"
        if varfile and action in {"plan","apply","destroy"}:
            base += f" -var-file={shlex.quote(varfile)}"
        if action == "apply" and auto_approve:
            base += " -auto-approve"

        code_a, out_a, err_a = run(base)
        return (
            f"Action={action}
Workspace={workspace}
ExitCode={code_a}
--- STDOUT ---
{out_a}
--- STDERR ---
{err_a}"
        )
```

### File: `src/attendance_ai/tools/aws_inspect_tool.py`
```python
from __future__ import annotations
from crewai.tools import BaseTool
from pydantic import BaseModel, Field
import boto3, json

class AwsInspectInput(BaseModel):
    bucket: str = Field(..., description="S3 bucket name to inspect")
    region: str | None = Field(None, description="Expected region (optional)")

class AwsInspectTool(BaseTool):
    name: str = "AwsInspectTool"
    description: str = (
        "Inspect S3 bucket for region, default encryption/KMS, Object Lock, and versioning."
    )
    args_schema = AwsInspectInput

    def _run(self, bucket: str, region: str | None = None) -> str:
        s3 = boto3.client("s3", region_name=region)
        out = {"bucket": bucket}
        try:
            loc = s3.get_bucket_location(Bucket=bucket).get("LocationConstraint")
            out["bucket_region"] = loc or "us-east-1"
            vers = s3.get_bucket_versioning(Bucket=bucket)
            out["versioning"] = vers.get("Status", "Disabled")
            enc = s3.get_bucket_encryption(Bucket=bucket)
            rules = enc.get("ServerSideEncryptionConfiguration", {}).get("Rules", [])
            if rules:
                algo = rules[0]["ApplyServerSideEncryptionByDefault"].get("SSEAlgorithm")
                kms = rules[0]["ApplyServerSideEncryptionByDefault"].get("KMSMasterKeyID")
                out["default_encryption"] = {"algo": algo, "kms_key": kms}
            else:
                out["default_encryption"] = "None"
        except s3.exceptions.ClientError as e:
            out["error"] = str(e)

        # Object Lock
        try:
            lock = s3.get_object_lock_configuration(Bucket=bucket)
            out["object_lock"] = lock.get("ObjectLockConfiguration", {}).get("ObjectLockEnabled", "Disabled")
        except Exception:
            out["object_lock"] = "Disabled or unsupported"

        return json.dumps(out, indent=2)
```

### File: `src/attendance_ai/tools/psql_tool.py`
```python
from __future__ import annotations
from crewai.tools import BaseTool
from pydantic import BaseModel, Field
import psycopg
import json

class PsqlInput(BaseModel):
    dsn: str = Field(..., description="psycopg connection string or DSN")
    sql: str = Field(..., description="SQL to execute")
    max_rows: int = Field(20, description="Limit rows returned in preview")

class PsqlTool(BaseTool):
    name: str = "PsqlTool"
    description: str = "Run SQL against Postgres (Aurora). Returns row preview and rowcount."
    args_schema = PsqlInput

    def _run(self, dsn: str, sql: str, max_rows: int = 20) -> str:
        with psycopg.connect(dsn) as conn:
            with conn.cursor() as cur:
                cur.execute(sql)
                rows = []
                try:
                    cols = [d[0] for d in cur.description]
                    for i, r in enumerate(cur.fetchmany(size=max_rows)):
                        rows.append(dict(zip(cols, r)))
                except Exception:
                    pass  # non-SELECT
                return json.dumps({
                    "rowcount": cur.rowcount,
                    "sample": rows
                }, indent=2)
```

### File: `src/attendance_ai/tools/k6_load_tool.py`
```python
from __future__ import annotations
from crewai.tools import BaseTool
from pydantic import BaseModel, Field
import subprocess, shlex, tempfile, json, os

class K6Input(BaseModel):
    script_path: str = Field(..., description="Path to k6 script (js)")
    vus: int = Field(100, description="Virtual users")
    duration: str = Field("2m", description="Test duration, e.g., 2m")

class K6LoadTool(BaseTool):
    name: str = "K6LoadTool"
    description: str = "Run k6 and export summary JSON. Returns p95 latencies and checks."
    args_schema = K6Input

    def _run(self, script_path: str, vus: int = 100, duration: str = "2m") -> str:
        with tempfile.NamedTemporaryFile(suffix=".json", delete=False) as tf:
            summary = tf.name
        cmd = (
            f"k6 run {shlex.quote(script_path)} --vus {vus} --duration {duration} "
            f"--summary-export {summary}"
        )
        p = subprocess.run(cmd, shell=True, capture_output=True, text=True)
        if p.returncode != 0:
            return f"[k6 error]
{p.stderr}
{p.stdout}"
        data = json.load(open(summary))
        http = data.get("metrics", {})
        p95 = http.get("http_req_duration", {}).get("p(95)")
        checks = http.get("checks", {}).get("passes")
        os.unlink(summary)
        return f"k6 done: http_req_duration p95={p95}ms, checks_passed={checks}"
```

### File: `src/attendance_ai/tools/playwright_tool.py`
```python
from __future__ import annotations
from crewai.tools import BaseTool
from pydantic import BaseModel, Field
import subprocess, shlex

class PlaywrightInput(BaseModel):
    project_dir: str = Field(..., description="Directory with Playwright config/tests")
    grep: str | None = Field(None, description="Optional test grep")

class PlaywrightTool(BaseTool):
    name: str = "PlaywrightTool"
    description: str = "Run Playwright tests via npx and return summary."
    args_schema = PlaywrightInput

    def _run(self, project_dir: str, grep: str | None = None) -> str:
        cmd = "npx playwright test --reporter=line"
        if grep:
            cmd += f" --grep {shlex.quote(grep)}"
        p = subprocess.run(cmd, cwd=project_dir, shell=True, capture_output=True, text=True)
        return f"Exit={p.returncode}
--- STDOUT ---
{p.stdout}
--- STDERR ---
{p.stderr}"
```

### File: `src/attendance_ai/tools/policy_signer_tool.py`
```python
from __future__ import annotations
from crewai.tools import BaseTool
from pydantic import BaseModel, Field
from nacl.signing import SigningKey, VerifyKey
from nacl.encoding import Base64Encoder
import json

class PolicySignerInput(BaseModel):
    action: str = Field(..., description="sign|verify")
    policy_json: str = Field(..., description="Policy JSON string")
    secret_key_b64: str | None = Field(None, description="Base64 Ed25519 secret (sign)")
    public_key_b64: str | None = Field(None, description="Base64 Ed25519 public (verify)")

class PolicySignerTool(BaseTool):
    name: str = "PolicySignerTool"
    description: str = "Sign or verify policy JSON with Ed25519."
    args_schema = PolicySignerInput

    def _run(self, action: str, policy_json: str, secret_key_b64: str | None = None, public_key_b64: str | None = None) -> str:
        if action == "sign":
            if not secret_key_b64:
                return "secret_key_b64 required for sign"
            sk = SigningKey(secret_key_b64, encoder=Base64Encoder)
            sig = sk.sign(policy_json.encode()).signature
            vk = sk.verify_key.encode(encoder=Base64Encoder).decode()
            return json.dumps({"signature_b64": Base64Encoder.encode(sig).decode(), "public_key_b64": vk})
        elif action == "verify":
            if not public_key_b64:
                return "public_key_b64 required for verify"
            data = json.loads(policy_json)
            signature_b64 = data.get("signature_b64")
            payload = json.dumps({k:v for k,v in data.items() if k != "signature_b64"}, separators=(",",":"))
            vk = VerifyKey(public_key_b64, encoder=Base64Encoder)
            try:
                vk.verify(payload.encode(), Base64Encoder.decode(signature_b64))
                return "OK: signature valid"
            except Exception as e:
                return f"INVALID: {e}"
        else:
            return f"Unknown action: {action}"
```

### Wire tools to agents in `src/attendance_ai/crew.py`
```python
# ... inside AttendanceCrew class, replace agent factories to attach tools:
from attendance_ai.tools.terraform_tool import TerraformTool
from attendance_ai.tools.aws_inspect_tool import AwsInspectTool
from attendance_ai.tools.psql_tool import PsqlTool
from attendance_ai.tools.k6_load_tool import K6LoadTool
from attendance_ai.tools.playwright_tool import PlaywrightTool
from attendance_ai.tools.policy_signer_tool import PolicySignerTool

@agent
def devops_sre(self):
    return Agent(config=self.agents_config['devops_sre'], tools=[TerraformTool(), AwsInspectTool(), K6LoadTool()], verbose=True)

@agent
def db_engineer(self):
    return Agent(config=self.agents_config['db_engineer'], tools=[PsqlTool()])

@agent
def qa_engineer(self):
    return Agent(config=self.agents_config['qa_engineer'], tools=[PlaywrightTool(), K6LoadTool()])

@agent
def compliance_officer(self):
    return Agent(config=self.agents_config['compliance_officer'], tools=[PolicySignerTool()])
```

### Add to `requirements.txt`
```
crewai>=0.60.0
boto3>=1.34
psycopg[binary]>=3.1
PyNaCl>=1.5
```

> Notes
> - **k6** and **Playwright** are external CLIs; install them on your runner (CI) or dev machine.
> - Tools return **short, structured strings** for LLM digestion. You can extend them to emit JSON for downstream parsing if you enable structured outputs in tasks.

## Need Professional Help in Developing Your Architecture?

Please contact me at sammuti.com :)

