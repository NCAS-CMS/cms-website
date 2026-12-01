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

| Description         | UM vn | Suite id        | Resolution | Resources | Speed<br>(SYPD) | Cost<br>(CUs/SY) | Notes |
| :-----------        | :---- | :-------------- | :--------- | :----------------------       | :-----------    | :-------------   | :----- |
| GAL9                | 13.8  | u-do527/cirrus  | N96        | 2 nodes:<br>16x18x2 | 8.65            | 6                |       | 
| UKCM2 (GC5)         | 13.8  | u-dx690/cirrus  | N96-ORCA1  | 4 nodes:<br>2 UM: 16x18x2<br>1 NEMO: 142<br>1 XIOS: 8| 9.68 | 10 | | 
| UKESM1.1 AMIP       | 13.8  | u-dr799/cirrus  | N96        | 2 nodes:<br>18x16x2 | 5.37            | 9                |       | 
| UKESM1.1 PI Control | 13.8  | u-dr681/cirrus  | N96-ORCA1  | 6 nodes:<br>4 UM: 32x18x2<br>1 NEMO: 288<br>1 XIOS: 8 | 7.98 | 18 | [NEMO compiler flag update]({{'/cirrus/porting/detailed.md#issue-with-nemo36-ocean' | relative_url }} | 
| UKESM1.1 Historical | 13.8  | u-dr682/cirrus  | N96-ORCA1  | "" | "" | "" | "" |
 
* Note, for example, u-do527/cirrus indicates the cirrus branch of u-do527.
* UM decomposition is expressed as the number of MPI tasks in the X direction (EW) x the Y direction (NS) x the number of OpenMP threads 
* NEMO decomposition is just the number of MPI tasks
* XIOS is the number of MPI tasks 



