## Building TARZAN

To run pre-built benchmarks comparing the performance of TARZAN against Uppaal and TChecker, performing backward reachability, and solve or synthesize winning controller strategies for pre-built TCGs, you must first build (thus, not install) TARZAN.
To do this, simply clone the repository and execute the following commands:
```bash
mkdir build
cd build
cmake ..
make
```
Since several executables need to be created, building TARZAN may require some seconds (or even minutes).

Once the build has completed, you can find the executables under the `executables` directory, whose tree structure is represented as follows:
```bash
.
└── executables
    ├── backwards_executables
    ├── benchmark_executables
    ├── executableFile
    └── games_executables
```

The executables `backwardReachabilityTester` and `executableFile` (if still present) were used for debugging and testing purposes.
They may still be left here for completeness, but their functioning depends on the `backwardReachabilityTester.cpp` and `executableFile.cpp` files, respectively.
For `backwardReachabilityTester.cpp`, you can manually declare the tests to be generated (before building TARZAN) by calling the functions included in the headers in the `testing/backwardReachability` directory, while for `executableFile.cpp` by calling the functions included in the `successorsAndPredecessorsTesting.h` header.

The executables contained in the `benchmarkExecutables` directory need specific parameters in order to correctly run.
It is therefore suggested to use the scripts available in the `TARZAN/benchmark_scripts` directory.


## Running Benchmarks

To run the benchmarks, you can use the scripts contained in the following directories:
```bash
.
├── benchmarks
│   ├── benchmark_executables
│   │   ├── andOrOriginal.cpp
│   │   ├── bando.cpp
│   │   ├── boolean.cpp
│   │   ├── booleanBroadcast.cpp
│   │   ├── booleanCommitted.cpp
│   │   ├── bridge.cpp
│   │   ├── clockbankBroadcast.cpp
│   │   ├── clockbankCommitted.cpp
│   │   ├── csma.cpp
│   │   ├── exSITH.cpp
│   │   ├── fas.cpp
│   │   ├── fischer.cpp
│   │   ├── flipflop.cpp
│   │   ├── flipflopPunctual.cpp
│   │   ├── flower.cpp
│   │   ├── gates.cpp
│   │   ├── gatesCommitted.cpp
│   │   ├── latch.cpp
│   │   ├── lynch.cpp
│   │   ├── maler.cpp
│   │   ├── medicalWorkflow.cpp
│   │   ├── medicalWorkflowBroadcast.cpp
│   │   ├── mpeg2.cpp
│   │   ├── mpeg2Broadcast.cpp
│   │   ├── pagerank.cpp
│   │   ├── rcp.cpp
│   │   ├── ring.cpp
│   │   ├── simple.cpp
│   │   ├── soldiers.cpp
│   │   ├── srLatch.cpp
│   │   └── trainAHV93.cpp
│   ├── benchmark_scripts
│   │   ├── benchmark_tarzan.sh                # forward reachability, TARZAN only
│   │   ├── benchmark_tchecker.sh              # forward reachability, TChecker only
│   │   ├── benchmark_uppaal.sh                # forward reachability, Uppaal only
│   │   ├── compact_tables.py
│   │   ├── generate_benchmark_summary.sh
│   │   ├── generate_latex_tables.py
│   │   ├── generate_latex_tables_2tools.py
│   │   ├── helpers
│   │   └── run_all.sh                         # forward reachability, all tools
│   ├── benchmarksFlat
│   │   ├── fischerFlat
│   │   ├── trainAHV93Flat
│   │   └── vikingsFlat
│   ├── converters
│   │   ├── convert_xta_to_liana.py
│   │   └── convert_xta_to_tck.py
│   └── models
│       ├── andOrOriginal
│       ├── bando
│       ├── boolean
│       ├── booleanBroadcast
│       ├── booleanCommitted
│       ├── bridge
│       ├── clockbankBroadcast
│       ├── clockbankCommitted
│       ├── csma
│       ├── exSITH
│       ├── fas
│       ├── fischer
│       ├── flipflop
│       ├── flipflopPunctual
│       ├── flower
│       ├── gates
│       ├── gatesCommitted
│       ├── latch
│       ├── lynch
│       ├── maler
│       ├── medicalWorkflow
│       ├── medicalWorkflowBroadcast
│       ├── mpeg2
│       ├── mpeg2Broadcast
│       ├── pagerank
│       ├── rcp
│       ├── ring
│       ├── simple
│       ├── soldiers
│       ├── srLatch
│       └── trainAHV93
├── benchmarks_backwards
│   ├── backwards_executables
│   │   ├── fischer_backward.cpp
│   │   ├── flower_backward.cpp
│   │   ├── generic_backward_tests.cpp
│   │   └── trainAHV93_backward.cpp
│   └── backwards_scripts
│       └── run_backwards_tests.sh             # backward reachability
└─── benchmarks_games
    ├── games_executables
    │   ├── med_app
    │   └── production_cell
    ├── games_scripts
    │   └── run_games_tests.sh                 # benchmarks for TCGs
    └── models
        ├── med_app
        └── production_cell
```
To perform all forward reachability benchmarks, you can simply execute the `run_all.sh` script, which will run benchmarks for TARZAN, Uppaal, and TChecker.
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

To correctly execute the scripts for backward reachability or for TCGs please refer to the comments in the scripts themselves.


## Checking the Results

Assuming forward reachability benchmarks were run using the `run_all.sh` script, the results can be retrieved from the `output` directory, whose tree structure is represented as follows:
```bash
.
├── benchmark_summary.txt
├── backwards_tarzan_results
├── benchmark_tarzan_results
│   ├── and_or_original
│   ...
│   └── trainAHV93
├── benchmark_tchecker_results
│   ├── and_or_original
│   ...
│   └── trainAHV93
├── benchmark_uppaal_results
│   ├── and_or_original
│   ...
│   └── trainAHV93
├── games_tarzan_results
├── latex_results
│   ├── benchmark_results.pdf
│   ├── benchmark_results.tex
│   └── benchmark_tables.tex
├── strategy_graphs
└── TARZAN
    ├── include
    └── lib
```
Note that when running benchmarks with short timeouts (e.g., 1 second), results derived from small instances (e.g., which would typically require less than 0.001 seconds) may occasionally appear as KO or OOM due to a cold start, which can make the benchmarks run slightly longer than usual.

Results can then be conveniently visualized by opening the `benchmark_results.pdf` file.
Other .txt files contain more detailed results as originally returned by the tools.

The same applies when running backwards benchmarks or benchmarks for solving and synthesizing winning controller strategies for TCGs (though in this case results will not be displayed in `benchmark_results.pdf` but require manual inspection).

---

<a href="https://github.com/andreamanini98/TARZAN/wiki/1-%E2%80%90-Installation">
← <strong>Prev</strong>
</a>
&nbsp;
&nbsp;
<a href="https://github.com/andreamanini98/TARZAN/wiki/3-%E2%80%90-Performing-Reachability-Analysis-with-TARZAN">
<strong>Next</strong> →
</a>