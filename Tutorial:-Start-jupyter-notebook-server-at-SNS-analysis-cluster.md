Connect to SNS analysis cluster using thinlinc client or browser. All the following actions happen inside the SNS analysis cluster window.

* First open a browser window:

![empty-browser2](https://cloud.githubusercontent.com/assets/1796155/18020160/085530de-6bae-11e6-906b-82ff6d0aeb2e.png)
* Then start a terminal and type in the following commands to start the jupyter server:
```
    $ mkdir -p notebooks                              # 1. create a directory to save notebooks
    $ cd notebooks                                    # 2. change to the directory
    $ . /SNS/ARCS/shared/sns-chops/setup-jupyter.sh   # 3. setup the path to the jupyter command
    $ jupyter notebook &                              # 4. start jupyter notebook in the background
```

* Now a new browser tab will show up with the contents of the ~/notebooks directory

![browser-root2](https://cloud.githubusercontent.com/assets/1796155/18020167/1146b302-6bae-11e6-93cf-9fb90629aa4a.png)

* Jupyter notebook is now ready to use. You should not need to do this again unless the jupyter notebook server was killed.