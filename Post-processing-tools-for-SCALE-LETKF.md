### Convert the SCALE-LETKF outputs to GrADS files

* **Set up the Python environment to the location of the Python script library**

 The below example assumes the use of our team servers.
 ```ShellSession
$ . /data/opt/Env/Env_intel
$ export PYTHONPATH=/data/gylien/scripts/python3
 ```

 See the [explanation in our team wiki](http://bowmore.aics27.riken.jp/hiki/?Python) (internal website).

* **Create a driver script from the script examples**

 ```ShellSession
$ cd <your work directory>
$ cp /data/gylien/scripts/python3/example/convert_letkfout.py .
$ cp /data/gylien/scripts/python3/example/convert_letkfout_fcst.py .
 ```

 Edit necessary settings:

 * `vcoor`:  Can be `'o'`, `'z'`, or `'p'`, for original terrain-following coordinate, height coordinate, or pressure coordinate, respectively. In the case of `'z'`, the output is in constant height levels but the levels are fixed to same model levels on the sea surface, so data at regions with zero terrain height should be unchanged.
 * `hcoor`:  Can be `'o'` or `'l'`, for original Lambert Conformal projection grid (information passed to GrADS by the CTL files for automatic interpolation in GrADS) or lat-lon grid, respectively.
 * `plevels`:  output pressure level for `vcoor = 'p'`
 * `varout_3d`:  List of output 3D variables
 * `varout_2d`:  List of output 2D variables
 * `proj`:  Map projection information, same as those in the SCALE namelists
 * `extrap`:  True for enabling below-ground extrapolation, False for no below-ground extrapolation
 * `dlon`, `dlat`:  grid size for lat/lon grid output (valid when `hcoor = 'l'`)
 * `letkfoutdir`:  Location of the SCALE-LETKF output directory
 * `topofile`:  Path and basename (file name before `.pe??????.nc`) of the topography files
 * `stime`:  DA cycle start time
 * `etime`:  DA cycle end time
 * `tint`:  DA cycle length
 * `outtype`:  List of output types, which can be `'gues'` and/or `'anal'` or a list of them (`['anal', 'gues']`)
 * `member`:  Number of ensemble members that will be processed. Note that the ensemble mean and spread will be always processed regardless of this setting.
 * `sim_read`:  Maximum number of MPI processes allowed for simultaneous I/O

* **Run the script using MPI**
 ```ShellSession
$ mpirun 4 python3 convert_letkfout.py        # Run using 4 MPI processes
$ mpirun 4 python3 convert_letkfout_fcst.py   #
 ```
 Please be careful about the disk I/O load and memory usage.
