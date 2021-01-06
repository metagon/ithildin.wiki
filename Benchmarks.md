# Benchmarks

Benchmarking is performed using the `ithil benchmark` command, that picks a sample of contracts out of a file at random and analyzes them.
After the analysis is finished, it enters an interactive mode where the user has to manually verify the results of a subset of the analyzed contracts.
This subset is also picked at random, and the algorithm picks both positive (i.e. having at least one hit) as well as negative (i.e. having no hits) instances for manual validation.
The benchmarks are completely reproducible.

Below you will find a list of these benchmarks that have been performed so far.

## List of benchmarks

- Ownership
  - [Benchmark Results from 2021-01-06 13:51:52 (+0100)](https://github.com/metagon/ithildin/wiki/Ownership-Benchmark-Results-from-2021-01-06-13:51:52-(-0100))