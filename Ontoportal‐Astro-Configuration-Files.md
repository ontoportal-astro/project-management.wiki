## 📂 Key Configuration Files

### 🔧 UI Configuration

| File                                                                                                                                                                           | Purpose                                                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`config/database.yml`](https://github.com/ontoportal-astro/ontoportal-configs/blob/master/ontoportal_web_ui/production/config/database.yml)                                   | Defines database connection settings for each Rails environment (`development`, `test`, `production`, `appliance`). Uses MySQL (`mysql2` gem). The `appliance` environment uses the `bp_ui_appliance` user. |
| [`config/bioportal_config_appliance.rb`](https://github.com/ontoportal-astro/ontoportal-configs/blob/master/ontoportal_web_ui/production/config/bioportal_config_appliance.rb) | Main configuration for the OntoPortal appliance instance (`bioportal_web_ui`). Includes system-wide settings, external integrations, service URLs, and feature toggles.                                     |

**✅ Key Features in `bioportal_config_appliance.rb`:**
   * Site branding, URLs, API keys, logging, mailing
   * Integrations: Bugsnag, Google Analytics
   * Feature toggles for:
      * Annotator
      * Resource Index
      * FAIRness assessment
      * REST, SPARQL, BioMixer, reCAPTCHA, SMTP
   * Inter-portal mappings: AgroPortal, NCBO, SIFR

### 🔧 API Configuration

| File                                                                                                                                            | Purpose                                                                                                    |
| ----------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| [`appliance.rb`](https://github.com/ontoportal-astro/ontoportal-configs/blob/master/ontologies_api/production/config/environments/appliance.rb) | Main config for the OntoPortal API (backend). Especially important for NCBO Cron jobs and portal behavior. |

**✅ Key Responsibilities:**
   * Hostname & URL setup: `$HOSTNAME`, `$REST_URL_PREFIX`
   * Goo backend config: triple store settings (e.g., Virtuoso on `8890`)
   * Redis services: backend cache, HTTP cache, analytics
   * UI theming: `ui_name`, `title`, `color`
   * Federated portals: EcoPortal, EarthPortal, BiodivPortal
   * OAuth providers: GitHub, ORCID, Google, Keycloak

---

### 🌐 Localization Files

| File                                                                                                | Purpose                                                                                                      |
| --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| [`en.yml`](https://github.com/ontoportal-astro/ontoportal_web_ui/blob/master/config/locales/en.yml) |Provide localized UI strings for English. Used for multilingual support across the OntoPortal UI.|
| [`fr.yml`](https://github.com/ontoportal-astro/ontoportal_web_ui/blob/master/config/locales/fr.yml) | Provide localized UI strings for English and French. Used for multilingual support across the OntoPortal UI. |

**✅ Content Includes:**
   * Labels, buttons, headers
   * Error messages
   * Example: homepage welcome title, annotator and recommender texts

---

## 📌 Summary Table

| File                            | Purpose                                               |
| ------------------------------- | ----------------------------------------------------- |
| `appliance.rb`                  | Core runtime config: hostnames, services, UI, backend |
| `en.yml` / `fr.yml`             | UI text localization                                  |
| `bioportal_config_appliance.rb` | Auto-generated UI config derived from backend         |
| `database.yml`                  | Rails database connection settings                    |

---

### ⚠️ Warning

> These files should be treated as **read-only**. Any updates must be made in their source and recompiled appropriately.