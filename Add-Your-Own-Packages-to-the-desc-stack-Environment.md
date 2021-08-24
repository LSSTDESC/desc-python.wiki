If you are new to DESC and DESC python environments, please consult our related documentation for [NERSC](https://confluence.slac.stanford.edu/display/LSSTDESC/Getting+Started+at+NERSC) or [IN2P3](https://doc.lsst.eu/).

You may have additional packages or an updated version of a package that you want to install alongside desc-stack (or desc-stack-weekly or desc-stack-weekly-latest).

* If this is a package of general interest, please consult within your Working Groups and then request the package be added to desc-python by [opening an issue in desc-help](https://github.com/LSSTDESC/desc-help/issues).

## To install the package(s) in your own conda environment:

* Create a full clone of the `lsst-scipipe` environment in your own area (this will take a few minutes).  You will want to note the environment name after running `start-kernel-cli.py` and use it when running `conda create --clone`
    * ```
       python /global/common/software/lsst/common/miniconda/start-kernel-cli.py desc-stack-weekly
       conda create --clone lsst-scipipe-0.6.0 -p <PathToYourDir>/mydescstack
      ```
    * Activate your new environment and add your desired packages
      ```
         conda activate <PathToYourDir>/mydescstack
         conda install <Your Package> OR pip install <Your Package> OR mamba install <Your Package>
      ```

* To enable your cloned environment automatically when using the desc-stack env, including when using Jupyter at NERSC, you need to set up an environment variable in your NERSC `$HOME/.bashrc` or `$HOME/.cshrc`.  
If using bash, you would add this to your $HOME/.bashrc (create this file if it does not already exist):

`export DESCSTACKUSERENV=<FullPathToYourCondaEnv>`

Example:

`export DESCSTACKUSERENV=/global/common/software/lsst/users/heatherk/mydescstack`

With the `DESCSTACKUSERENV` environment variable set, the next time you start the `desc-stack-weekly` jupyter kernel, you will be using your own environment, rather than the official `desc-stack-weekly`.
 

Here is a full concrete example at NERSC

```
python /global/common/software/lsst/common/miniconda/start-kernel-cli.py desc-stack-weekly
conda create --clone desc -p /global/common/software/lsst/users/heatherk/mydescstack
conda activate /global/common/software/lsst/users/heatherk/mydescstack
conda install -c conda-forge astrocats
```
Now your package(s) are installed in your personal desc-stack conda environment:
* Set up the `DESCSTACKUSERENV` environment variable, then you can enable your desc-stack conda env by doing:
```
python /global/common/software/lsst/common/miniconda/start-kernel-cli.py desc-stack-weekly
```
* If you later decide to ignore or discard your desc conda environment, just unset `DESCSTACKUSERENV` and the next time you enable `desc-stack-weekly` you will be using the default desc conda environment.
