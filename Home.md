# Write-up on current implementation and existing issues

https://www.overleaf.com/project/5f514f9b8a52490001e012b1

Or on GitHub: https://github.com/arapat/sparrow-writeup

# Repositories

We use 3 repositories for running experiments on Sparrow.

1. Sparrow source code: [this repository](https://github.com/arapat/sparrow)
2. Scripts for setting up a cluster for running sparrow, including installing and compiling packages, downloading data: [sparrow-scripts](https://github.com/arapat/sparrow-scripts)
3. Experiment configurations and analysis: [sparrow-experiments](https://github.com/arapat/sparrow-experiments).

# Development and Experiments

1. Lauch a cluster

The experiments with Sparrow are conducted on AWS.

* Head node: `r3.2xlarge`
* Scanner nodes: `m6gd.large`

The instances could be launched manually, or using [aws-jupyter](https://github.com/arapat/aws-jupyter/).

2. Initial the setup

Using the scripts in [sparrow-scripts](https://github.com/arapat/sparrow-scripts).

3. Select which experiment to run

Choose or setup experiment configurations under the `configs/` folder in [sparrow-experiments](https://github.com/arapat/sparrow-experiments).


# Appendix

Set up environment variables for debugging

```bash
export RUST_BACKTRACE=1
export RUST_LOG="sparrow=debug,tmsn=debug"
```

With these variable sets, Sparrow prints logs to stderr.