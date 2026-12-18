# dopplertask for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for dopplertask 0.15.0,
packaged unmodified from the official upstream Docker image.
Official site: https://www.dopplertask.com
Help / documentation: https://github.com/dopplertask/dopplertask
Source repository: https://github.com/fe2131-art/tos-dopplertask
Publisher: fe2131-art

## Package contents

The submitted package (`dopplertask-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `dopplertask-fe2131art.lang`, `dopplertask-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-dopplertask#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-dopplertask (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: (1) Steps/connectors: the 81 built-in steps connect to outside services only when the owner configures a task and credentials for them; destinations are whatever the owner enters (Elasticsearch, Kafka, MongoDB, MySQL, PostgreSQL, Redis, MQTT, SSH/SCP, mail servers, Slack, Google Sheets/Drive/Calendar, Jira, Linear, OpenAI and similar). Only the data that step needs is sent; with no task configured, no such connection happens. (2) Built-in AI assistant: only when the owner sets DOPPLERTASK_ASSISTANT_OPENAI_KEY; it then calls an OpenAI-compatible API (default https://api.openai.com/v1, default model gpt-5) and sends the task text. No key is set in this package, so no call happens. (3) OIDC SSO / account OAuth: DOPPLERTASK_SSO_* and DOPPLERTASK_ACCOUNTS_REDIRECT_URI are unset; no SSO provider or external account is contacted. (4) Webhooks/triggers/MCP: incoming webhooks at /hooks/<key> and MCP at /mcp; outbound polling only for tasks whose trigger the owner enables. DOPPLERTASK_PUBLIC_URL is unset, so subscription-type triggers cannot be enabled. (5) Update checks and telemetry: none. A full source grep of the upstream 0.15.0 tree (Java backend + frontend JS) found no update-check, telemetry or analytics code; updates are manual. (6) SMTP: unset; mail steps work only when the owner configures credentials. (7) Upgrade-path fetch: only if a pre-0.14.7 database exists, the first start fetches H2 1.4.199 from Maven Central (repo1.maven.org) once to convert it; a fresh install has no old database, so no fetch happens. This package is not affiliated with or endorsed by the DopplerTask project.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: (1) Steps/connectors: the 81 built-in steps connect to outside services only when the owner configures a task and credentials for them; destinations are whatever the owner enters (Elasticsearch, Kafka, MongoDB, MySQL, PostgreSQL, Redis, MQTT, SSH/SCP, mail servers, Slack, Google Sheets/Drive/Calendar, Jira, Linear, OpenAI and similar). Only the data that step needs is sent; with no task configured, no such connection happens. (2) Built-in AI assistant: only when the owner sets DOPPLERTASK_ASSISTANT_OPENAI_KEY; it then calls an OpenAI-compatible API (default https://api.openai.com/v1, default model gpt-5) and sends the task text. No key is set in this package, so no call happens. (3) OIDC SSO / account OAuth: DOPPLERTASK_SSO_* and DOPPLERTASK_ACCOUNTS_REDIRECT_URI are unset; no SSO provider or external account is contacted. (4) Webhooks/triggers/MCP: incoming webhooks at /hooks/<key> and MCP at /mcp; outbound polling only for tasks whose trigger the owner enables. DOPPLERTASK_PUBLIC_URL is unset, so subscription-type triggers cannot be enabled. (5) Update checks and telemetry: none. A full source grep of the upstream 0.15.0 tree (Java backend + frontend JS) found no update-check, telemetry or analytics code; updates are manual. (6) SMTP: unset; mail steps work only when the owner configures credentials. (7) Upgrade-path fetch: only if a pre-0.14.7 database exists, the first start fetches H2 1.4.199 from Maven Central (repo1.maven.org) once to convert it; a fresh install has no old database, so no fetch happens. This package is not affiliated with or endorsed by the DopplerTask project.
