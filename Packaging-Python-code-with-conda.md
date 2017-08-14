Most of the custom conda packages required for MicroDrop are hosted on the [wheeler-mirofluidics](https://anaconda.org/wheeler-microfluidics/repo?type=conda) and [sci-bots](https://anaconda.org/sci-bots/repo) channels. Starting with [MicroDrop 2.8](https://github.com/wheeler-microfluidics/microdrop/releases/tag/v2.8), plugins are also conda packages and they are hosted on their own [microdrop-plugins channel](https://anaconda.org/microdrop-plugins/repo?type=conda).

Below are a few common commands that are useful for developing/building conda packages for MicroDrop.

## Add channels

```
conda config --add channels conda-forge
conda config --add channels wheeler-microfluidics
```

## Show channels 

```
conda config --show-sources
```

## Install a local package in development mode

```
conda develop PATH_TO_PACKAGE
```

This works by creating a conda.pth file in site-packages.