# CHT partner stack (sandbox-cht)

Community Health Toolkit 4.11 (single CouchDB node), as run on the `sb-cht` sandbox. The sandbox ran CHT
standalone: no outbound push to openIMIS was configured there.

- Settings: `.env.cht` at the solution root (generate the CouchDB password, secret and UUID first).
- CHT web app: `https://<host>:${CHT_HTTPS_PORT}` (default 10443), user `COUCHDB_USER`.
- Deploy a CHT config with `cht-conf`.

## openIMIS link

The solution also contains OpenHIM. The usual CHT interoperability pattern is CHT **outbound push**
(`app_settings.outbound`) → OpenHIM channel → mediator → openIMIS FHIR R4. CHT `api` is on the solution's
default network, so outbound push can target `https://openhim-core:5000/<channel>`.
