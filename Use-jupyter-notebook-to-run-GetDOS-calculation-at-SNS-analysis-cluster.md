# Use jupyter notebook to run GetDOS calculation at SNS analysis cluster

Connect to SNS analysis cluster using thinlinc client or browser. All the following actions happen inside the SNS analysis cluster window.

* First open a browser window:

![empty-browser2](https://cloud.githubusercontent.com/assets/1796155/18020160/085530de-6bae-11e6-906b-82ff6d0aeb2e.png)
* Then start a terminal and type in the following commands to start the jupyter server:
```
    create a directory to save notebooks
    $ mkdir -p notebooks
    change to the directory
    $ cd notebooks
    setup the path to the jupyter command
    $ export PATH=~lj7/software/miniconda2/envs/jupyter/bin:$PATH
    start jupyter notebook in the background
    $ jupyter notebook &
```

![start-server](https://cloud.githubusercontent.com/assets/1796155/18019700/4184dd26-6bab-11e6-9404-9e732c1d7cab.png)
* Now a new browser tab will show up with the contents of the ~/notebooks directory

![browser-root2](https://cloud.githubusercontent.com/assets/1796155/18020167/1146b302-6bae-11e6-93cf-9fb90629aa4a.png)
* Make a copy of the notebook template in the terminal:

 `$ cp /SNS/ARCS/shared/sns-chops/multiphonon/examples/GetDOS_GUI.ipynb .`

* Refresh the browser window to see the new notebook

![browserroot-showgetdosgui](https://cloud.githubusercontent.com/assets/1796155/18019649/14c13e10-6bab-11e6-88ab-0bd37d3396c8.png)
* Click the new notebook to open it

