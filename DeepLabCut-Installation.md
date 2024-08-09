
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
Then you will get the active GUI

<img src="https://github.com/ua-datalab/DL-pose-estimation/blob/main/images/DeepLabCutGUI.png" width=640>

You are ready to start with your projects.

Use `command Q` in the MacBook to finish. 

## Installation of DeepLabCut in CyVerse

**Installing in an Ubuntu desktop**

Go to [CyVerse's Discovery Environment](https://de.cyverse.org/) and from the `App menu`, launch a `Ubuntu_Desktop_analysis1` instance.

(If the instance is not completely launching due to resource allocation (gets stuck for example at 60%), then go to the `Analyses menu` and kill the process (red cross button). And try again.)







***

Created: 08/09/2024 (C. Lizárraga)

Updated: 08/10/2024 (C. Lizárraga)

[DataLab](https://www.datascience.arizona.edu/education/uarizona-data-lab), Data Science Institute,
University of Arizona. 


<img src="https://mirrors.creativecommons.org/presskit/buttons/88x31/png/by-nc-sa.png" width="128">  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)

[<img src="https://datascience.arizona.edu/sites/default/files/Data%20Science%20Institute_Webheader%20%281%29.svg" width="256">](https://datascience.arizona.edu)



