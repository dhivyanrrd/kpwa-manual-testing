# KPWA | Manual testing
Dhivyan tested the Karnataka Paravar Welfare Association community portal on a local, pre-launch build. The project covers registration, member login, navigation, profiles, contributions and member services.

## Results
The [126 test scenarios](KPWA_Test_Scenarios.xlsx) describe planned coverage. The [current findings register](KPWA_Findings.xlsx) contains 72 reported items, including 63 defects and 9 suggested improvements. Scenario counts do not represent passed tests.

| Review | Defects | Improvements | Total |
|---|---:|---:|---:|
| Original review | 60 | 9 | 69 |
| 25 December 2026 follow-up | 3 | 0 | 3 |
| Combined | 63 | 9 | 72 |

## Follow-up findings
[Read the reproduction steps, expected and actual results, and proposed regression checks](Follow-up.md).

| ID | Observed behaviour | Related scenarios |
|---|---|---|
| UI-02 | After logout, a second OTP request within 60 seconds reports success without delivering a fresh code. | TS_037, TS_043, TS_044, TS_048, TS_049 |
| UI-03 | Privacy Policy, Terms of Use and Sitemap have no destinations. | TS_108 |
| UI-06 | Registration stores a one-digit PIN for an Indian address. | TS_019 |

The three new defects await triage and retesting. The original closure report covers only the first 69 findings. Screenshot filenames in the register refer to the original evidence. Screenshots are not included.

## Supporting documents
- [Original bug report](baseline/KPWA_Bug_Report.xlsx), [grouped findings](baseline/KPWA_Bug_Summary.pdf) and [conditional closure report](baseline/KPWA_Test_Closure_Report.pdf)
- [Registration execution templates](templates/) with unexecuted cases marked “Not Tested”
- [Original PDF exports](source/) of the scenario list, bug list and initial registration sheet

[QA portfolio](https://dhivyan-qa.pages.dev/#work) · [LinkedIn](https://www.linkedin.com/in/dhivyan-rd/)
