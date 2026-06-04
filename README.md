The files are poorly commented, however variables are generally named in a reasonable way. There is many duplicates of files, having different parts of the code hard coded for easier replication.
Data download: NorwayMet.ipynb downloads weather forecast from NorwayMET through thredds. Initial preprocessing is also contained. 
Different file formats inclduing zarr and darts.timeseries in pickle format are produced. Data scripts for the NOAA GFS weather forecast was also produced, but no used for the final results load_gfs.ipynb and extract_data_gs.ipynb. 
entsoe.ipynb and entsoe_to_xarray.inpynb downloads generation labels and more from ENTSO-E.
The WindmillPreprocessing*.ipynb files are the main files producing results
windmillEnsemble*.ipynb prodcue ensemble results.
WindmillHyperparameter.ipynb is for the model hyperparameter optimization.
There is some plot files generating different plots.
experiment*ipynb general calls other notebooks with different experiment settings.
Good Luck
