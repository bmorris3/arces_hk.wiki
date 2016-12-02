### Working on laptop: 
* [Install astroconda for iraf](http://astroconda.readthedocs.io/en/latest/installation.html#legacy-installation-with-iraf)
* Copy old `login.cl`, old `database/` dir from previous run. The `login.cl` file should include these extra imports: 
```
imred
ccdred
echelle
crutil
astutil
images
imgeom
twodspec
apextract
onedspec
```
* In bash, run `source activate iraf27` to switch to the iraf (python 2.7) profile
* run `cl`, then `cl < ReduceARCES.cl`


### Old UW Astro workstation instructions

After the workstation switch to centos7, these instructions won't work anymore.

* Copy old `login.cl`, old `database/` dir from previous run
* Copy [`ReduceARCES.cl`](https://gist.github.com/bmorris3/eacbc03dd930d803b5516ba87006b8f0)
* run `ur_setup`
* run `mkiraf` and set terminal to `xgterm`
* run `xgterm`, then `bash`
* run `cl`, then `cl < ReduceARCES.cl`
* run `