# Bahmni partner stack (sandbox-bahmni)

Bahmni Standard 1.x (OpenMRS EMR + Odoo 16 billing), as run on the `sb-openspp` sandbox, next to openIMIS.

- Settings: `.env.bahmni` at the solution root (demo defaults, see its header).
- Bahmni UI: `https://<host>:${BAHMNI_HTTPS_PORT}` (default 8444), Odoo: `http://<host>:${BAHMNI_ODOO_PORT}` (default 8069).
- openIMIS keeps ports 80/443.

## openIMIS link (insurance connector)

Bahmni talks to openIMIS through the Bahmni insurance integration:

1. Odoo addon `bahmni_insurance_odoo` (repo `nyayahealth/bahmni-insurance-16`, branch `kriti-dev`, **private**).
   Clone it into `bahmni/extra-odoo-addons/` (the `EXTRA_ADDONS_PATH` mount) and install it from Odoo Apps.
2. `insurance-integration` (Spring Boot jar, port 8092) and `insurancedb` (Postgres with `insuranceDB.sql`).
   No public images exist; on the sandbox they were built from `~/insurance-integration` and `~/insurance`.
   Build them, set `INSURANCE_INTEGRATION_IMAGE` / `INSURANCE_DB_IMAGE` in `.env.bahmni`, then:

   ```bash
   cp bahmni/insurance-integration/application.properties.example bahmni/insurance-integration/application.properties
   # fill in the passwords and the openIMIS FHIR user
   docker compose --profile insurance up -d
   ```

The connector joins `openimis-net`, so it reaches openIMIS at `http://backend:8000/api/api_fhir_r4/`.

Note: the connector was written for Nepal's openIMIS (older FHIR API); on the sandbox it was not running.
Check its eligibility/claim calls against the FHIR R4 module before relying on it.
