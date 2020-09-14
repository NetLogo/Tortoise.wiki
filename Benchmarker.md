## Benchmarker

Tortoise has a benchmarking tool that allows you to run benchmarks in V8 (through NodeJS), SpiderMonkey, and Nashorn to evaluate performance.  SpiderMonkey must be manually installed in order to be used, and must be accessible on your `$PATH` as `spidermonkey`.  Benchmarking results are dumped to the `engine-benchmarks.txt` file at the root of the repository.  To run the benchmarker, simply run the `netLogoWeb/benchmark` task in SBT.

The benchmarker also accepts some options to customize your benchmarking runs.  They are as follows:

  * `--comment`/`--comments`
    * Takes one argument, which is a string comment that will be associated with your benchmarking run.
  * `--quick`
    * Takes no arguments.  Overrides all of the options listed below to force a fast benchmarking run (1 iteration of BZ Benchmark in V8).
  * `--count`/`--iters`/`--num`
    * Takes one argument, which is the number of times you would like the benchmarks run in each engine.  The default value is `3`.
  * `--ticks`
    * Takes one argument, which is the number of ticks to run the `go` procedure of a model for if that model doesn't have its own `benchmark` procedure.  The default is `100`.  Note that `setup` will also be assumed to exist and be run first when using this option.
  * `--engine`
    * Takes one or more arguments, each of which indicates an engine in which the benchmarks should be run.  `node`, `v8`, `google`, or `chrome` indicates V8; `mozilla`, `firefox`, or `spidermonkey` indicates SpiderMonkey; `java`, `oracle`, `rhino`, or `nashorn` indicates Nashorn.

Here are some examples (assuming that these are being run from the root of the repository):

  * `./sbt netLogoWeb/benchmark`
    * Run the benchmarker with the default configuration (3 iterations, all models, all engines)
  * `./sbt 'netLogoWeb/benchmark --quick --comment "Redesigned turtle jumping"'`
    * Run the quick benchmarking mode (1 iteration, BZ Benchmark, only in V8), using the comment "Redesigned turtle jumping"
  * `./sbt 'netLogoWeb/benchmark --iters 5 --engine nashorn --models "Wealth Benchmark" "Heatbugs Benchmark" "Erosion Benchmark"'`
    * Run 5 iterations each of three different models in the Nashorn engine.  
  * `./sbt netLogoWeb/benchmark --count 9001 --engine oracle mozilla`
    * Run the benchmarker **9001** times in both Nashorn and SpiderMonkey. (P.S. This will take **forever**.)