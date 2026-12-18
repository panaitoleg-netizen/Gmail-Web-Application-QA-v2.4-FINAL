# Gmail Web Application — Manual QA Portfolio

**Portfolio version:** v2.4  
**Project type:** Manual QA / Web Application Testing  
**Review status:** The documentation package is organized and ready for portfolio review. It contains a curated 80-case risk-prioritized suite and supporting QA artifacts. Historical source execution results are reported separately; no new execution or post-fix retest is claimed.

## Project overview

This portfolio demonstrates a structured manual QA approach applied to the Gmail web application using an anonymized project baseline. It showcases requirements analysis, test planning, risk-based test design, requirements traceability, defect communication, regression planning and test reporting.

The portfolio is an independent QA documentation exercise. It is not an official Gmail audit and does not describe Google's internal implementation.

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
| 1 | [Project overview (PDF)](Gmail_QA_Project_Overview_v2.4.pdf) | Short introduction to the project and its scope |
| 2 | [Test cases and traceability (XLSX)](Gmail_QA_Test_Cases_and_Traceability_v2.2.xlsx) | 80 risk-prioritized test cases and traceability |
| 3 | [Test summary report (PDF)](Gmail_Test_Summary_Report_v2.0.pdf) | Consolidated summary of the source results and limitations |

## Supporting documentation

Editable DOCX versions are provided for reviewers who want to inspect or reuse the documentation. PDF versions are provided for convenient reading.

| Document | Editable source | Read-only copy |
|---|---|---|
| Project overview | [DOCX](Gmail_QA_Project_Overview_v2.4.docx) | [PDF](Gmail_QA_Project_Overview_v2.4.pdf) |
| SRS — Requirements baseline | [DOCX](Gmail_SRS_Requirements_Baseline_v3.0.docx) | [PDF](Gmail_SRS_Requirements_Baseline_v3.0.pdf) |
| Software Test Plan | [DOCX](Gmail_Software_Test_Plan_v2.0.docx) | [PDF](Gmail_Software_Test_Plan_v2.0.pdf) |
| Defect register and regression plan | [DOCX](Gmail_Defect_Register_and_Regression_Plan_v2.0.docx) | [PDF](Gmail_Defect_Register_and_Regression_Plan_v2.0.pdf) |
| Test Summary Report | [DOCX](Gmail_Test_Summary_Report_v2.0.docx) | [PDF](Gmail_Test_Summary_Report_v2.0.pdf) |

Additional project records:

- [Project description](GitHub_Project_Description.md)
- [Portfolio contents and file inventory](PORTFOLIO_CONTENTS.txt)
- [Packaging and consistency audit notes](PORTFOLIO_AUDIT_NOTES.md)

## Test suite and execution integrity

The curated portfolio includes **80 risk-prioritized test cases**. The source baseline also reports **five findings**, with corresponding defect-specific regression scenarios.

Historical execution results belong to the supplied source baseline. They must not be interpreted as a fresh execution of all 80 curated cases. Regression retests are recorded as **Not Run** because no post-fix execution evidence was supplied. No defect should be considered fixed without a documented retest and supporting evidence.

## Evidence status

The supplied source archive did not include original screenshots or screen recordings. This repository therefore does not present fabricated or illustrative images as execution evidence. Any future evidence should be genuine, captured during an actual test or retest, linked to the relevant test or defect ID, and accompanied by environment details.

## Important limitations

- This is an independent manual QA portfolio and documentation exercise, not an official Gmail audit or a statement about Google's internal implementation.
- Historical source results and the curated 80-case suite are separate reporting views.
- Regression retests remain **Not Run** in the absence of post-fix evidence.
- The source baseline contains known inconsistencies for TC-GUI-005 and TC-US-017; they remain disclosed in the audit notes rather than being silently reconciled.
- Use synthetic test data only. Do not publish real account credentials, personal messages or personal data.

## Skills demonstrated

Test analysis · Test design · Risk-based testing · Functional testing · Requirements traceability · Defect reporting · Regression test design · Test documentation · QA reporting

---

*The v2.4 package is ready for portfolio review as a documentation deliverable. Its historical execution limitations and evidence gaps are explicitly disclosed.*
