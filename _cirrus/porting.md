---
layout: page-fullwidth
title: Porting
subheadline: Porting a UM Suite to Cirus
permalink: '/cirrus/porting/'
breadcrumb: true
---
CMS are in the process of finalising ports of some standard UM configurations as well as putting together guidance on how to migrate your own UM workflows.

Information will appear here as it becomes available.

* [General Guidance]({{'/cirrus/porting/general-guidance/' | relative_url }})
* [Quick Start Guide]({{'/cirrus/porting/quick-start/' | relative_url }})
* [Detailed Information]({{'/cirrus/porting/detailed/' | relative_url }})

## Ported UM Workflows

The following workflows have been updated for Cirrus.

| Description         | UM version | Suite id        | Resolution | Resources               | Speed (SYPD) | Cost (CUs/SY) | Notes |
| -----------         | ---------- | --------------- | ---------- | ----------------------- | ------------ | ------------- | ----- |
| GAL9                | 13.8       | u-do527/cirrus  | N96        | 2 nodes: 16x18 x 2 OMP  | 8.65         | 6             |       | 
| UKCM2 (GC5)         | 13.8       | u-dx690/cirrus  | N96-ORCA1  | 4 nodes: UM 16x18 x 2 OMP (2); NEMO: 142 MPI (1); XIOS: 8 MPI (1) | 9.68 | 10 | | 
| UKESM1.1 AMIP       | 13.8       | u-dr799/cirrus  | N96        | 2 nodes: 18x16 x 2 OMP  | 5.37         | 9             |       | 
| UKESM1.1 PI Control | 13.8       | u-dr681/cirrus  | N96-ORCA1  | 6 nodes: UM 18x16 x 2 OMP (4); NEMO: 288 MPI (1); XIOS: 8 MPI (1) | 7.98 | 18 | NEMO compiler flag update | 
| UKESM1.1 Historical | 13.8       | u-dr682/cirrus  | N96-ORCA1  | "" | "" | "" | "" |
 
* Note, for example, u-do527/cirrus indicates the cirrus branch of u-do527.*






