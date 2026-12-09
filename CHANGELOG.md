# Changelog

All notable changes to the public DonkeyFleet deployment assets are recorded here. Application
release notes live at [donkeyfleet.com/changelog](https://donkeyfleet.com/changelog).

## 2.0.0 — 2026-12-09

Chart 2.0.0 deploys DonkeyFleet 2.0.0 by default.

- Bumps `appVersion` and the default controller and console image tags to `2.0.0`. Templates are
  unchanged from 2.0.0-dev.
- The 2.0 controller has no built-in web pages, so set `webapp.enabled: true` (with
  `webapp.oidc.authority` and `webapp.oidc.clientId`) to get a UI. The chart README no longer calls
  the console a preview and notes that the Audit log is shown only to the `administer` role.
- Upgrade note: the application runs database migrations `V27` and `V28` on first start; keep
  `updateStrategy: Recreate` (the default). To stay on DonkeyFleet 1.7.0, pin `--version 1.2.0`.
- Standalone: the stack adds the `webapp` console service on port 8095 and the console's public
  Keycloak client `donkeyfleet-spa`, and defaults to `saragihruben29/donkeyfleet:2.0.0` and
  `saragihruben29/donkeyfleet-webapp:2.0.0`. Open the console at `http://host.docker.internal:8095`.

## 2.0.0-dev — 2026-12-04 (preview)

Prerelease chart for the DonkeyFleet 2.0.0-dev preview. Helm installs it only with an explicit
`--version 2.0.0-dev`; it is published to the OCI repository and is not the default on `main`.

- Adds the 2.0 web console as an optional second Deployment and Service (`webapp.*` values:
  `enabled`, `image`, `oidc.authority`, `oidc.clientId`, `apiUpstream`, `service`, `resources`,
  scheduling and security contexts). Off by default; enabling it requires both OIDC values.
- With `webapp.enabled: true` the Ingress or HTTPRoute routes the whole host to the console, which
  proxies `/api` to the controller, so the browser sees one origin and the controller Service stays
  cluster-internal.
- The console reads `OIDC_AUTHORITY`, `OIDC_CLIENT_ID` and `API_UPSTREAM` at start-up, so one image
  serves every environment. It runs as uid 101 with all capabilities dropped.
- Bumps `appVersion` and the default image tag to `2.0.0-dev`.

## 1.2.0 — 2026-12-04

- Bumps the default application version (`appVersion`) and image tag to `1.7.0`, picking up the
  1.5.0, 1.6.0 and 1.7.0 application releases: per-pair orphan handling with one circuit-breaker and
  **Remove now**, baselines scheduled per cluster link, contained credential failures, and the
  removal of `manual` policy mode. No template changes.
- Upgrade note: orphan grace now defaults to 24 hours when a profile leaves it blank; override the
  default with `ORPHAN_DEFAULT_GRACE_HOURS` through `extraEnv`. Recreate any `manual` automation
  profile as `approve`.
- Standalone: `DONKEYFLEET_IMAGE` now defaults to `saragihruben29/donkeyfleet:1.7.0`.

## 1.1.3 — 2026-10-19

- Bumps the default application version (`appVersion`) and image tag to `1.4.0`, picking up the 1.4.0
  application release. No template changes.

## 1.1.2 — 2026-10-09

- Bumps the default application version (`appVersion`) and image tag to `1.3.1`, picking up the 1.3.1
  application release: per-SVM-pair scope filters, the "Protection established" notification, and the
  Netty, Jackson, and base-image security fixes.

## 1.1.1 — 2026-09-22

- Lowers the default container memory limit from `768Mi` to `640Mi` (requests unchanged at `512Mi`);
  the heap stays capped near `320Mi` through `jvm.maxRamPercentage: 50`, trimming the footprint while
  keeping ample non-heap headroom.

## 1.1.0 — 2026-09-21

- Fixes pods being OOMKilled at the default memory limit. Adds a `jvm.maxRamPercentage` value
  (default `50`, rendered as `-XX:MaxRAMPercentage=50`) so the heap leaves room for non-heap memory,
  and raises the default container memory to a `768Mi` limit / `512Mi` request.
- Adds an `extraEnv` passthrough for arbitrary container environment variables (for example JVM flags
  via `JAVA_OPTS_APPEND`).
- Bumps the default application version (`appVersion`) to `1.3.0`.

## 1.0.1 — 2026-08-23

- Moves the Helm OCI artifact to the dedicated `donkeyfleet-chart` repository.
- Renames the chart artifact to `donkeyfleet-chart` while defaulting `nameOverride` to
  `donkeyfleet`, preserving the Kubernetes resource names rendered by release `donkeyfleet`.
- Keeps the application image independently versioned in the `donkeyfleet` repository.

## 1.0.0 — 2026-08-23

First stable public Helm chart release.

- Deploys DonkeyFleet with configurable image, resources, scheduling, ingress, and security context.
- Supports bundled or external PostgreSQL.
- Supports existing Kubernetes Secrets, chart-managed Secrets, and External Secrets Operator.
- Includes Vault Kubernetes-auth wiring for static-reviewer and client-review configurations.
- Supports multiple application replicas with a PodDisruptionBudget and configurable update strategy.
- Exposes normal reconciliation and fast, checkpoint-safe provisioning follow-up intervals.
- Includes standalone Docker Compose deployment assets for evaluation and small installations.

## 0.3.1 — 2026-08-21

Initial public preview release. It remains available for reproducible existing installations.
