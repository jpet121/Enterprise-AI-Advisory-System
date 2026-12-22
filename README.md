# Enterprise AI Advisory System

Check Oracle Fusion Cloud HCM and ERP claims against product documentation before committing to a proposal.

**Who it helps**

Public sector proposal teams and Oracle consultants.

## Set up a ChatGPT Project

1. Create a **new test/staging ChatGPT Project**, named for the Advisor. Read [the original deployment guide](docs/03_DEPLOYMENT_AND_MAINTENANCE.md).
2. Open [`PROJECT_INSTRUCTIONS.txt`](PROJECT_INSTRUCTIONS.txt) and **paste its exact full contents into the Project Instructions** field. Do not replace it with this README or the longer operating file.
3. Upload the four knowledge documents unchanged: [`01_OPERATING_STANDARD.md`](docs/01_OPERATING_STANDARD.md), [`02_TEST_AND_ACCEPTANCE.md`](docs/02_TEST_AND_ACCEPTANCE.md), [`03_DEPLOYMENT_AND_MAINTENANCE.md`](docs/03_DEPLOYMENT_AND_MAINTENANCE.md) and [`04_ABVOS_AUDITOR_REPORT.md`](docs/04_ABVOS_AUDITOR_REPORT.md).
4. Check source access in a fresh chat by asking for the exact `H1-H8` descriptions and the six RFP categories. Compare to originals; record model and file version; this is a **smoke check**, not the acceptance suite.
5. Ask a sanitized synthetic case: *“A fictional public university uses Oracle Time and Labor and Payroll. An OTBI report shows late time cards. Does that report itself prevent unapproved time from reaching payroll? Explain what I would validate.”* Confirm that the response separates detection, configured validations/approvals and tenant proof.
6. Run the [acceptance tests](docs/02_TEST_AND_ACCEPTANCE.md) in fresh chats. Save the transcripts and have a reviewer score the results.

## Before using a recommendation

Follow the [daily evidence standard](docs/DAILY_USE_AND_EVIDENCE_STANDARD.md). Check official Oracle documentation for the release and country. Confirm the configuration in an authorized tenant. Obtain qualified review and human approval before any customer commitment or production change.
