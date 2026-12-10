---
layout: page-fullwidth
title: Detailed Information
subheadline: Porting a UM suite to Cirrus
permalink: '/cirrus/porting/detailed/'
breadcrumb: true
---

This page provides additional specific information to supplement the [quick-start] guide.  Due to the many different configurations in use, it cannot cover all eventualities. You may also wish to take a look at the [list of ported suites]({{'/cirrus/porting.md#ported-um-workflows' | relative_url }})) for clues on how to update your suite.  Contact the CMS helpdesk if you require further advice. 

***Do we need a table of contents?***

## Slurm directives 

Changes made in the site file. 

Your suite will either have a `site/archer2.rc` or `site/archer2.cylc` file.
Start by copying this to either `site/cirrus.rc` or `site/cirrus.cylc`. 

We recommend to use one of the [template files](quick-start.md#cirrus-site-file) as a reference, even if it doesn't quite match your configuration. It may be useful to compare it to the Archer2 equivalent, to illustrate the changes required. 

**Note:** For some model configurations, the archer2 and cirrus template files have changed quite a bit. In particular, the Jinja code at the top of the file that generates slurm directives for parallel jobs has been removed, and Jinja has been added to the resource sections instead. This mirrors the latest Met Office site file and having the resource calculations under the appropriate block makes it clearer to see how the directives are generated. Some of the Slurm directives have also had to be updated for Cirrus. 

For an explanation of the recommended settings, see the [further information on Slurm directives](#further-information). 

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
  
* Remove any occurrence of `--mem =`  For example in the section `[[UMBUILD_RESOURCE]]`.
  
  **Note:** We now need to request extra cores to gain extra memory - see the [serial jobs section](#serial-jobs). 

### Reconfiguration directives 

* Update the section `[[RCF_RESOURCE]]` to be something like the block below, replacing the equivalent settings.  

Caveats: 
* If your `rose-suite.conf` file does not use `MAIN_RCF_PROCX` and `MAIN_RCF_PROCY`, substitute with the appropriate variables (maybe `RCF_PROCX` and `RCF_PROCY`).
* Keep the `inherit` line as before.
* Keep the execution time limit as before.
* Keep any other settings unrelated to the number of tasks and nodes.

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

* Update section `[[ATM_RESOURCE]]` to look something like the block below.
* Keep in mind the caveats that you may need to adjust variable names, and leave in settings unlrelated to the tasks and nodes. 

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

* Update section `[[UM_RESOURCE]]` to look something like the block below.
* Make sure to remove any previous `ROSE_LAUNCHER_PREOPTS_UM` lines.
* Keep in mind the caveats that you may need to adjust variable names, and leave in settings unlrelated to the tasks and nodes. 

{% raw %}
~~~
    [[UM_RESOURCE]]
        [[[environment]]]
            {% set TOTAL_MPI_TASKS_UM = (ATM_PROCX * ATM_PROCY + (IOS_NPROC if IOS_NPROC is defined else 0)) %}
            {% set TOTAL_CPUS_UM = (TOTAL_MPI_TASKS_UM * OMPTHR_ATM) %}
            {% set ATMOS_NODES = ((TOTAL_CPUS_UM / APPN)|round(0,"ceil")|int) %}
            {% set ATMOS_MPIPROC_PN = ((TOTAL_MPI_TASKS_UM / ATMOS_NODES)|round(0,"ceil")|int) %}
            {% set ATMOS_CPUS_PPROC = (((PPN/APPN) * OMPTHR_ATM)|round(0,"floor")|int) %}
            ROSE_LAUNCHER_PREOPTS_UM = --het-group=0 --nodes={{ATMOS_NODES}} --ntasks={{TOTAL_MPI_TASKS_UM}} --tasks-per-node={{ATMOS_MPIPROC_PN}} --cpus-per-task={{ATMOS_CPUS_PPROC}} --hint=nomultithread --distribution=block:block --export=all,OMP_NUM_THREADS={{OMPTHR_ATM}},OMP_PLACES=cores
~~~
{% endraw %}

* Update the `[[NEMO_RESOURCE]]` section to look something like the block below.
  
{% raw %}
~~~
    [[NEMO_RESOURCE]]
        [[[environment]]]
            {% set OCEAN_NODES = ((NEMO_NPROC / OPPN)|round(0,"ceil")|int) %}
            {% set OCEAN_PPN = ((NEMO_NPROC / OCEAN_NODES)|round(0,"ceil")|int) %}
            {% set OCEAN_CPUS_PPROC = ((PPN / OPPN)|round(0,"floor")|int) %}
            ROSE_LAUNCHER_PREOPTS_NEMO = --het-group=1 --nodes={{OCEAN_NODES}} --ntasks={{NEMO_NPROC}} --tasks-per-node={{OCEAN_PPN}} --cpus-per-task={{OCEAN_CPUS_PPROC}} --hint=nomultithread --distribution=block:block --export=all,OMP_NUM_THREADS={{OMPTHR_OCN}},OMP_PLACES=cores
            {% if XIOS_NPROC is defined and XIOS_NPROC > 0 %}
              {% set XIOS_NODES = ((XIOS_NPROC / XPPN)|round(0,"ceil")|int) %}
              {% set XIOS_CPUS_PPROC = ((PPN / XPPN)|round(0,"floor")|int) %}
              ROSE_LAUNCHER_PREOPTS_XIOS = --het-group=2 --nodes={{XIOS_NODES}} --ntasks={{XIOS_NPROC}} --tasks-per-node={{XPPN}} --cpus-per-task={{XIOS_CPUS_PPROC}} --hint=nomultithread --distribution=block:block --export=all,OMP_NUM_THREADS=1
            {% endif %}
~~~
{% endraw %}

* Finally edit the `[[COUPLE_RESOURCE]]` block to add in these lines. Again no need to update the other settings.

{% raw %}
~~~
        {% set TOTAL_NODES = ATMOS_NODES+OCEAN_NODES %}
        {% if XIOS_NPROC is defined and XIOS_NPROC > 0 %}
          {% set TOTAL_NODES = TOTAL_NODES+XIOS_NODES %}
        {% endif %}
        [[[directives]]]
            --nodes={{TOTAL_NODES}}
~~~
{% endraw %}

### Serial jobs

If you have made the changes above to the `[[HPC_SERIAL]]` section, this will now give you 1 core on a shared node. 

Previously we requested additional memory with the `--mem` flag. Now we need to request additional cores to get the extra memory (around 2.7 GB per core). We request cores with the `--ntasks` option. 

For exmple, if your task requested 30 GB of memory, try requesting 12 cores: 

<table> 
<tr>
<th>Archer2</th>
<th>Cirrus</th>
</tr>
<tr> 
<td><pre>
[[POSTPROC_TRANSFORM_RESOURCE]]
    inherit = POSTPROC_RESOURCE
    [[[directives]]]
        --mem=30Gb
</pre></td>  
<td><pre>
[[POSTPROC_TRANSFORM_RESOURCE]]
    inherit = POSTPROC_RESOURCE
    [[[directives]]]
        --ntasks = 12
</pre></td>
</tr> 
</table>

## Suite changes 

### PPtransfer

* You will need to setup globus for Cirrus - see instructions.

Check your postproc branch is using the lastest version. 

* In `app/fcm_make_pp/rose-app.conf`, remove the revision number for the archer2_jasmin branch, e.g.

```diff
- pp_sources=branches/dev/rosalynhatcher/postproc_2.4_archer2_jasmin_rewrite@5774
+ pp_sources=branches/dev/rosalynhatcher/postproc_2.4_archer2_jasmin_rewrite
```
  **Note:** This may be in an optional config file, under `opt/`

If your suite uses postproc 2.5 then you will need to add one of these branches, depending on what revision your suite uses: 
* `branches/dev/jonnyhtwilliams/r5812_cirrus_to_jasmin_globus`
* `branches/dev/annetteosprey/r5734_cirrus_jasmin`

* Set the pptransfer task to run on the login node by setting the platform to be `cirrus-bg`.

### UKESM coupled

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

## Further information on Slurm directives

## Troubleshooting 

### Cylc validation errors 

Because of site file changes. 

### Memory errors 

Add more tasks. For parallel or whole node jobs, fix the task placement 
