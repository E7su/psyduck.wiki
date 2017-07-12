Install Jupyter in Ubuntu 14.04→16.10
```
sudo apt-get update
sudo apt-get -y install python-pip python-dev
sudo -H pip install --upgrade pip
sudo apt-get -y install ipython ipython-notebook
sudo -H pip install jupyter
```
To start Jupyter Notebook, run the following command:
```
jupyter notebook  
```
If you also have python-matplotlib installed, the first line of code to enable plotting in the current Notebook is %matplotlib inline

It is possible to use Python 3 in Jupyter Notebook for Python 2 by adding the kernel for Python 2. If you're running Jupyter on Python 3, you can set up a Python 2 kernel like this:
```
python2 -m pip install ipykernel
python2 -m ipykernel install --user
```