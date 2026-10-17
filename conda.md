
https://conda-forge.org/docs/user/introduction/
https://conda-forge.org/download/
https://www.anaconda.com/docs/data-science/latest/main
https://docs.jupyter.org/en/latest/


```bash
conda create -n $name python=3.10 -c conda-forge --override-channels -y
conda activate $name
conda config --env --remove channels defaults

conda config --env --add channels conda-forge
conda config --env --set channel_priority strict

conda install pandas matplotlib seaborn scikit-learn numpy jupyter --override-channels -c conda-forge -y
```

## Selecting Your Conda Kernel
**In VSCode:** Open .ipynb file. Look at the top-right corner of the editor. Click on `Select Kernel -> Python Environments`, and choose `$name` Conda environment.

```bash
cd $project
jupyter notebook
```

• Don't leave notebooks running forever: Local notebooks consume your computer's RAM. When you are done, make sure to close the terminal window running the Jupyter server, or hit Ctrl+C in that terminal to shut it down.

• Restart and Run All: Before submitting, always click `Restart Kernel & Run All Cells`. Cloud environments can hide "out-of-order" execution bugs.


**404 Kernel does not exist** - Notebook is looking for a dead cloud session ID. Click the Kernel menu in the top-right corner and re-select your active Conda environment.

```bash
conda env list
```