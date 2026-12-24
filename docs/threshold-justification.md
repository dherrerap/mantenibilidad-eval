# Justification and traceability of metrics and thresholds

## What each standard contributes to the framework's metrics and thresholds

| Standard             | Contributes                                                                                                                                                       | Does not contribute                                                                                        |
| -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| ISO/IEC 25010 (2023) | The definition of maintainability and of its five subcharacteristics (it does not mention the decision points, so it assigns them to none)                         | No measure and no threshold: it is a quality model                                                         |
| ISO/IEC 25023 (2016) | The measurement functions, of the form X = A/B or X = 1 − A/B; the subcharacteristic under which it places each measure; the recommendation level of each measure; the conformance requirements of Clause 2 | No cut-off value                                                                                           |
| ISO/IEC 5055 (2021)  | Default numeric thresholds for several of the 29 maintainability weaknesses; counting occurrences as the way of scoring; normalization by size                    | Nothing on relational schemas, dependency obsolescence, communication contracts or test coverage           |
| IEEE Std 1028 (2008) | The review process: roles, entry and exit criteria, anomaly ranking scale and inspection rates                                                                    | No product metric and no code threshold                                                                    |

## Thresholds with exact normative backing

| Threshold of the instrument          | Value     | Criterion it decides               | Source               | Weakness or clause                                   |
| ------------------------------------ | --------- | ---------------------------------- | -------------------- | ---------------------------------------------------- |
| Cyclomatic complexity per function   | 20        | Cyclomatic complexity, C1 and C2   | ISO/IEC 5055 (2021)  | CWE-1121, excessive McCabe cyclomatic complexity     |
| Fan-out per function                 | 5         | Cohesion, C1                       | ISO/IEC 5055 (2021)  | CWE-1048, excessive coupling or fan-out              |
| Lines of code per file               | 1000      | Cohesion, C4                       | ISO/IEC 5055 (2021)  | CWE-1080, file with an excessive number of lines     |
| Size component of the god module     | 1000      | Cohesion, C3                       | ISO/IEC 5055 (2021)  | CWE-1080                                             |
| Inheritance depth                    | 7         | Hierarchies, C1                    | ISO/IEC 5055 (2021)  | CWE-1074, class with excessively deep inheritance    |
| Direct child classes                 | 10        | Hierarchies, C2                    | ISO/IEC 5055 (2021)  | CWE-1086, class with an excessive number of children |
| Structurally dead files              | 0         | Coupling, C5                       | ISO/IEC 5055 (2021)  | CWE-561, dead code                                   |
| Parameters per function              | 7         | ASCMM indicator (informational)    | ISO/IEC 5055 (2021)  | CWE-1064, signature with too many parameters         |

## Thresholds with partial normative backing

The standard supports the measure but not the exact value: it either counts occurrences without publishing a default value (zero
count), or publishes a value that is applied here on another basis or granularity (alternate), or supplies only the measurement
function, with no cut-off (function only).

| Threshold                                | Value         | Criterion it decides                  | Type of backing | Source and deviation                                                                                    |
| ---------------------------------------- | ------------- | ------------------------------------- | --------------- | ------------------------------------------------------------------------------------------------------- |
| Layer violations for _Meets_             | 0%            | Layers, C2                            | Zero count      | ISO/IEC 5055, CWE-1054: scored by counting occurrences, with no default value                           |
| Occurrences of informational weaknesses  | 0             | ASCMM indicators (informational)      | Zero count      | ISO/IEC 5055, CWE-480, 570, 571, 783 and 1095                                                            |
| Outgoing dependencies per module         | 10            | Coupling, C2 (numerator)              | Alternate       | ISO/IEC 5055, CWE-1048: 5 references per function; here, 10 distinct dependencies per module            |
| Duplicated lines                         | 10%           | Cyclomatic complexity, C3             | Alternate       | ISO/IEC 5055, CWE-1041: 10% of the statements of each clone instance; here, lines of the whole app      |
| Commented-out code per function          | 2%            | ASCMM indicator (informational)       | Alternate       | ISO/IEC 5055, CWE-1085: commented-out statements; here, commented-out lines of the function             |
| Severity scale                           | 4 ranks       | Severity of every point               | Alternate       | IEEE Std 1028, 6.8.3: the scale ranks anomalies by the seriousness of their consequences; here it is assigned to the levels (Fails → Critical, Partial → Marginal, Meets → Negligible), a correspondence of this framework |
| Props per component                      | 7             | Supplementary indicator (informational) | Alternate     | ISO/IEC 5055, CWE-1064: parameters of a function, applied to the props of a React component             |
| X of cyclomatic complexity               | 0.95 and 0.98 | Cyclomatic complexity, C1 and C2      | Function only   | ISO/IEC 25023, MMo-2-S: X = 1 − A/B, with no cut-off                                                    |
| X of coupling of components              | 0.90          | Coupling, C2                          | Function only   | ISO/IEC 25023, MMo-1-G: X = A/B, with no cut-off                                                        |
| System log completeness                  | 80%           | Observability, C1                     | Function only   | ISO/IEC 25023, MAn-1-G: X = A/B, with no cut-off                                                        |

## Thresholds without backing in the standards of the study

Values marked "expert consultation" come from the consultation of PIA02 (section 4.3), not from a standard.

| Threshold                              | Value               | Criterion or effect                     | Decides a verdict              |
| -------------------------------------- | ------------------- | --------------------------------------- | ------------------------------ |
| Subcharacteristic weights              | 30 / 24 / 24 / 22%  | Overall score                           | Yes                            |
| Aggregation of the points within each subcharacteristic | Weighted mean with the weights of the expert consultation (`point_weights`, 0.78 to 1.33) | Effective weight of each point in the overall score (2.9% to 16.7% with the 11 points scored; without the weights it would be 3.4% to 18.4%) | Yes |
| Assignment of the points to the subcharacteristics (Table 24) | 16 links; 3 follow ISO/IEC 25023 (coupling and cyclomatic complexity → modularity, MMo-1-G and MMo-2-S; observability → analysability, MAn-1-G) and 13 are a decision of this framework | Score of each subcharacteristic and effective weight of each point | Yes |
| Minimum fraction for _Partial_         | 0.5                 | Level of every point                    | Yes                            |
| Weight of the criteria within a point  | All equal; the actual minimum for _Partial_ ranges from 50% to 67% depending on how many criteria the point has | Level of every point except Layers | Yes |
| Veto criteria                          | Contracts C1 (a contract exists) and Tests C2 (tests exist); passing tests is Tests C5, without veto, per the expert consultation | Level of Contracts and of Tests | Yes (redundant in Contracts: without a contract C2–C4 are not met either) |
| Score per level                        | 1 / 0.5 / 0         | Score of every subcharacteristic        | Yes                            |
| Layer violations for _Partial_         | 5%                  | Layers, C2                              | Yes                            |
| Minimum identifiable layers            | 2                   | Layers, C1                              | Yes                            |
| Functions with excessive fan-out       | 5%                  | Cohesion, C1                            | Yes                            |
| Minimum _Decoupling Level_             | 60%                 | Cohesion, C2                            | Yes                            |
| Fan-in of the god module               | 8                   | Cohesion, C3                            | Only with accepted heuristics  |
| Dependencies with an outdated major version | 5% (median of the expert consultation, no consensus) | Technologies, C3 | Yes |
| High or critical vulnerabilities       | 0                   | Technologies, C4                        | Yes                            |
| Maximum _Propagation Cost_             | 20%                 | Coupling, C3                            | Yes                            |
| Unused dependencies                    | 10%                 | Coupling, C4                            | Yes                            |
| Columns with a declared constraint     | 50%                 | Data model, C3                          | Yes                            |
| Query filters without an index         | 0%                  | Data model, C4                          | Yes                            |
| Contract coverage of the routes        | 100% (median of the expert consultation) | Contracts, C3        | Yes                            |
| Line coverage                          | 80% (median of the expert consultation) | Tests, C3             | Yes                            |
| Branch coverage                        | 80% (median of the expert consultation) | Tests, C4             | Yes                            |
| Semaphore cut-offs                     | 90 and 40 (green per the expert consultation) | State of the risk dashboard | Yes                   |
| Escalation by Critical severity        | Off, because the expert consultation did not back it (`risk_dashboard.escalation`); when on, a Critical point turns its subcharacteristic red | State of the risk dashboard | No, while it is off |
| Additional Knip entry points           | 7 names and 2 patterns | Coupling, C5, detection              | Yes, indirectly                |
| Inclusion of _devDependencies_         | false               | Coupling, C4, denominator               | Yes, indirectly                |
| Network literal with an environment fallback | false         | Configuration, C1, detection            | Yes, indirectly                |
| Supported runtime versions             | table               | Technologies, C2                        | Yes, with an external source   |
| Cognitive complexity per function      | 15                  | Informational                           | No                             |
| Minimum clone lines and tokens         | 5 and 50            | Cyclomatic complexity, C3, detection    | Yes, indirectly                |
| Repetitions of a duplicated literal    | 3 and exemptions    | Configuration, C2, detection (S1192; the minimum length of 10 is fixed by the rule) | Yes, indirectly |
| Test line ratio                        | 0.3                 | Informational                           | No                             |
| Functions with JSDoc                   | 50%                 | Informational                           | No                             |
| Lines per component                    | 150                 | Informational                           | No                             |
| Contract fields present                | 80%                 | Informational                           | No                             |
| Hotspots per indicator                 | 5                   | Presentation                            | No                             |

## References

IEEE. (2008). _IEEE Std 1028-2008: IEEE standard for software reviews and audits_. Institute of Electrical and Electronics Engineers.

ISO/IEC. (2016). _ISO/IEC 25023:2016. Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Measurement of system and software product quality_. International Organization for Standardization.

ISO/IEC. (2021). _ISO/IEC 5055:2021. Information technology — Software measurement — Software quality measurement — Automated source code quality measures_. International Organization for Standardization.

ISO/IEC. (2023). _ISO/IEC 25010:2023. Systems and software engineering — Systems and software Quality Requirements and Evaluation (SQuaRE) — Product quality model_. International Organization for Standardization.
