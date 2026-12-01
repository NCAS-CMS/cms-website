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

Explanation of the changes made ... 

### Issues with NEMO3.6 ocean 

Suites based on the NEMO3.6 ocean may require this override to the compiler options: 

In `app/fcm_make_ocean/file/fcm-make.cfg` add  `build-ocean.prop{fc.flags}[nemo/NEMOGCM/NEMO/OPA_SRC/IOM/iom_nf90.F90] = $fcflags_nemo_common -O0 -Ovector1 -hfp0 -hflex_mp=strict -hipa0 -G1 $fcflags_omp $fcflags_coupling`

If not included the suite will crash in the first timestep with an error in the ocean. 

