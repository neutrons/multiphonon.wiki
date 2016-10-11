This page explains how to set up your jupyter notebook environment at SNS. This only has to be done for once.

## Connect to SNS analysis cluster using thinlinc

SNS jupyter service is now only available from inside the SNS analysis cluseter. So the first step is
to connect to SNS analysis cluster using thinlinc.

1. Open http://analysis.sns.gov in a browser and log in
  ![analysis-login](https://cloud.githubusercontent.com/assets/1796155/19162491/1a31b038-8bc6-11e6-997f-d533c87ed79f.png)
2. Log in again if the screen saver was on 
  ![analysis-screensaver-login](https://cloud.githubusercontent.com/assets/1796155/19162488/1a2d68e8-8bc6-11e6-9019-cbc47d47ba85.png)

## Set up jupyter notebook environment
All the following steps happen inside the thinlinc window of the SNS analysis cluster.

1. Open a browser
  ![open-browser](https://cloud.githubusercontent.com/assets/1796155/19162492/1a33ae56-8bc6-11e6-932b-2be341adc597.png)
2. Browse to https://jupyter.sns.gov and log in
  ![jupyter-login](https://cloud.githubusercontent.com/assets/1796155/19162487/1a2d20d6-8bc6-11e6-8b40-097893dc69cd.png)
3. You are now presented the jupyter view of your home directory at analysis cluster as shown below. Click "New" and then select the "SNS jupyter environment" kernel to create a new notebook. 
  ![new-sje-nb-for-setup](https://cloud.githubusercontent.com/assets/1796155/19162490/1a310016-8bc6-11e6-8007-ddd8350a4a45.png)
4. You are now presented with a new, empty notebook
  ![sje-setup-empty-nb](https://cloud.githubusercontent.com/assets/1796155/19162494/1a35bd54-8bc6-11e6-8301-b84de39fdaa8.png)
5. Type in the code
  ```
  import sje;
  sje.setup()
  ```
  to setup your jupyter notebook environment.
  ![sje-setup-run](https://cloud.githubusercontent.com/assets/1796155/19162495/1a3958ce-8bc6-11e6-81da-445da1da3c8f.png)
6. Close this notebook
  ![close-nb-for-sje-setup](https://cloud.githubusercontent.com/assets/1796155/19162489/1a2dda94-8bc6-11e6-85cc-f6d8ade78925.png)
7. It is done! Your SNS jupyter environment was set up. You are ready to move on to the next step. Use the jupyter notebooks for your data analysis.