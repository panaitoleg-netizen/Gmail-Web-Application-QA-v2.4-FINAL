# Gmail Web Application — Manual QA Portfolio

**Portfolio version:** v2.4  
**Project type:** Manual QA / Web Application Testing  
**Review status:** The documentation package is prepared for portfolio review. It includes an 80-case risk-prioritized test suite and supporting QA documentation.

## Project overview

This independent portfolio exercise applies a structured manual QA approach to an anonymized Gmail web application project baseline. It demonstrates requirements analysis, test planning, risk-based test design, traceability, defect communication, regression planning and test reporting. It is not an official Gmail audit and does not describe Google's internal implementation.

## Scope of test coverage

- Registration and authentication
- Email composition and delivery
- Attachments
- Search
- Labels
- Mailbox management
- Graphical user interface and usability
- Localization
- Browser compatibility

## Start here

| Priority | Artifact | What it contains |
|---|---|---|
| 1 | [Project overview (PDF)](reports/Gmail_QA_Project_Overview_v2.4.pdf) | Project context, objectives and scope |
| 2 | [Test cases and traceability (XLSX)](Gmail_QA_Test_Cases_and_Traceability_v2.2.xlsx) | 80 risk-prioritized test cases and traceability |
| 3 | [Test summary report (PDF)](reports/Gmail_Test_Summary_Report_v2.0.pdf) | Summary of the source execution results and project limitations |

## Supporting documentation

The repository keeps the three main review files easy to find. Additional documents are grouped by purpose. DOCX files are editable sources; PDFs are read-only copies for convenient review.

| Document | Editable source | Read-only copy |
|---|---|---|
| Project overview | [DOCX](docs/Gmail_QA_Project_Overview_v2.4.docx) | [PDF](reports/Gmail_QA_Project_Overview_v2.4.pdf) |
| SRS — Requirements baseline | [DOCX](docs/Gmail_SRS_Requirements_Baseline_v3.0.docx) | [PDF](docs/Gmail_SRS_Requirements_Baseline_v3.0.pdf) |
| Software Test Plan | [DOCX](docs/Gmail_Software_Test_Plan_v2.0.docx) | [PDF](docs/Gmail_Software_Test_Plan_v2.0.pdf) |
| Defect register and regression plan | [DOCX](docs/Gmail_Defect_Register_and_Regression_Plan_v2.0.docx) | [PDF](docs/Gmail_Defect_Register_and_Regression_Plan_v2.0.pdf) |
| Test Summary Report | [DOCX](docs/Gmail_Test_Summary_Report_v2.0.docx) | [PDF](reports/Gmail_Test_Summary_Report_v2.0.pdf) |

## Test suite and execution context

The curated portfolio contains **80 risk-prioritized test cases**. The anonymized source baseline reports **five findings** and includes corresponding defect-specific regression scenarios.

The historical source execution results are presented separately from the curated 80-case suite. Regression retests are documented as **Not Run**, as no post-fix execution evidence was included in the supplied baseline. The portfolio therefore distinguishes test design, historical execution records and post-fix verification without implying that they are the same activity.

The source baseline also contains known data inconsistencies for **TC-GUI-005** and **TC-US-017**. These are retained and documented in the audit notes so that the source record is transparent.

## Evidence status

The supplied source archive did not include original screenshots or screen recordings. No illustrative or fabricated images are presented as execution evidence. Any future evidence should be genuine, captured during an actual test or retest, linked to the relevant test or defect ID, and accompanied by environment details.

## Important limitations

- This is an independent manual QA portfolio and documentation exercise, not an official Gmail audit or a statement about Google's internal implementation.
- Historical source results and the curated 80-case suite are separate reporting views.
- Regression retests remain **Not Run** pending post-fix execution evidence.
- Known source-data inconsistencies are disclosed rather than silently reconciled.
- Use synthetic test data only. Do not publish real account credentials, personal messages or personal data.

## Skills demonstrated

Test analysis · Test design · Risk-based testing · Functional testing · Requirements traceability · Defect reporting · Regression test design · Test documentation · QA reporting

## Repository guide

- Editable project documentation and read-only reports are grouped under `docs/` and `reports/`.
- [Project description](GitHub_Project_Description.md)
- [Portfolio contents and file inventory](docs/PORTFOLIO_CONTENTS.txt)
- [Packaging and consistency audit notes](docs/PORTFOLIO_AUDIT_NOTES.md)

---

*The v2.4 documentation package is ready for portfolio review. Historical execution context and evidence limitations are disclosed in the relevant sections.*
