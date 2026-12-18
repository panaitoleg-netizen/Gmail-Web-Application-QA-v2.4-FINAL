# Packaging and consistency audit — Gmail v2.4

- Repository inventory and README links were checked against the current default-branch tree.
- README navigation now highlights three recruiter-facing entry points: the Project Overview PDF, the 80-case Test Cases and Traceability workbook, and the Test Summary Report PDF.
- Editable DOCX files and read-only PDF copies remain available in a separate supporting-documentation table; neither format has been removed.
- The portfolio contents inventory now reflects the actual repository root layout and current filenames.
- Test-case workbook contains 80 data rows in the curated suite.
- Selection: 10 Critical, 66 High (including the eight normalized source entries originally misspelled "Hight"), 2 Medium and 2 Low.
- Historical source STR results are reported as 138 planned/executed, 133 passed, 5 failed; these are not results for the curated 80-case subset.
- Five source-reported findings and their regression checks are retained. Retests remain Not Run.
- Known inconsistencies for TC-GUI-005 and TC-US-017 remain disclosed; they have not been silently reconciled.
- Evidence folder correctly states that no original screenshots/recordings were supplied.
- Document author metadata cleared in the supplied source package.

No new test execution, defect fix, retest or evidence has been invented. The documentation package is ready for portfolio review, with historical execution limitations explicitly disclosed.
