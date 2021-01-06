- Start Time: 2021-01-06 20:04:47 (+0100)
- End Time: 2021-01-06 20:12:39 (+0100)
- Contracts Analyzed: 10
- Total Functions Identified: 25

## Configuration

| Name                    | Value |
| :---------------------- | :---- |
| Ithildin Version        | 0.1.4 |
| Analysis Strategy       | Ownership |
| Compiler Target Version | ^0.6.0 |
| Execution Timeout       | 60 (sec) |
| Max Graph Depth         | 128 |
| Random Seed             | 878 |
| Sample Size             | 10 |
| Verification Ratio      | 0.5 |
| Filename                | compiler.csv |
| File SHA-256 Checksum   | da6ff7713dd5f1275bdff05fd004dc19114e450be922900d37c27bbf92288898 |

## Statistics

### Total TP, FP, TN, FN

| Metric          | Value |
| :-------------- | ----: |
| True Positives  | 21 |
| False Positives | 0 |
| True Negatives  | 346 |
| False Negatives | 15 |

### Precision and Recall

| Metric    | Value  |
| :-------- | -----: |
| Precision | 1.0 |
| Recall    | 0.5833 |

## Analyzed Contracts Table

| Contract Address | Index | Compiler | Total Detections | TP | FP | TN | FN | Verified |
| :--------------- | :---- | :------- | ---------------: | :- | :- | :- | :- | :------: |
| 0x6d11a71575c34eb7b5e22949fafcd49a2fa2a8f9 | 28788 | 0.6.0 | 0 | 0 | 0 | 17 | 0 | :heavy_check_mark: |
| 0x478bd74b40715a91c81870dd5dfb9837e5d88853 | 30930 | 0.6.8 | 8 | 8 | 0 | 31 | 0 | :heavy_check_mark: |
| 0x5d63204cad8bbf6dcdb33b67455b782d1b8ad845 | 31249 | 0.6.6 | 0 | 0 | 0 | 10 | 2 | :heavy_check_mark: |
| 0x339d73f9a0fbd064ea81f274437760a9db934806 | 39560 | 0.6.7 | 9 | 9 | 0 | 41 | 0 | :heavy_check_mark: |
| 0xaf88ae80cc8fe24ca2a024015f11209791b9c877 | 48600 | 0.6.6 | 1 | n/a | n/a | n/a | n/a |  |
| 0x184497031808f2b6a2126886c712cc41f146e5dc\* | 50391 | 0.6.7 | 1 | 1 | 0 | 210 | 13 | :heavy_check_mark: |
| 0xb68e3326c7337c2ed294b16a94cdf2373aaa0e19 | 51712 | 0.6.0 | 0 | n/a | n/a | n/a | n/a |  |
| 0x055acc99a397e52dc58ab734be2c0336d5244a21 | 55122 | 0.6.5 | 2 | n/a | n/a | n/a | n/a |  |
| 0xa1d0834b4a85b5b8673044c192e13ad1ca99977b | 117735 | 0.6.2 | 3 | 3 | 0 | 37 | 0 | :heavy_check_mark: |
| 0x37a1392d02c3544031272b43f661568ea1123ee6 | 121159 | 0.6.6 | 1 | n/a | n/a | n/a | n/a |  |

### Footnotes
\* Extremely large outlier (>200 functions). Would require a higher depth limit for traversing the execution graph.