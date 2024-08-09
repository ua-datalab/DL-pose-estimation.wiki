
<img src="https://images.unsplash.com/photo-1501504905252-473c47e087f8?q=80&w=1674&auto=format&fit=crop&ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D" width=640>

(Credit: [Nick Morrison](https://unsplash.com/@nickmorrison), Unsplash.com)

***
We are going to follow the installation instructions that are given on the [installation documentation page](https://deeplabcut.github.io/DeepLabCut/docs/installation.html).

## Installation on a MacBook (M1 chip)

**Download the miniconda suite**

We use the recommended [miniconda installation](https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html). You can download the appropriate [miniconda installer](https://docs.anaconda.com/miniconda/) from the Anaconda site. Select the platform: Intel or Apple M1. You can do a graphical installation (`pkg`) or via terminal (`bash`).

**Download the `YAML` file** 

Go directly to the DeepLabCut repository and download the raw [DEEPLABCUT.yaml](https://github.com/DeepLabCut/DeepLabCut/blob/main/conda-environments/DEEPLABCUT.yaml) file. 

You can create a `DeepLabCut` working directory and move the `yaml` file there.

```
mkdir DeepLabCut
cd DeepLabCut
```
After moving the `yaml` file there, then from this directory, run the following command

```
conda env create -f DEEPLABCUT.yaml
```

then a series of lines will show the process output, while the script is installing the required software packages. Wait until the process finishes successfully.

After completion, then you can activate the new environment
```
conda activate DEEPLABCUT
```

You are now ready to run DeepLabCut

```
python -m deeplabcut
```


