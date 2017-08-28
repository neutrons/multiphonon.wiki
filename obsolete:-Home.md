contents here were copied to README.md of the package.

# GetDOS at SNS analysis cluster using jupyter 
GetDOS can be performed at SNS analysis cluster through the jupyter.sns.gov website.
* First log into SNS analysis cluster using thinlinc. The instructions for that can be found at https://analysis.sns.gov/
* Inside the thinlinc session of analysis.sns.gov, open a browser window and connect to https://jupyter.sns.gov, and login with your XCAMS/UCAMS account credentials
* Follow the tutorial videos below:
  - [For the first time users, a setup is necessary](https://www.youtube.com/embed/5XOX8RdHBnQ?start=0&end=36&version=3)
  - [Run GetDOS2](https://www.youtube.com/embed/uTEEyifpG-k) (this works for SNS data only)

# GetDOS using local installation
Examples can be found [here](../blob/master/examples)

# Python scripting
This works as long as the measured SQE data can be provided as histograms.

      import histogram.hdf as hh, os, pylab
      # load data
      iqehist = hh.load("Al-iqe.h5") 
      # interpolate data
      from multiphonon.sqe import interp
      newiqe = interp(iqehist, newE = np.arange(-40, 70, 1.))
      # save interpolated data
      hh.dump(newiqe, 'Al-iqe-interped.h5')
      # create processing engine
      from multiphonon.backward import sqe2dos
      iterdos = sqe2dos.sqe2dos(
        newiqe, T=300, Ecutoff=50., 
        elastic_E_cutoff=(-10., 7), M=26.98,
        C_ms=0.2, Ei=80., workdir='work-Al')
      # process and plot
      for i, dos in enumerate(iterdos):
        pylab.plot(dos.E, dos.I, label='%d' % i)
      pylab.show()