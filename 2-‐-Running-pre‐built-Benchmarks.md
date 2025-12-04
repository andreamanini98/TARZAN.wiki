## Building TARZAN

To run pre-built benchmarks comparing the performance of TARZAN against Uppaal and TChecker, you must first build (not install) TARZAN.
To do this, simply clone the repository and execute the following commands:
```bash
mkdir build
cd build
cmake ..
make
```
Since several executables need to be created, building TARZAN may require some seconds.

Once the build has completed, you can find the executables under the `executables` directory.
The executables `backwardReachabilityTester` and `executableFile` were used for debugging and testing purposes.
They are left here for completeness, but their functioning depends on the `backwardReachabilityTester.cpp` and `executableFile.cpp` files, respectively.
For `backwardReachabilityTester.cpp`, you can manually declare the tests to be generated (before building TARZAN) by calling the functions included in the headers contained in the `testing/backwardReachability` directory, while for `executableFile.cpp` by calling the functions included in the `successorsAndPredecessorsTesting.h` header.

The executables contained in the `benchmarkExecutables` directory need specific parameters in order to correctly run.
It is therefore suggested to use the scripts available in the `TARZAN/benchmark_scripts` directory.


## Running Benchmarks

To run the benchmarks, you can use the scripts contained in the `TARZAN/benchmark_scripts` directory, whose tree structure is represented as follows:
```bash
.
├── benchmark_tarzan.sh
├── benchmark_tchecker.sh
├── benchmark_uppaal.sh
├── compact_tables.py
├── generate_benchmark_summary.sh
├── generate_latex_tables.py
├── helpers
│   ├── sh_network_ta.sh
│   └── sh_single_ta.sh
└── run_all.sh
```
To perform all benchmarks, you can simply execute the `run_all.sh` script, which will run benchmarks for TARZAN, Uppaal, and TChecker.
You can call it as follows:
```bash
./run_all.sh NUM_RUNS TIMEOUT PATH_TO_VERIFYTA PATH_TO_TCK-REACH
```
where:
- `NUM_RUNS` is the total number of runs over which the results will be averaged.
- `TIMEOUT` is the timeout in seconds set on the overall execution time.
- `PATH_TO_VERIFYTA` is the path in which the `verifyta` tool from Uppaal is installed on your local machine.
- `PATH_TO_TCK-REACH` is the path in which the `tck-reach` tool from TChecker is installed on your local machine.

As an example, during our experiments this script was called as:
```bash
./run_all.sh 5 600 /Users/echo/Desktop/PoliPrograms/UPPAAL-5.0.0.app/Contents/Resources/uppaal/bin/verifyta /Users/echo/Desktop/PoliPrograms/tchecker-0.8/bin/tck-reach
```
Notice that setting 5 runs over a timeout of 600 seconds required more than 12 hours to complete on a MacBook Pro with an M3 chip; it is therefore suggested to keep those values low for testing purposes.

Since `run_all.sh` simply orchestrate the execution of the scripts contained in the `TARZAN/benchmark_scripts` directory, it is easy to infer how to manually execute them.


## Checking the Results

Assuming benchmarks were run using the `run_all.sh` script, the results can be retrieved from the `output` directory, whose tree structure is represented as follows:
```bash
.
├── benchmark_summary.txt
├── benchmark_tarzan_results
│   ├── and_or_original
│   ...
│   └── vikings
├── benchmark_tchecker_results
│   ├── and_or_original
│   ...
│   └── vikings
├── benchmark_uppaal_results
│   ├── and_or_original
│   ...
│   └── vikings
├── latex_results
│   ├── benchmark_results.pdf
│   ├── benchmark_results.tex
│   └── benchmark_tables.tex
└── TARZAN
    ├── include
    └── lib
```
Note that when running benchmarks with short timeouts (e.g., 1 second), results derived from small instances (e.g., which would typically require less than 0.001 seconds) may occasionally appear as KO or OOM due to a cold start, which can make the benchmarks run slightly longer than usual.

Results can then be conveniently visualized by opening the `benchmark_results.pdf` file.
Other .txt files contain more detailed results as originally returned by the tools.

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/1-%E2%80%90-Installation">
⬅ <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/3-%E2%80%90-Performing-Reachability-Analysis-with-TARZAN">
<strong>Next</strong> ⮕
</a>