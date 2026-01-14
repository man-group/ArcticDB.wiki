# What are ASV Benchmarks and how do they work?

[ASV](https://asv.readthedocs.io/en/stable/index.html) is a benchmarking tool that is used to benchmark and compare the performance of the library over time.

Example users are [Numpy](https://pv.github.io/numpy-bench), [Arrow](https://arrow.apache.org/docs/python/benchmarks.html), [SciPy](https://pv.github.io/scipy-bench).

The benchmarks get run automatically in the following cases:
- nightly on the master branch, and on push to master - this updates the [performance graphs](https://man-group.github.io/ArcticDB/)
- on push on any branch with open PR - this benchmarks the branch in PR against the master branch and if there is a regression of more than 15% the benchmarks fail

Normally, ASV keeps track of the results in JSON files, but we are transforming them into data frames and store them in an ArcticDB database.
There is a [special script](https://github.com/man-group/ArcticDB/blob/master/build_tooling/transform_asv_results.py) that helps.

The benchmarking for PRs runs benchmarks using the code in the PR, and looks up baseline measurements from the most recent master commit in our ASV database. The logic for this is in `transform_asv_results.py --mode extract-recent`. If there are no results that are at most two days old, the benchmarking step will fail and we need to trigger a manual benchmarking run of master to populate the results.

# Adding new benchmarks

All of the code is located in the _benchmarks_ folder.

If you have made any changes to the benchmarks, you need to update and push the updated [benchmarks.json](https://github.com/man-group/ArcticDB/blob/master/python/.asv/results/benchmarks.json) file.

To do this, run `python python/utils/asv_checks.py` from the project root directory.

It is best to make benchmark changes in a standalone PR, merge it, and then wait for the database to be populated with master results. Since we look up master results from the database on PR builds, if you change benchmarks in the same change as logic then we will not be able to do a meaningful comparison.

# Running the benchmarks on master

There is a workflow that automatically benchmarks the latest master commit every night and on push to master.
If you need to run it manually, you can issue a manual build from [here](https://github.com/man-group/ArcticDB/actions/workflows/analysis_workflow.yml) and click on the _Run workflow_ menu. 
This will start a build that will benchmark only the latest version.

If you have made changes to the benchmarks, you might need to regenerate all of the benchmarks.
You will need to start a new build manually on master and select the **benchmark_all_tags** option.

# Running the benchmarks on a non-master branch

## Local Run

To run ASV locally, you first need to make sure that you have some prerequisites installed:

- asv
- virtualenv

Some ASV benchmarks use files stored in `git lfs`. In order to be able to run all benchmarks you also need to install git-lfs. Either via `sudo apt-get install git-lfs` or by following the instructions [here](https://docs.github.com/en/repositories/working-with-files/managing-large-files/installing-git-large-file-storage).

After git-lfs is installed you must pull the files stored in lfs.

```bash
cd <arcticdb-root>
git lfs pull
```

You also need to change the `asv.conf.json` file to point to your branch instead on master (e.g. "branches": ["some_branch"], )
If you have introduced any new hard dependencies, you need to add them to the _matrix_ of dependencies that will be installed.

![image](https://github.com/man-group/ArcticDB/assets/32372905/95d5d228-547d-4917-9e3c-c35c7c574f72)

After that you can simply run:

``` bash
python -m asv run -v --show-stderr HEAD^! => if you want to benchmark only the latest commit
```

To run a subset of benchmarks, use `--bench <regex>`.

After running this once, if you are just changing the benchmarks, and not ArcticDB code itself, you can run the updated benchmarks without committing and rebuilding with:

``` bash
python3 -m asv run --python=python/.asv/env/<some hash>/bin/python -v --show-stderr
```
where the path should be obvious from the first ASV run from `HEAD^!`.

## Running specific tests

During development you might want to run only some tests and not always compile from the HEAD of the branch. To do that you can use this line:

``` bash
asv run --python=same -v --show-stderr --bench .*myTest.*
```

This will run the benchmark from the same venv you're running.

## GitHub Actions Run

If you want to benchmark more than one commit (e.g. if you have added new benchmarks), it might be better to run them on a GH Runner instead of locally. 
You will again need to change the _asv.conf.json_ file to point to your branch instead on master (e.g. "branches": ["some_branch"], )
And if you have introduced any new hard dependencies, you need to add them to the _matrix_ of dependencies that will be installed.

![image](https://github.com/man-group/ArcticDB/assets/32372905/95d5d228-547d-4917-9e3c-c35c7c574f72)

Then push your changes and start a manual build from [here](https://github.com/man-group/ArcticDB/actions/workflows/analysis_workflow.yml).
Make sure to select your branch and whether or not you want to run the benchmarks against all commits. Options

* LMDB / REAL / ALL - when LMDB is chosen the primary set of tests will be executed on the test runner machine with LMDB database. REAL will run Amazon S3 and any other tests with shared storage.
* "Specify regular expression for specific tests to be executed" if specified this will override otevious selection and will run only the test(s) that matches the regular expression that is passed there

![image](https://github.com/user-attachments/assets/240ec7a2-8de6-4385-977d-8e59c98d4f0b)

# Flaky or slow ASV benchmarks

It's important that ASV benchmarks are not flaky and not too slow. This section describes how to investigate these problems.

## Flakiness

Want to repeat ASV benchmarks to check they are stable.

- Create an m6i.4xlarge EC2 runner. This is what the CI uses.
- Log in to it.
- Install deps:

```
sudo apt update
sudo apt-get install build-essential gcc-11 cmake gdb
sudo apt-get install zip pkg-config flex bison libkrb5-dev libsasl2-dev libcurl4-openssl-dev
```

- Clone ArcticDB and `git submodule update --init --recursive`
- Install Python and install ASV (docs https://github.com/man-group/ArcticDB/wiki/Dev:-Building#setup-for-linux-build-using-wsl)

- Run some benchmarks:

```
python -m asv run --bench "resample.Resample.time_resample" -v --show-stderr HEAD^!
```

It will log the environment that ASV created, you can use that env in future to skip the build step:

```
python -m asv run --python=/root/ArcticDB/python/.asv/env/28ce2c79fdbca74891d3623705fc0783/bin/python --bench "resample.Resample.time_resample" -v --show-stderr 
```

We need to get ASV to save results to its database or it won't report regressions. We can use

```
--set-commit-hash
```

to do this. These need to be real hashes in the history.

So that leaves us with commands like:

```
python -m asv run --set-commit-hash $(git rev-parse HEAD~42) --python=/root/ArcticDB/python/.asv/env/28ce2c79fdbca74891d3623705fc0783/bin/python --bench "resample.Resample.time_resample" -v --show-stderr 
```

When developing, remember the `-q` option to run benchmarks without repeats.

You can then check the comparison across a few benchmark runs to check for any large differences.

You can then run benchmarks repeatedly:

```
#!/bin/bash

for i in {1..3}; do
  commit=$(git rev-parse HEAD~$i)
  echo "Running benchmark and storing results under $commit"
  /root/miniforge3/bin/python -m asv run --python=/root/ArcticDB/python/.asv/env/28ce2c79fdbca74891d3623705fc0783/bin/python --bench "resample.Resample.time_resample" -v --show-stderr --set-commit-hash $commit
done
```

and then compare them:

```
#!/bin/bash

for i in {2..3}; do
  /root/miniforge3/bin/python -m asv compare -s $(get rev-parse HEAD~1 HEAD~$i) > comparison_$i.txt
done
```

And then look for comparisons with a large ratio between the repeated runs of the same benchmark. For example, this will look for ones with a ratio less than 0.95 or greater than 1.05:

```
awk -F'|' 'gsub(/[[:space:]]/,"",$5) && ($5 < 0.95 || $5 > 1.05) && $5 != "Ratio" && $5 != ""' comparison*.txt | sort -t'|' -k5 -n
```

You can tune any suspicious benchmarks, then repeat this analysis to see whether they appear to be more stable.

## Slowness

`transform_asv_results.py` includes `--mode analyze` to check where time is spent on a saved ASV run. See that file for docs. It also runs at the end of the benchmarking CI step so you can check its printout there.
