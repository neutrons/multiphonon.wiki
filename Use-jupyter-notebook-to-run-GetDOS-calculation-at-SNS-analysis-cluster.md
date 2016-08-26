# Use jupyter notebook to run GetDOS calculation at SNS analysis cluster

Connect to SNS analysis cluster using thinlinc client or browser. All the following actions happen inside the SNS analysis cluster window.

* First open a browser window:
![empty-browser](https://cloud.githubusercontent.com/assets/1796155/18019650/14c88904-6bab-11e6-82ca-8caad217a6b0.png)
* Then start a terminal and type in the following commands to start the jupyter server:
```
    create a directory to save notebooks
    $ mkdir -p notebooks
    change to the directory
    $ cd notebooks
    setup the path to the jupyter command
    $ export PATH=~lj7/software/miniconda2/envs/jupyter/bin:$PATH
    start jupyter notebook
    $ jupyter notebook
```
![start-server](https://cloud.githubusercontent.com/assets/1796155/18019700/4184dd26-6bab-11e6-9404-9e732c1d7cab.png)
* Now a new browser tab will show up showing the contents of the ~/notebooks directory
![browser-root](https://cloud.githubusercontent.com/assets/1796155/18019648/14c0ae46-6bab-11e6-8b66-752bbc5ac3cd.png)
* Make a copy of the notebook template

![cpgetdosnb](https://cloud.githubusercontent.com/assets/1796155/18019647/14becfc2-6bab-11e6-8053-eb728073a224.png)
* Refresh the browser window to see the new notebook
![browserroot-showgetdosgui](https://cloud.githubusercontent.com/assets/1796155/18019649/14c13e10-6bab-11e6-88ab-0bd37d3396c8.png)
* Click the new notebook to open it

