# AgriXpert MVP: Product and Technical Specification

Version 0.3 (draft) | 16 November 2026 | Based on the AgriXpert RFP and the decisions agreed so far.
Items marked (proposed) are suggested defaults to confirm or change.

**Changes from v0.1** (31 October 2026): stack decided (Spring Boot backend, see section 7 and
[ADR 0001](adr/0001-technology-stack.md)); chat runs over STOMP on WebSocket instead of Socket.IO
(sections 5 and 7); advisory PDF is generated on the phone ([ADR 0003](adr/0003-advisory-pdf-on-device.md));
minimum Android version and infrastructure-as-code language decided (sections 6, 7 and 11);
`POST /me/role` and `PUT /me/farmer-profile` added to the API (section 5).

**Changes in v0.3** (16 November 2026): code split into five repositories with a versioned API
contract (section 7 and [ADR 0005](adr/0005-multiple-repositories.md)).

## 1. Purpose and scope

AgriXpert connects farmers with verified agricultural experts. The MVP proves one loop with real users:

Farmer → Farm → Crop → Problem → Expert → Consultation (chat) → Advisory → Follow-up → Farm Health Record

### Decisions already made

- One mobile app with two roles, Farmer and Expert (the login decides the experience), plus a separate web admin portal.
- The same app also runs in a browser (Expo web export), for testing, demos and experts who prefer a keyboard. The Android app stays the main product. Browsers have no encrypted token storage, so the web version allows no third-party scripts, and it opens to real users only after SMS login works.
- Chat-only consultations. No audio or video in v1.
- No payments in v1. A nullable fee field stays in the data model but is unused.
- Languages: English and Hindi, built with i18n so Marathi and others can be added as translation files.
- AI in v1 is only a rule-based suggestion of the expert category. No LLM.
- Expert verification: the expert uploads documents and an admin approves or rejects.
- Pilot scope is general (no fixed districts). Seed crops come from the RFP list.
- Hosting on AWS, Mumbai region (ap-south-1). The low-cost test environment runs on Google Cloud, also in Mumbai (asia-south1): Cloud Run, Cloud SQL and Cloud Storage.

### Out of scope for v1

Payments, commissions, payouts, subscriptions, audio/video, field visits, AI image diagnosis, voice
assistant, weather, WhatsApp, farm economics, FPO dashboards, IoT and satellite, input marketplace.

## 2. Roles and permissions

- **Farmer:** manages own profile, farms, crops and problems; requests consultations; chats with the chosen expert; views own advisories, follow-ups and Farm Health Record; rates experts.
- **Expert (unverified):** completes profile, uploads documents, sees verification status. Cannot receive consultations or appear in search.
- **Expert (verified):** all of the above, plus availability, consultation requests, chat, farm context for consultations they accepted, advisories, own reviews.
- **Admin:** verifies experts, monitors consultations, manages master data and the category-to-specialization map, handles complaints, views audit logs and analytics, configures limits. Later split into verifier and support roles (proposed).
- **Data access rule:** an expert sees a farmer's farm and Farm Health Record only for farms linked to a consultation they accepted, and only after the farmer's sharing consent is recorded.
- **Two roles, one number:** a mobile number can be registered as a Farmer, an Expert or both. Each sign-in acts in one role at a time and gets only that role's permissions. Admin is never combined with them.
- **No dealing with yourself:** an expert cannot request, book, pay for or review a consultation with themselves through their own farmer account. The server enforces this by comparing the user behind both sides, and leaves the expert out of their own search results and suggestions.
- **Suspension is per role:** suspending an expert stops only their expert access and visibility; their farmer account keeps working. Blocking the whole account is a separate action.

## 3. Functional requirements

### 3.1 Authentication and onboarding

- Login with mobile number and OTP. Proposed: OTP valid 5 minutes, maximum 5 attempts, resend after 30 seconds, rate limits per number and per device.
- First launch: language selection (English, Hindi or Marathi), then login. The login screen asks for the role (Farmer or Expert) together with the mobile number, and opens that role's home.
- One mobile number can hold both roles (section 2). The first login in a role leads to that role's registration screen; nothing is saved for the role until registration is completed, so a wrong choice does no harm. To use the other role, log out and choose it at login.
- Farmer registration, mandatory: name, mobile, language, state, district, taluka, village. Optional: email, farming experience. Main crops and farm size come from the farms and crops the farmer adds, not from registration. Further detail is collected progressively.
- Sessions: short-lived access token plus refresh token, per-device sessions, logout from all devices.
- Consent screens, stored with timestamp and policy version, for: location, camera, notifications, sharing data with experts, and the assisted expert-type suggestion.

*Implemented in M0:* access token 15 minutes, refresh token 30 days and rotated on every use (a
reused old token revokes the session, with a 60-second grace for retries on poor networks), at most
5 OTP requests per number and 10 per device per hour, fixed-code test numbers for staging and Play
Store review. Admin accounts cannot be self-assigned, and an admin's number cannot sign in with an OTP.

### 3.2 Farms

A farmer can create multiple farms. Fields: name, location (state, district, taluka, village; GPS
optional and only with consent), area with unit, soil type, irrigation type, water source, ownership
or tenancy, optional soil test report upload. Each farm gets a readable Farm ID (for example
FRM-000123) plus an internal UUID.

### 3.3 Crop cycles and activities

Each farm has many crop cycles. Fields: crop, variety, area, sowing date, expected harvest date, seed
source, irrigation method, current stage, previous crop. Activities (irrigation, fertilizer, crop
protection, observation, harvest) are logged with date, notes and optional photo. Yield, cost and
revenue are optional fields filled when a cycle is closed. Each cycle has a chronological timeline.

### 3.4 Problem reporting (target: 60 to 90 seconds)

1. Select farm, then crop cycle.
2. Select problem category: Disease, Pest, Nutrient deficiency, Irrigation, Soil, Weather, Growth, Flowering, Fruit development, Weed, Harvest, Post-harvest, Machinery, Other.
3. Upload 1 to 5 photos (compressed on the device). Video and voice messages are deferred.
4. Answer 2 to 4 short questions that depend on the category (proposed); answers are stored as structured data.
5. See the suggested expert type, choose an expert, send the request.

Drafts autosave, and uploads are resumable and retried on poor networks.

### 3.5 Expert-type suggestion (rule-based)

- An admin-managed table maps (problem category, optional crop) to one or more specializations. Example: Disease + Cotton maps to Plant pathologist.
- Fallback is General agronomist.
- No suggestion is made for a farmer who has not given the expert-type suggestion consent (section 3.1).
- The UI labels it 'Suggested expert type (preliminary, not advice)'. The farmer can change it.
- No model calls. It sits behind one service function so an LLM can replace it later.

### 3.6 Expert registration and verification

- Expert fields: photo, name, mobile, email, qualifications, specializations, crops of expertise, years of experience, languages, location, organization (optional), short bio.
- Documents: government ID, educational qualification, professional or experience certificate, organization affiliation (optional). Bank details are deferred until payments exist.
- Statuses: Draft → Pending → Under Review → Verified or Rejected, plus Needs More Documents, Suspended, Reactivated.
- Admin actions: approve, reject (reason required), request more documents (message to the expert), suspend, reactivate. Every action is written to the audit log with admin, time and reason.
- The profile shows an 'AgriXpert Verified Expert' badge and states what was verified, based on the document types the admin marked as checked.
- Documents live in a private bucket. Only admins can open them, through short-lived signed URLs, and each access is logged.

*Implemented in M2:* experts edit their profile and documents only in Draft or Needs More
Documents; submitting needs a saved profile, a government ID and an education certificate.
Approving needs the admin to tick at least the government ID as checked; the badge lists the
checked document types. Reject, request documents, suspend and reactivate need a reason; the
reason for the first three is shown to the expert. Rejected is final in v1 (open question below).
Admin sign-in locks for 15 minutes after 5 wrong passwords or codes; the first sign-in enrols the
authenticator app. The first admin is created from ADMIN_BOOTSTRAP_* settings at startup.

### 3.7 Availability

Verified experts set a status (Available now, Busy, Offline) and weekly working hours. Requests to
an offline expert are allowed but show the expected response time.

*Implemented in M3:* one time range per weekday, in Indian time. Outside those hours an expert is
shown as offline whatever status they chose, with the time they are back. Without working hours the
chosen status counts as it is. A newly verified expert starts as offline.

### 3.8 Expert discovery and matching

- Filters: specialization, crop, language, location, availability, rating, experience.
- Ranking is transparent, explained in-app under 'How experts are ranked', and uses in order: crop relevance, specialization match to the suggested type, language match, availability, average rating (with a minimum review count), median response time, experience. Weights live in admin settings (proposed).
- Paid promotion never influences ranking.
- Expert profile shows: photo, name, qualification, specialization, experience, languages, location, availability, number of consultations, reviews, areas of expertise, verification status.

*Implemented in M3:* the ranking weights are stored in `app_settings` (key `expert_ranking`): crop 30,
specialization 25, language 15, availability 10, rating 9, response time 6, experience 5. These are
drafts to review; the admin screen to change them comes with M6. An expert with fewer than 3 reviews,
or without a response time yet, counts as average. Opened from a problem, the list starts with the
suggested expert type as a filter, which the farmer can change or remove. The 'How experts are
ranked' page lists the factors in the order of the stored weights. Contact details are never shown,
and an expert never finds themselves.

### 3.9 Consultation lifecycle

Statuses: Requested → Accepted → In Progress → Completed. Other end states: Declined, Expired,
Cancelled by farmer, Closed by admin.

- The farmer sends a request to one chosen expert with the problem attached. The expert has a response window (proposed: 2 hours, configurable) to accept or decline. On decline or expiry the farmer is offered the next best experts.
- Accepting opens the consultation room (chat). The expert can ask questions and request photos.
- Chat supports text, images and PDF documents (type and size limits enforced), delivery and read status, and push notifications. The expert's personal contact details are never shown.
- Expert view of the room: farmer profile, current problem, Farm Health Record (recent images, previous problems and advisories, soil reports). On mobile these become tabs.
- The expert completes the consultation after issuing an advisory, or the farmer closes it. Inactive consultations auto-close after 7 days (proposed).
- The farm and crop context shown to the expert is snapshotted at request time for audit.
- Demand control without payments (proposed, admin-configurable): at most 2 open consultations per farmer and 5 requests per week.
- consultations.fee_amount is nullable and unused in v1.

### 3.10 Digital advisory

- Created by the expert from the consultation room. Fields: consultation ID, farmer ID, farm ID, crop, crop stage, problem, diagnosis or assessment, severity (low, medium, high), recommended action, application details where appropriate, precautions, follow-up date, escalation condition, expert name, verification status, issue date and time.
- States: Draft → Issued. An issued advisory is immutable. Corrections are new versions linked to the original, and earlier versions are kept.
- The UI labels it 'Expert advice'. Content types are visually distinct: expert advice, AI preliminary suggestion (only the expert-type suggestion in v1), general educational content, and sponsored content (none in v1).
- Regulated inputs: the form reminds the expert that recommendations on pesticides and other regulated inputs must follow approved uses and the product label under Indian regulations. Text is entered by the expert only; the system never generates chemical recommendations.
- Available in-app. **Shareable PDF: generated on the phone with expo-print and shared with expo-sharing; built at the end of M5 if time allows, otherwise v1.1** ([ADR 0003](adr/0003-advisory-pdf-on-device.md)). The PDF shows advisory ID, version, issue time and expert name. There is no server PDF endpoint.
- Create, issue and amend events are audit-logged.

### 3.11 Follow-ups

Issuing an advisory with a follow-up date creates a follow-up. On the due date the farmer receives a
push notification and can answer Improved, Same or Worse, with an optional new photo and note.
'Worse' offers to reopen the consultation with the same expert or request another expert. Answers
are written to the Farm Health Record and visible to the expert. One reminder is sent after 2 missed
days (proposed).

### 3.12 Ratings and reviews

After completion the farmer rates 1 to 5 on expert knowledge, response time, communication,
usefulness of advice and overall experience, with optional text. One review per completed
consultation, only by the farmer who took part, and never by the expert under their own farmer account (section 2). Admins can hide abusive reviews with a reason.
Abnormal patterns are flagged.

### 3.13 Farm Health Record

An append-only chronological timeline per farm. Event types: farm created or updated, crop cycle
started or closed, activity logged, soil report added, problem reported, consultation started or
completed, advisory issued or amended, follow-up scheduled or answered, review given. Searchable by
crop, date, event type and keyword; filterable; visible to the farmer and to experts per the access
rule in section 2. PDF export is deferred.

### 3.14 Notifications

Push through Firebase Cloud Messaging plus an in-app list. SMS is used only for OTP in v1. Types:
consultation requested, accepted, declined or expired, new message, advisory issued, follow-up
reminder, expert verification status change, review received. Language follows the user's preference.

### 3.15 Admin portal (web)

- Dashboard: farmers (total, active, new, by district and crop), experts (total, verified, pending), consultations (by status, response time, completion rate), top crops and problems, rating summary.
- Expert verification queue with a document viewer and decision actions.
- Farmer and expert management, including suspension.
- Consultation monitoring. Admin read access to messages is for complaint handling and is logged (proposed).
- Master data: crops, varieties, problem categories, specializations, category-to-specialization map.
- Support tickets and complaints.
- Audit log viewer and platform settings (limits, response window, ranking weights).
- Admin sign-in: email + password + mandatory TOTP (authenticator app), handled by the API (built in M2).

## 4. Data model (first-pass entities)

Conventions: UUID primary keys, created_at and updated_at on every table, times in UTC, mobile
numbers in E.164, soft delete where recovery matters. See `docs/er-diagram.md` in agrixpert-api.

- **Identity:** users (mobile, role, language, status), user_sessions, otp_challenges, consents (type, granted, policy version, timestamp), device_tokens.
- **Farmers and farms:** farmers (user_id, name, state, district, taluka, village, experience, email), farms (farmer_id, farm_code, name, area, unit, soil_type, irrigation_type, water_source, tenure), farm_locations (address fields, optional lat/lng), soil_reports (file, date, notes).
- **Crops:** crops and crop_varieties (master data), crop_cycles (farm_id, crop_id, variety, area, sowing date, expected harvest, seed source, irrigation method, stage, previous crop, status, yield, cost, revenue), crop_activities (cycle_id, type, date, notes, media).
- **Experts:** experts (user_id, profile fields, verification_status, average rating, consultation count), expert_qualifications, expert_specializations (specialization, optional crop), expert_documents (type, file key, status, reviewed_by, reviewed_at, note), availability_status, review_count and median_response_minutes on experts, expert_working_hours (weekday, start_time, end_time).
- **Problems:** problems (reported_by, farm_id, cycle_id, crop_id, category_id, description, answers JSON, suggested_specialization_id nullable), problem_media (type, media_id), problem_questions and problem_category_questions (question and option labels per language).
- **Consultations:** consultations (problem_id, farmer_id, expert_id, status, requested_at, accepted_at, completed_at, expires_at, fee_amount nullable, context_snapshot JSON), consultation_messages (sender_id, type, body, media key, delivered_at, read_at).
- **Advisories:** advisories (consultation_id, farm_id, crop, stage, problem, assessment, severity, actions, application_details, precautions, follow_up_date, escalation_condition, status, version, supersedes_id, issued_at), follow_ups (advisory_id, due_date, status, farmer_response, note, media, responded_at).
- **Reviews:** reviews (consultation_id unique, farmer_id, expert_id, five ratings, text, status).
- **Platform:** farm_events (farm_id, event_type, entity_type, entity_id, actor_id, payload JSON, occurred_at; append-only), notifications, support_tickets, audit_logs (actor, action, entity, before and after, IP, timestamp), specializations, problem_categories, category_specialization_map, app_settings.
- **Not created in v1:** payments, commissions, subscriptions, appointments, field_visits, knowledge_articles, pest and disease databases, weather_data.

Append-only tables (audit_logs, consents, farm_events) are enforced with database triggers that
reject UPDATE and DELETE.

## 5. API surface

REST under /api/v1 with JSON and OpenAPI generated from code (springdoc → `docs/openapi.yaml` in agrixpert-api, published with every `api-v*` release).
`/api/v1` changes are additive only, because older app versions stay on farmers' phones; a breaking
change needs `/api/v2`.
Chat runs over **WebSocket with STOMP** at `/ws`, authenticated on CONNECT with the same access token.

Conventions: bearer JWT, role guards on every route, ownership checks, cursor pagination, one error
format (RFC 9457 problem details with a stable `code`), idempotency keys on create calls, strict OTP
rate limits, presigned URLs for uploads and downloads.

- **Auth:** POST /auth/otp/request, /auth/otp/verify, /auth/refresh, /auth/logout; GET and PATCH /me; `role` in /auth/otp/verify sets the role of the session; POST /me/role (one-time role choice, for older app versions only); PUT /me/farmer-profile
- **Consents:** GET and POST /consents
- **Farms and crops:** CRUD /farms; GET /farms/{id}/record; CRUD /farms/{id}/cycles; POST /cycles/{id}/activities
- **Uploads:** POST /uploads/presign
- **Problems:** GET /problem-categories (categories with their questions); POST /problems; GET /problems?cycleId= (own reports); GET /problems/{id}; GET /problems/{id}/suggested-type
- **Experts:** GET /experts/me; PUT /experts/me/profile; POST and DELETE /experts/me/documents; POST /experts/me/submit; GET /specializations; PUT /experts/availability; GET /experts (verified only; search, filters, ranking and paging); GET /experts/ranking; GET /experts/{id}
- **Consultations:** POST /consultations; POST /consultations/{id}/accept, /decline, /cancel, /complete; GET /consultations; GET and POST /consultations/{id}/messages. STOMP destination `/topic/consultations/{id}` with events message:new, message:read, consultation:status
- **Advisories:** POST /consultations/{id}/advisories; POST /advisories/{id}/issue and /amend; GET /advisories/{id}
- **Follow-ups:** GET /follow-ups; POST /follow-ups/{id}/respond
- **Reviews:** POST /consultations/{id}/review; GET /experts/{id}/reviews
- **Notifications:** GET /notifications; PATCH /notifications/{id}/read; POST /device-tokens
- **Support:** POST /support/tickets
- **Admin:** POST /admin/auth/login and /admin/auth/totp; GET /admin/experts?status=; GET /admin/experts/{id}; POST /admin/experts/{id}/documents/{docId}/link (audit-logged); POST /admin/experts/{id}/review (START_REVIEW, APPROVE, REJECT, REQUEST_DOCUMENTS, SUSPEND, REACTIVATE); GET /admin/consultations; GET /admin/analytics/*; CRUD /admin/master/*; GET /admin/audit-logs; PUT /admin/settings

## 6. Non-functional requirements

### Performance (proposed targets, validated on a low-end Android phone and throttled networks)

- Cold start under 4 seconds on a mid-range Android device.
- API p95 under 500 ms for non-media requests.
- Problem submission in 60 to 90 seconds on normal 4G.
- Photos compressed on the device to about 1 MB, with resumable upload and retry.
- Read-only offline cache for farms, cycles and past advisories.
- Chat delivery typically under 2 seconds on 4G.
- **Minimum Android version: 7.0 (API 24), the Expo/React Native floor. Performance baseline device: 2 GB RAM, Android 10–11 (Go edition).** Confirm against the phones of 20–30 pilot farmers.

### Security and privacy

- TLS everywhere. Encryption at rest for the database and S3, with KMS keys for the expert documents bucket.
- Role checks enforced on the server for every request, plus object-level checks so users only reach their own records or ones granted through a consultation.
- Upload validation (type, size, content sniffing), private buckets, short-lived signed URLs. Malware scanning can follow after the pilot.
- Audit logs for verification decisions, advisories, admin access to messages and documents, and settings changes.
- Versioned consent records. Data export and deletion requests are supported, admin-assisted in v1.
- Review the Digital Personal Data Protection Act, 2023 and get legal review of the privacy policy, terms and consent wording before launch.
- Daily RDS backups with a restore test before launch, S3 versioning on the documents bucket, dependency and secret scanning in CI.

### Internationalization and usability

All user-facing strings are externalized; English and Hindi at launch; Devanagari rendering tested;
notifications localized by user language. Large tap targets, icon-led navigation, minimal typing,
simple wording, and usability testing with low-literacy users before launch.

## 7. Architecture and infrastructure

- **Modular monolith** (Spring Modulith) with modules: auth, users, farms, crops, problems, experts, consultations, advisories, follow-ups, reviews, notifications, admin, audit, media. Modules talk through public service interfaces or application events (for example advisory.issued creates a follow-up, sends a notification and writes a farm event). No cross-module table access; a build-time test enforces module boundaries.
- **AWS (ap-south-1):** ECS Fargate behind an Application Load Balancer (WebSockets supported), RDS PostgreSQL 16 in isolated subnets, S3 (problem media bucket; expert documents bucket with KMS), CloudFront and S3 for the admin portal, Secrets Manager, CloudWatch, ECR, Route 53, ACM, WAF. Infrastructure as code with **AWS CDK in TypeScript** ([ADR 0002](adr/0002-infrastructure-as-code.md)). Environments: local Docker, staging, production, in separate AWS accounts.
- **External services:** Firebase Cloud Messaging for push; an SMS provider for OTP (AWS End User Messaging SMS or MSG91) with DLT registration started immediately. No payment gateway or video SDK in v1.
- **Scaling chat:** one API task uses STOMP's in-memory broker. At two or more tasks, switch to a STOMP broker relay on Amazon MQ for RabbitMQ (replaces the earlier "add Redis" note).
- **Technology stack (decided):** backend Java 21 + Spring Boot 4; mobile React Native with Expo (SDK 58); admin portal Next.js static export; mobile and admin each generate a TypeScript API client from a pinned OpenAPI release. See [ADR 0001](adr/0001-technology-stack.md).
- **Repositories:** agrixpert-api, agrixpert-mobile, agrixpert-admin, agrixpert-infra, agrixpert-docs ([ADR 0005](adr/0005-multiple-repositories.md)). Each deploying repository has its own AWS role; values shared between them live in SSM Parameter Store under `/agrixpert/<env>/`.

## 8. Build order and milestones

- **M0 Foundations:** repository, CI, environments, ER diagram review, OpenAPI skeleton, OTP auth, roles, i18n shell, consent. Accept when both roles can log in on a device in English and Hindi and CI deploys to staging.
- **M1 Farmer data:** farms, crop cycles, activities, uploads. Accept when a farmer creates a farm, cycle and activity with a photo and only the owner can see them.
- **M2 Experts and verification:** expert profile, documents, admin sign-in, admin verification queue, audit log. Accept when an expert uploads documents, the admin approves, and an unverified expert is not discoverable.
- **M3 Problem and discovery:** problem flow, expert-type suggestion, search and ranking, expert profile. Accept when a farmer submits a problem in under 90 seconds and sees ranked verified experts.
- **M4 Consultation:** request and accept lifecycle, chat with images, push notifications, consultation room context. Accept with end-to-end chat on two real devices, including poor-network behavior.
- **M5 Advisory and record:** advisory create, issue and amend; Farm Health Record timeline; follow-ups and reminders; ratings; on-device advisory PDF if time allows. Accept when an issued advisory appears in the record, the follow-up notification arrives, and the farmer can rate.
- **M6 Admin and hardening:** dashboard, consultation monitoring, support tickets, master data, settings, security pass, separate least-privilege database user for the app, low-end device testing, backups, production deployment, UAT.

Each milestone ends with automated tests for the module, a short demo, and a review of access control
and audit logging for that module.

## 9. MVP acceptance criteria

1. A farmer can register with OTP and choose English or Hindi.
2. A farmer can create a farm and a crop cycle.
3. A farmer can submit a problem with photos and see a suggested expert type.
4. A farmer can discover and request a verified expert.
5. An expert can register, upload documents, and be verified or rejected by an admin with an audit trail.
6. An expert can accept or decline, and farmer and expert can chat with images.
7. An expert can issue a structured digital advisory, and it is stored in the Farm Health Record.
8. A follow-up is scheduled, the farmer is notified and can respond, and 'Worse' offers escalation.
9. A farmer can rate the expert once per completed consultation.
10. An admin can monitor consultations, manage master data, handle complaints and view audit logs.
11. Access controls hold: users cannot read others' data, unverified experts cannot receive consultations, and nobody can consult or review themselves.
12. The English and Hindi UI works on test devices, and the main flows are tested on low-end Android and throttled networks.
13. Production is deployed on AWS with backups and monitoring, and source code, API documentation and deployment notes are handed over.

## 10. Working rules for Claude Code

Each repository has its own `CLAUDE.md`. Shared rules:

- This specification, the ER diagram (agrixpert-api) and the OpenAPI file (agrixpert-api) are the
  source of truth. Code changes that alter behaviour in this spec come with a PR here, linked from
  the code PR.
- Modular monolith: no cross-module table access; use service interfaces or events.
- Every endpoint has role guards and ownership checks. Every write to a sensitive entity is audit-logged.
- No payment code in v1. Keep fee_amount nullable.
- The expert-type suggestion stays rule-based. Never generate pesticide or other chemical recommendations.
- All user-facing strings go through i18n (English and Hindi).
- Add tests with each module and run the full suite before calling a module done.
- Work one module at a time. When finished, summarize what exists, what is mocked and what questions remain.

## 11. Open decisions

- ~~Final technology stack.~~ Decided: Spring Boot + Expo + Next.js + CDK (TypeScript).
- ~~Whether the advisory PDF export is in v1.~~ Decided: on-device PDF, end of M5 if time allows, else v1.1.
- ~~Minimum Android version.~~ Decided: Android 7.0 (API 24); validate against pilot farmers' phones.
- SMS provider and DLT registration status.
- The first real experts, and how many are needed for the pilot.
- Expert review of the seed crop list, problem categories and the category-to-specialization map.
- Privacy policy, terms and consent wording, with legal review.
- Final values for every item marked (proposed).
- Can a rejected expert apply again, and after how long? (v1: no.)
- Android package name and domain (placeholder `in.agrixpert.app` used in app.json).
