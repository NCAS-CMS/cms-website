---
layout: page-fullwidth
title: Detailed Information
subheadline: Porting a UM suite to Cirrus
permalink: '/cirrus/porting/detailed/'
breadcrumb: true
---

This page provides additional specific information to supplement the [quick-start] guide.  Due to the many different configurations in use, it cannot cover all eventualities. You may also wish to take a look at the [list of ported suites]({{'/cirrus/porting.md#ported-um-workflows' | relative_url }})) for clues on how to update your suite.  Contact the CMS helpdesk if you require further advice. 

Add table of contents or consider putting slurm directives into it's own page because it is getting long.

## Slurm directives 

Changes made in the site file. 

Your suite will either have a `site/archer2.rc` or `site/archer2.cylc` file.
Start by copying this to either `site/cirrus.rc` or `site/cirrus.cylc`. 

We recommend you use one of the [template files](quick-start.md#cirrus-site-file) as a reference, and it may be useful to compare it to the Archer2 equivalent to illustrate the changes required. 

**Note:** For some model configurations, the archer2 and cirrus template files have changed quite a bit. In particular, the Jinja code at the top of the file that generates slurm directives for parallel jobs has been removed, and Jinja has been added to the resource sections instead. This mirrors the latest Met Office site file and having the resource calculations under the appropriate block makes it clearer to see how the directives are generated. Some of the Slurm directives have also had to be updated for Cirrus. 

### Jinja headers

* Remove the macros at the top of the file to calculate the mumber of nodes and number of tasks per numa region.
  
* Remove variables at the top of the file that work out the number of nodes and tasks per node for parallel jobs, except for the following: 

**Atmosphere only suites**

{% raw %}
~~~
{% set PPN = 288 %}
{% set APPN = MAIN_ATM_PPN if MAIN_ATM_PPN is defined else PPN %}
~~~
{% endraw %}

**Coupled suites**

{% raw %}
~~~
{% set PPN = 288 %}
{% set APPN = ATM_PPN if ATM_PPN is defined else PPN %}
{% set OPPN = OCN_PPN if OCN_PPN is defined else PPN %}
{% if XIOS_NPROC is defined and XIOS_NPROC > 0 %}
  {% set XPPN = XCPU if (XCPU is defined) else ((XIOS_NPROC,PPN)|min) %}
{% endif %}
~~~
{% endraw %}

* **Important:** Leave in any variables setting the start dump path, modules or otherwise not related to the calculation of tasks and nodes. 

### Cirrus configuration 

* Change all occurrences of `/work/y07/` to `/epccfs/y07/` and `/work/n02` to `/epccfs/n02`
  
* If present change `module load cce/15.0.0` to `module load um`
  
* Replace all Archer2 platforms with the Cirrus equivalents, for example: 

| Archer2 | Cirrus | 
| :------ | :----- | 
| `platform = archer2`<br>`platform = archer2-nvme` | `platform = cirrus` | 
| `platform = archer2-bg`<br>`platform = archer2-nvme-bg` | `platform = cirrus-bg` | 

* Replace all occurrences of `ARCHER2` with `CIRRUS`, for example: 

```diff
-  --account={{ARCHER2_GROUP}}
+  --account={{CIRRUS_GROUP}}
```
  
* Change `ncas-ex-cce` to `ncas-cirrus-cce`
  
* In section `[[HPC_SERIAL]] ` remove the lines containing `--partition=serial` and `--qos=serial`
  
* Remove any occurrence of `--mem =`  For example in the section `[[UMBUILD_RESOURCE]]`

### Reconfiguration directives 

* Update the section `[[RCF_RESOURCE]]` to be something like below (see caveats).  
* If your `rose-suite.conf` file does not use `MAIN_RCF_PROCX` and `MAIN_RCF_PROCY`, substitute with the appropriate variables (maybe `RCF_PROCX` and `RCF_PROCY`).
* Keep the `inherit` line as before.
* Keep the execution time limit as before. 

{% raw %}
~~~
    [[RCF_RESOURCE]]
        inherit = UM_PARALLEL
        execution time limit = PT20M
        {% set RCF_TASKS = MAIN_RCF_PROCX * MAIN_RCF_PROCY %}
        {% set RCF_TOTAL_CPUS = (RCF_TASKS * MAIN_OMPTHR_RCF) %}
        {% set RCF_NODES = ((RCF_TOTAL_CPUS / PPN)|round(0,'ceil')|int) %}
        {% set RCF_MPIPROC_PN = ((RCF_TASKS / RCF_NODES)|round(0,"ceil")|int) %}
        [[[directives]]]
            --nodes={{RCF_NODES}}
            --ntasks= {{RCF_TASKS}}
            --tasks-per-node={{RCF_MPIPROC_PN}}
            --cpus-per-task={{MAIN_OMPTHR_RCF}}
            {% if RCF_NODES > 1 %}
            --exclusive=""
            {% endif %}
        [[[environment]]]
            ROSE_LAUNCHER_PREOPTS = --cpus-per-task={{MAIN_OMPTHR_RCF}} --hint=nomultithread --distribution=block:block --export=all,OMP_NUM_THREADS={{MAIN_OMPTHR_RCF}},OMP_PLACES=cores
~~~
{% endraw %} 

### Atmos-only UM directives 

* Update section `[[ATM_RESOURCE]]` to look like the block below.
* Check which variables your `rose-suite.conf` file uses. If these are not `MAIN_ATM_PROCX`, `MAIN_ATM_PROC_Y`, `MAIN_IOS_NPROC` and `MAIN_OMPTHR_ATM`, then substitute with the appropriate variables. 
* Keep the `inherit` line as before.
* Keep the execution time limit as before. 

{% raw %}
~~~
    [[ATMOS_RESOURCE]]
        inherit = UM_HPC
        execution time limit = {{MAIN_CLOCK}}
        {% set TOTAL_MPI_TASKS_UM = (MAIN_ATM_PROCX * MAIN_ATM_PROCY + (MAIN_IOS_NPROC if MAIN_IOS_NPROC is defined else 0)) %}
        {% set TOTAL_CPUS_UM = (TOTAL_MPI_TASKS_UM * MAIN_OMPTHR_ATM) %}
        {% set ATMOS_NODES = ((TOTAL_CPUS_UM / APPN)|round(0,"ceil")|int) %}
        {% set ATMOS_MPIPROC_PN = ((TOTAL_MPI_TASKS_UM / ATMOS_NODES)|round(0,"ceil")|int) %}
        {% set ATMOS_CPUS_PPROC = (((PPN / APPN) * MAIN_OMPTHR_ATM)|round(0,"floor")|int) %}
        [[[directives]]]
            --nodes={{ATMOS_NODES}}
            --ntasks= {{TOTAL_MPI_TASKS_UM}}
            --tasks-per-node={{ATMOS_MPIPROC_PN}}
            --exclusive=""
        [[[environment]]]
            ROSE_LAUNCHER_PREOPTS = --cpus-per-task={{ATMOS_CPUS_PPROC}} --hint=nomultithread --distribution=block:block --export=all,OMP_NUM_THREADS={{MAIN_OMPTHR_ATM}},OMP_PLACES=cores
~~~
{% endraw %}

### Coupled model directives 

### Postproc directives 

## Further information on Slurm directives

### Task placement

### Serial jobs 

## Suite changes 

### Postproc 

Needed for pptransfer: 
* Use head of branch 
* For pp2.5 need to add in a branch

globus setup - point to docs 

UKESM nemo_tools branch

### NEMO3.6 ocean 

Suites using NEMO vn3.6 ocean require this update to the compiler flags: 

In `app/fcm_make_ocean/file/fcm-make.cfg` add: 
```
build-ocean.prop{fc.flags}[nemo/NEMOGCM/NEMO/OPA_SRC/IOM/iom_nf90.F90] = $fcflags_nemo_common -O0 -Ovector1 -hfp0 -hflex_mp=strict -hipa0 -G1 $fcflags_omp $fcflags_coupling
```

If not included the suite will crash in the first timestep with an error in the ocean. 

### Ozone redistribution 

### Load-balancing 

Driver branches 
Suite changes 

## Troubleshooting 

### Cylc validation errors 

Because of site file changes. 

### Memory errors 

