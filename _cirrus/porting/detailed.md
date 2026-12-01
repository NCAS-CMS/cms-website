---
layout: page-fullwidth
title: Detailed Information
subheadline: Porting a UM suite to Cirrus
permalink: '/cirrus/porting/detailed/'
breadcrumb: true
---
This guide provides details of the changes required to port a suite from Archer2 to Cirrus. 
Due to the diversity of UM suites, there is no definitive set of instructions and this guidance comes from our experience of porting so far. 

### Slurm directives 

Changes made in the site file. 

Your suite will either have a `site/archer2.rc` or `site/archer2.cylc` file.
Copy this to either `site/cirrus.rc` or `site/cirrus.cylc` and edit as follows:

* Change the line `{% set PPN = 128 %}` to `{% set PPN = 288 %}`
* Change all occurrences of `/work/y07/` to `/epccfs/y07/` and `/work/n02` to `/epccfs/n02`
* If present change `module load cce/15.0.0` to `module load um`
* Replace all occurrences of `archer2` with `cirrus` \\
  For example change: \\
  `platform = archer2` to `platform = cirrus` and `platform = archer2-bg` to `platform = cirrus-bg`
* Replace all occurrences of `ARCHER2` with `CIRRUS`
  For example change: \\
  `--qos={{ARCHER2_QUEUE}}` to `--qos={{CIRRUS_QUEUE}}`
* Change `ncas-ex-cce` to `ncas-cirrus-cce`
* In section `[[HPC_SERIAL]] ` remove the lines containing `--partition=serial` and `--qos=serial`
* In section `[[RCF_RESOURCE]]` remove the lines `--tasks-per-node={{APPN}}` and `--cpus-per-task=1`
* Remove any occurrence of `--mem =`  For example in the section `[[UMBUILD_RESOURCE]]`

**Atmosphere only suites**

* In section `[[ATMOS_RESOURCE]][directives]` add the line `--exclusive=""`

**Coupled suites**

* In section `[[COUPLED_RESOURCE]][directives]` add the line `--exclusive=""`


### Postproc 

Needed for pptransfer: 
* Use head of branch 
* For pp2.5 need to add in a branch 

UKESM nemo_tools branch 

### Issue with NEMO3.6 ocean 

Suites using NEMO vn3.6 ocean require this update to the compiler flags: 

In `app/fcm_make_ocean/file/fcm-make.cfg` add: 
```
build-ocean.prop{fc.flags}[nemo/NEMOGCM/NEMO/OPA_SRC/IOM/iom_nf90.F90] = $fcflags_nemo_common -O0 -Ovector1 -hfp0 -hflex_mp=strict -hipa0 -G1 $fcflags_omp $fcflags_coupling
```

If not included the suite will crash in the first timestep with an error in the ocean. 

