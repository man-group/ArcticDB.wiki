The ArcticDB feedstock is [here](https://github.com/conda-forge/arcticdb-feedstock).

To test building from it:

- Install Mambaforge

```
wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh
bash ./Mambaforge-Linux-x86_64.sh
```

- Create env:

```
mamba create -n arcticdb
mamba activate arcticdb
```

- Install build tools:

```
mamba install conda-build git
```

- From the feedstock `recipe/` directory, run:

```
conda-build -c conda-forge .
```

(I had to comment out the patches section in `meta.yaml` to get this to work)

- This takes a long time. When it's done, run the below to install it. You can then test it.

```
mamba install -c local arcticdb
```

Installing (even force reinstalling) did not work for me when ArcticDB was already installed. You might
need to run `mamba remove arcticdb` before the step above if it is already installed.
