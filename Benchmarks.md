Benchmarking is performed using the `ithil benchmark` command, that picks a sample of contracts out of a file at random and analyzes them.
After the analysis is finished, it enters an interactive mode where the user has to manually verify the results of a subset of the analyzed contracts.
This subset is also picked at random, and the algorithm picks both positive (i.e. having at least one hit) as well as negative (i.e. having no hits) instances for manual validation.
After the validation is finished the program generates a report in Markdown format containing all the relevant details, as seen in the pages of each individual benchmark in this wiki.
The benchmarks are completely reproducible when using the same configuration.

From version 0.1.5 and above, a database is being populated with the verification data that the user provides.
Thus, the results don't have to be re-entered again on subsequent runs, making it possible to verify the improvement/decline of a strategy's performance.

Below you will find a list of these benchmarks that have been performed so far.

### List of benchmarks

- Ownership
  - [Benchmark Results from 2021‐02‐20 21:56:05 (148 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9002%E2%80%9020-21:56:05)
  - [Benchmark Results from 2021‐02‐19 20:43:43 (148 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9002%E2%80%9019-20:43:43)
  - [Benchmark Results from 2021‐01‐14 18:35:28 (98 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9001%E2%80%9014-18:35:28)
  - [Benchmark Results from 2021‐01‐06 18:16:38 (5 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9001%E2%80%9014-18:16:38)

- Role Based Access Control
  - [Benchmark Results from 2021‐02‐21 01:10:37 (149 instances)](https://github.com/metagon/ithildin/wiki/Role-Based-Access-Control-Benchmark-Results-from-2021%E2%80%9002%E2%80%9021-01:10:37)

- Hash Lock
  - [Benchmark Results from 2021‐02‐21 10:31:04 (150 instances)](https://github.com/metagon/ithildin/wiki/Hash-lock-Benchmark-Results-from-2021%E2%80%9002%E2%80%9021-10:31:04)

- Multiple Authorization
  - [Benchmark Results from 2021‐02‐21 13:07:32 (150 instances)](https://github.com/metagon/ithildin/wiki/Multiple-Authorization-Benchmark-Results-from-2021%E2%80%9002%E2%80%9021-13:07:32)

### Old benchmarks

> Note: These benchmarks are inaccurate and are only stored here for historical purposes.
The performance of ithildin has now been improved and the method for verifying the results in these iterations left a lot of room for entering false results.

- Ownership
  - [Benchmark Results from 2021-01-06 13:51:52 (10 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9001%E2%80%9006-13:51:52)
  - [Benchmark Results from 2021‐01‐06 20:04:47 (10 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9001%E2%80%9006-20:04:47)
  - [Benchmark Results from 2021‐01‐07 18:38:37 (100 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9001%E2%80%9007-18:38:37)