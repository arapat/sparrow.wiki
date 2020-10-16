# Development

1. Lauch a cluster

The experiments with Sparrow are conducted on AWS.

* Head node: `r3.2xlarge`
* Scanner nodes: `m6gd.large`

The instances could be launched manually, or using [aws-jupyter](https://github.com/arapat/aws-jupyter/).

2. Initial the setup

Using the tools at https://github.com/arapat/sparrow-scripts.

3. Select which experiment to run

Choose or setup experiment configurations under the `configs/` folder in [sparrow-experiments](https://github.com/arapat/sparrow-experiments).


# Appendix

Set up environment variables for debugging

```bash
export RUST_BACKTRACE=1
export RUST_LOG="sparrow=debug,tmsn=debug"
```