# Route-based scoring for multi-aircraft eVTOL missions with a fixed PPO policy

Mete Cantekin and İbrahim Furkan İnce · LIMULUS · v1.0.0

Five supplementary archives contain simulation summaries and Python checks for four-aircraft missions. The release separates development cases from paired comparisons in eight evaluation worlds and a thermal pilot in four additional worlds. The checks reproduce reported comparisons from the supplied records. The simulator, full flight traces and policy weights are excluded.

## Reproduce the comparisons

Use Python 3.11 or later with the standard library. Extract each file in [supplements](supplements) into a separate directory. Run each command from the corresponding extracted directory. The default checks run offline.

| Archive | Command | Evidence |
|---|---|---|
| [ESM 1](supplements/ESM_1.zip) | python -B verify_context.py | Historical comparisons and the separate contextual bank of eight nominal and eight closure worlds |
| [ESM 2](supplements/ESM_2.zip) | python -B verify_b90.py | B90 development rerun with source assistance and 198 matching decision fingerprints |
| [ESM 3](supplements/ESM_3.zip) | python -B verify_bank16.py | Unified development bank with fixed weights and revised guidance |
| [ESM 4](supplements/ESM_4.zip) | python -B verify_development.py | A90 and D70 development pairs |
| [ESM 4](supplements/ESM_4.zip) | python -B verify_routes.py | Four scoring arms in eight evaluation worlds with a shared control for the heading comparison |
| [ESM 5](supplements/ESM_5.zip) | python -B verify_thermal.py | Two frozen checkpoints and three arms in four shared worlds, including within-state command comparisons |

## Interpretation

Keep the cohorts separate. Development cases informed design choices. Four aircraft share one mission outcome, and multiple methods revisit the same world. A command difference at a sampled state does not by itself establish the cause of a change in a flight-level measurement. The records describe simulation experiments only.

## Attribution and integrity

See [CITATION.cff](CITATION.cff) for authorship and [SHA256SUMS.txt](SHA256SUMS.txt) for file checksums. Python code is covered by the [MIT license](LICENSE). Data and documentation use [CC BY 4.0](LICENSE-DATA).
