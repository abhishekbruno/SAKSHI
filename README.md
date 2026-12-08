# SAKSHI

SAKSHI is a computer science project exploring evidence intake, case management, and source traceability for death-investigation workflows. The repository includes a Python backend, a JavaScript browser interface, and a UiPath evidence pipeline.

## Where to start

| Path | What to find there |
| --- | --- |
| [System architecture](SAKSHI_SYSTEM_ARCHITECTURE.md) | Design goals, system boundaries, and the proposed reasoning and verification layers |
| [Backend](backend/app/) | Application code |
| [Backend tests](backend/tests/) | Automated test suite |
| [Frontend](frontend/) | Browser interface and verification scripts |
| [UiPath pipeline](uipath/SakshiEvidencePipeline/README.md) | Pipeline documentation |
| [CI workflow](.github/workflows/ci.yml) | Python and Node versions, test environment, and commands |

## Verification

The CI workflow installs [backend dependencies](backend/requirements.txt) and runs the backend suite with a test database and mock embedding provider. Its frontend checks run from the repository root:

```sh
node frontend/test_login_verification.js
node frontend/test_fir_ingestion_regression.js
```

Use synthetic fixtures for development and demonstrations. Keep case records, personal information, and credentials out of public issues and pull requests.
