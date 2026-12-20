# DARKSTAR Family IT Help Desk — modernization plan

**Status:** visual refresh and Phase 2 functional increment deployed and owner-accepted; positive end-to-end smoke test owner-verified. Independent role-separation and cost review remain open.  
**Baseline:** accepted v0.2 ticket lifecycle; retain the live application and its existing trust boundaries.

## Decision and boundaries

Modernize the existing Family IT Help Desk as a family-facing DARKSTAR SYSTEMS service, not as a second support platform. The [documented baseline](README.md) uses a Lambda Function URL for the frontend, Cognito managed login, API Gateway JWT validation, Lambda, DynamoDB, SNS and CloudWatch. CloudFront is not part of the accepted architecture. The repository currently documents the app but does not contain its deployable source. The Lambda code and managed login style were subsequently reverified and changed as recorded below. Current billing and independently documented negative authorization tests remain unverified.

The initial change is presentation-only: no new cloud resources, database schema changes, authentication configuration changes, API routes, notification changes, or AI dependencies. Evaluate Cognito branding separately against the actual managed-login configuration, available features and cost. Keep v0.3's optional AI proposal separate from this visual refresh. Verify any actual feature gaps before extending scope.

## Visual system

Use the existing DARKSTAR public design as the reference, including its [design layer](https://github.com/scott-renny/scott-renny.github.io/blob/main/assets/css/darkstar.css) and [orbital mark](https://github.com/scott-renny/scott-renny.github.io/blob/main/assets/brand/orbit.svg). Reuse owner-controlled assets locally in the deployment rather than depending on public GitHub or third-party font/CDN requests.

| Role | Dark default | Optional light equivalent |
|---|---|---|
| Background | `#0d0f12` | `#f4f2ed` |
| Surface | `#1e1f24` | `#ffffff` |
| Secondary surface | `#25282e` | `#e8e4db` |
| Main text | `#f4f2ed` | `#1e1f24` |
| Secondary text | `#d6d1c6` | `#5a5f66` |
| Copper accent | `#d99a63` | `#8a4b20` |
| Success | `#a2bc96` | `#3f6039` |
| Warning | `#e7bd69` | `#815100` |
| Critical/error | `#f09c8e` | `#a33224` |
| Information | `#9cc6e7` | `#326184` |

Use system fonts with the existing DARKSTAR typography as a reference, generous spacing, readable labels, clear focus indicators and at least 44px control heights. Default to dark. A light option is contingent on auditing actual frontend state management. Design against mobile and desktop layouts; retain meaningful labels alongside status colors and iconography. Keep the family-friendly humor where it does not obscure urgency or instructions. Use a restrained shell, not a SOC-style dashboard for family members.

## State and page coverage

| Existing or documented state | Refresh target |
|---|---|
| Public entry | Clear DARKSTAR identity, sign-in action and explanation of family support |
| Sign-in / registration | Align managed-login brand where supported; never replace Cognito authentication or expose credentials |
| Pending approval | Clearly distinguish pending approval from error and show only allowed content |
| Approved request form | Legible labels, helpful validation, clear primary submit action; preserve fields, categories and payload |
| Submission receipt | Backend-issued ticket ID, priority and authoritative status; keep security-category warning prominent |
| Ticket progress | Preserve accepted stage gating and the three-state lifecycle; never imply progress before the backend reports it |
| Administrative list and detail | Responsive readable queue, status controls, loading/empty/error states; preserve server-side authorization and status transitions |
| Error, signed-out and loading states | Clear plain-language feedback; no raw exception details or sensitive identifiers |
| Notification presentation | Review separately; preserve existing SNS behavior and verified recipient delivery |

Additional pages (knowledge base, family ticket history, security reporting, service status, asset inventory) and integrations are candidates only. Existing capabilities must be inventoried first. No placeholder controls should imply a feature is implemented when it is not.

## Read-only source recovery and live preflight

Perform on an authorized DARKSTAR workstation using the intended real AWS account/profile; distinguish live AWS endpoints from the local Floci emulator. Confirm account and region privately before all live changes. Use AWS CLI read-only operations to retrieve function metadata and deployment package. AWS Lambda GetFunction supplies a time-limited package URL; download it locally without logging, publishing or sharing that URL. Keep the original package private and unchanged as a rollback artifact, verify its SHA-256 against the reported code hash, and review source before sharing or version-controlling it. The public cloud portfolio repository must not contain raw deployment packages, real ticket records, credentials, environment exports, private endpoints or account-identifying information.

Inventory the function package type/handler/runtime/version, integration and Function URL routing, identity/approval/group checks, existing HTML/CSS/JS, notifications and public/private states. Record a sanitized configuration summary and recovery path. Check current account billing and budget before deployment. Do not add resources during this audit.

## Implementation and release gates

1. Recover the current package and identify the exact frontend entry points; preserve the original code and baseline hash privately.
2. Implement a shared design layer against the actual HTML and UI states, with minimal markup changes. Preserve element IDs, event bindings, auth callback behavior, payloads, server-side checks and status mapping. Keep frontend assets local; do not adopt unnecessary frameworks or services.
3. Validate in a local/offline mock with synthetic data before touching AWS. Check desktop/mobile layout, contrast, keyboard focus, readable errors, reduced motion and long ticket text. Treat local mocks as UI checks, not proof of live identity or backend behavior.
4. Review the diff for secrets, accidental backend changes and regressions. Prepare a scoped deployment and rollback procedure for the detected package type, verifying that the live revision still matches the recovered baseline. Do not overwrite a newer deployment blindly.
5. Only after approval, deploy the reviewed artifact with existing authorized AWS CLI access. Confirm completion and smoke-test the public entry, pending approval behavior, approved request submission, persistence and notification (explicitly marked synthetic), admin list/detail/status changes, access-denial paths and the three lifecycle states. Confirm a security-category test retains Critical priority and the warning. Never expose real family records in evidence.
6. If validation fails, restore the verified prior artifact and retest. Document actual before/after results, costs, residual risks and any limitations in appropriate private GRC records. Update the public portfolio/journal only with sanitized evidence.

## Exit criteria

- Actual source inventoried and visual changes reviewed; no production change is claimed until tested.
- Shared DARKSTAR identity on all supported existing states; family users retain a straightforward experience.
- No authorization boundary or ticket lifecycle weakened; all relevant negative and functional tests pass.
- No new billable infrastructure for the initial refresh; actual costs reviewed.
- Original package and documented rollback retained privately; public records contain no private family data.

The preparation and release checkpoints below distinguish historical validation, actual deployment evidence and remaining tests. Existing v0.2 completion results are historical, not a fresh live retest.

## December 19 preparation checkpoint (not deployed)

The owner authenticated a dedicated live-provider CLI profile on LT-01 using short-lived console credentials. Read-only Lambda metadata confirmed an active ZIP package running Node.js 22.x. The owner recovered the complete deployed code privately; its SHA-256 matched the AWS-reported package hash. This is a verified code rollback artifact, **not a database backup or a tested restore**.

Source review confirmed that the accepted build already contains an embedded DARKSTAR orbital mark, landscape, and locally embedded licensed fonts. The candidate consolidates overlapping stylesheet layers into the shared graphite/copper palette, improves responsive layout and readability, adds an optional accessible contrast theme, and retains the family-support humor. The original application and presentation scripts are byte-for-byte unchanged; a small independent presentation script controls theme and status appearance. The backend file is unchanged. Original field identifiers, limits, category and impact values are preserved. Raw source and artifacts are private; no account identifiers or endpoints are included here.

Local static validation passed for syntax and unique IDs, and isolated JavaScript simulations passed for approval refresh, ticket submission/reset (including the security warning), all three restored statuses, admin retrieval/update including a failed update, empty/error queue states, and signed-out redirect. These are mocked DOM and API checks only. A usable local browser executable was unavailable, so rendered desktop/mobile inspection and real Cognito/API tests remain pending. A separate offline-only synthetic preview is prepared for owner review; it removes the production authentication and network code and must never be deployed.

**Next gate:** owner visual review, verify the code candidate against the current live revision, package only the reviewed frontend with the untouched backend, then approved deployment and controlled smoke tests. No production resources or settings have changed; no additional infrastructure was provisioned and no live tests or current billing checks are claimed.

## December 19–20 deployment checkpoint

The owner approved both offline visual previews. The Lambda deployment archive and original private rollback archive were SHA-256 verified against the live baseline. The owner performed a code-only update using the current revision guard, waited for completion, and confirmed the deployed package hash matched, with Lambda Active and LastUpdateStatus Successful. The backend remains byte-for-byte unchanged. The owner reviewed and approved the live application appearance.

The existing Cognito managed-login version 2 style was backed up privately (original customized configuration, effective settings and assets). The original style ID and modification timestamp were checked before updates. Two initial asset attempts were rejected: an SVG contained attributes disallowed by the provider; its PNG replacement exceeded the required 4:1 logo aspect ratio. The third candidate retained the approved artwork and used transparent padding for a compliant 3.6:1 PNG logo. AWS accepted the update after the original baseline was rechecked. Read-back showed the expected form and button colors and enabled background, but the global color mode had reverted to LIGHT. The complete merged visual settings were reapplied with DARK and the original nonvisual settings retained; AWS returned DARK. The owner approved the visual outcome. No new infrastructure or user-pool authentication workflow changes were requested.

**Acceptance checkpoint (December 20):** the owner verified the instructed synthetic security-category ticket test: Critical priority and security warning, expected notification, administrative queue retrieval, transition through In Progress to Resolved, and restored status after refresh. The resolved synthetic record is the acceptance artifact. Independent role separation/denial-path tests and cost review remain open. The recovered code and branding backups are verified source artifacts, not a tested full service recovery or DynamoDB backup. Keep production artifacts and family records private. No claim of end-to-end functional completion or additional service implementation is made here.

## Functional modernization — next bounded increment

Prioritize improvements against the current source before introducing services. Start with admin queue search, status/priority filters and a family-facing self-service troubleshooting resource; security reporting should reuse the existing Critical security category and server-owned priority logic. These are candidates until implemented and tested. Evaluate authenticated, server-scoped personal ticket history separately: no client-side filtering of an administrative list to simulate a user authorization boundary. Device inventory, status reporting, attachments, notes, reminders, automation and AI require separate demonstrated needs, threat/privacy and cost review. Do not add infrastructure merely to expand the feature list.

### Phase 2 release and acceptance — December 20

The approved frontend-only upgrade added search of the loaded administrative queue, status/priority filters, combined filtering, a matching-ticket counter, reset controls, concise self-service guidance, and a security reporting shortcut using the existing category. No API route, data schema, Lambda backend code, notification flow, Cognito settings or infrastructure was changed. The package and preceding visual release were SHA-256 verified; the live Lambda matched the preceding release before the revision-guarded update. The owner-reported post-deployment verification showed the expected package hash, Active state and Successful update status. The previous release remains available for code rollback. All ten mocked application regression checks and targeted mocked filter/security-shortcut controls passed; automated browser rendering was unavailable. The owner accepted the offline preview and subsequently reported satisfaction with the requested live acceptance checklist. This is owner acceptance, not independent item-by-item test evidence or proof of negative authorization paths.

## Phase 3 candidate — personal ticket history and access review

The source currently restores a single ticket identifier saved in the browser and supports server-side lookup by ticket identifier using ownership or administrator group membership. The administrative list is separate and requires administrator group membership. The lookup handler does not independently require current ApprovedUsers membership for the owner branch; review the intended approval/revocation policy and test it before extending access. This is a source-review observation, not a demonstrated live bypass. Never expose the administrative list to ordinary users for client-side filtering.

Perform a read-only inventory of API Gateway route authorization, the existing DynamoDB key/index schema and approximate item count, and billing configuration. Decide how to implement identity-scoped history, including bounded retrieval, server-verified ownership, minimal returned fields, and approval/revocation checks. Prefer existing resources and avoid creating an index or route before assessing the tradeoff. Complete independent negative role/ownership tests with synthetic accounts and tickets before any expansion of the access boundary. The next phase is planned only; nothing new has been provisioned or deployed.
