You may have additional packages or an updated version of a package that you want to install alongside desc-python.

* If this is a package of general interest, request the package be added to desc-python by opening an issue in desc-help.

## If you would rather install the package(s) in your own area, there are some options:

* Create a full clone of the `desc` environment in your own area
    * ```
       source <pathto-desc-python-install>/etc/profile.d/conda.sh
       conda activate desc
       conda create --clone desc -p <PathToYourDir>/mydesc
      ```
    * Activate your new environment and add your desired packages
      ```
         conda activate <PathToYourDir>/mydesc
         conda install <Your Package> OR pip install <Your Package> 
      ```
**OR**

* Install your own local copy of a package against the desc-python conda environment:
    * ```
       source <pathto-desc-python-install>/etc/profile.d/conda.sh
       conda activate desc
       pip install --prefix <yourdirectory> <package>
       export PYTHONPATH=<pathToYourDirectory>/<packageName>:$PYTHONPATH
       
       ```

## Docker Coming Soon...