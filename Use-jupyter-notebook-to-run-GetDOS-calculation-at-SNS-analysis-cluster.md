Connect to SNS analysis cluster using thinlinc client or browser. All the following actions happen inside the SNS analysis cluster window.

* First [start the jupyter notebook](./Tutorial:-Start-jupyter-notebook-server-at-SNS-analysis-cluster) if you have not done so
* Make a copy of the notebook template in the terminal:

```
$ cp /SNS/ARCS/shared/sns-chops/multiphonon/examples/GetDOS_GUI.ipynb ~/notebooks/MySample.ipynb
```

* Open the new notebook by
```
$ nbopen ~/notebooks/MySample.ipynb
```
  A new browser window should show up.
* In the browser window for your new notebook, click menu "Kernel" -> "Change kernel" -> "spida"
* Follow the instructions in the notebook.