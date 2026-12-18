# OpenHIM partner stack (sandbox-openhim, sandbox-cht)

OpenHIM core + console and the FHIR claim mediator (`bagajab/openhim-mediator`), as run on the `sb-openhim` sandbox.

Flow: EHR (OpenMRS/Bahmni, CHT, dummy e-claim app) → OpenHIM channel `/openmrs-claim-post` →
`claim-mediator` → openIMIS `POST /api/api_fhir_r4/Claim/` (via `backend` on `openimis-net`).

- Settings: `.env.openhim` at the solution root.
- Console: `http://<host>:${OPENHIM_CONSOLE_PORT}` (default 9000). Edit `openhim/console-default.json`
  so `host`/`port` point at the core API (default 8080) as seen from the browser.
- First login: `root@openhim.org` / `openhim-password`; change it and set `OPENHIM_ROOT_PASSWORD`.
- The mediator registers itself and its channel from `openhim/mediator.json` when it starts.
- Create an openIMIS user with FHIR claim rights for `OPENIMIS_FHIR_USER`.
