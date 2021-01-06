# Ownership Benchmark Results from 2021-01-06 13:51:52 (+0100)

- Start Time: 2021-01-06 13:51:52 (+0100)
- End Time: 2021-01-06 14:01:00 (+0100)
- Contracts Analyzed: 10
- Total Functions Identified: 12

## Configuration

| Name                    | Value |
| :---------------------- | :---- |
| Ithildin Version        | 0.1.3 |
| Analysis Strategy       | Ownership |
| Compiler Target Version | ^0.7.0 |
| Execution Timeout       | 60 (sec) |
| Max Graph Depth         | 128 |
| Random Seed             | 888 |
| Verification Ratio      | 0.5 |
| Filename                | compiler.csv |
| File SHA-256 Checksum   | da6ff7713dd5f1275bdff05fd004dc19114e450be922900d37c27bbf92288898 |

## Statistics

### Total TP, FP, TN, FN

| Metric          | Value |
| :-------------- | ----: |
| True Positives  | 6 |
| False Positives | 0 |
| True Negatives  | 187 |
| False Negatives | 1 |

### Precision and Recall

| Metric    | Value  |
| :-------- | -----: |
| Precision | 1.0 |
| Recall    | 0.8571 |

## Analyzed Contracts Table

| Contract Address | Index | Compiler | Total Detections | TP | FP | TN | FN | Verified |
| :--------------- | :---- | :------- | ---------------: | :- | :- | :- | :- | :------: |
| 0x7f628bdabde2c6c4cfc57f3f7683cd6034054e3a | 38919 | 0.7.0 | 6 | n/a | n/a | n/a | n/a |  |
| 0xc37b7f9a8a2d115da7930f71d1adffe836e9bf1c | 39075 | 0.7.0 | 0 | n/a | n/a | n/a | n/a |  |
| 0xde4ee8057785a7e8e800db58f9784845a5c2cbd6 | 47432 | 0.7.0 | 0 | 0 | 0 | 7 | 0 | :heavy_check_mark: |
| 0xaa6738bed711279386cd8bc36b1cde1da20bf557 | 48114 | 0.7.2 | 2 | 2 | 0 | 6 | 0 | :heavy_check_mark: |
| 0xe8e158fb79487e0fdb4ba8aefc56a25cd9b493cb | 55230 | 0.7.0 | 4 | 4 | 0 | 46 | 0 | :heavy_check_mark: |
| 0x339c1e0175754dcb862a552d57448db5e7513e16 | 117277 | 0.7.4 | 0 | 0 | 0 | 1 | 0 | :heavy_check_mark: |
| 0x37e7ca2485a5bb6aa5183f26131d9484609288d9 | 121664 | 0.7.5 | 0 | n/a | n/a | n/a | n/a |  |
| 0x0c3fe9ed7b2c833228a3d4023a8dfe9250da44d8 | 122030 | 0.7.5 | 0 | 0 | 0 | 40 | 1 | :heavy_check_mark: |
| 0xac27423fe4394a7196020ef4e9fd0a6a73fa744c | 122752 | 0.7.5 | 0 | 0 | 0 | 87 | 0 | :heavy_check_mark: |
| 0x15ef99acadf47f34048591b466351d8bea0732e8 | 124087 | 0.7.2 | 0 | n/a | n/a | n/a | n/a |  |