Benchmarking is performed using the `ithil benchmark` command, that picks a sample of contracts out of a file at random and analyzes them.
After the analysis is finished, it enters an interactive mode where the user has to manually verify the results of a subset of the analyzed contracts.
This subset is also picked at random, and the algorithm picks both positive (i.e. having at least one hit) as well as negative (i.e. having no hits) instances for manual validation.
After the validation is finished the program generates a report in Markdown format containing all the relevant details, as seen in the pages of each individual benchmark in this wiki.
The benchmarks are completely reproducible when using the same configuration.

Below you will find a list of these benchmarks that have been performed so far.

> Note: Due to the large amount of contracts analyzed constraints such as graph depth and execution timeout had to be kept low. Increasing those values will yield less false negatives.

## List of benchmarks

- Ownership
  - [Benchmark Results from 2021-01-06 13:51:52 (10 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9001%E2%80%9006-13:51:52)
  - [Benchmark Results from 2021‐01‐06 20:04:47 (10 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9001%E2%80%9006-20:04:47)
  - [Benchmark Results from 2021‐01‐07 18:38:37 (100 instances)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021%E2%80%9001%E2%80%9007-18:38:37)