---
layout: page-fullwidth
title: General Guidance
subheadline: Porting a UM suite to Cirrus
permalink: '/cirrus/porting/general-guidance/'
breadcrumb: true
---

{% include alert warning='Under Development' %}

## General PUMA2/Cirrus setup info

### Setting up connection to PUMA2

It is no longer possible to use a passphraseless key to connect from Cirrus login nodes to PUMA2.  The recommended method to login to PUMA2 is by using port-forwarding;  this is setup is also required in order to use the Cylc 8 web UI. Please see [Connection to PUMA2 via Cirrus](https://cms-helpdesk.ncas.ac.uk/t/connecting-to-puma2-via-cirrus/2232) on the CMS Helpdesk. Please do not use ssh-agent forwarding as this can cause problem with Cylc. 

### Add Cirrus ssh-key to your ssh-agent on PUMA2

```
puma2$ ssh-add ~/.ssh/<your-cirrus-key>
```

### Setting up environment on Cirrus

Make sure you have the following line in your `~/.bash_profile` on Cirrus:

```
# Setup environment for running the UM under Rose
. /work/y07/shared/umshared/bin/rose-um-env-puma2
```

## Serial Nodes

There are no serial nodes on Cirrus.  Jobs that used to run on the ARCHER2 serial nodes should be configured to run on a compute node non-exclusively.

Specify the number of tasks (cores) required (e.g. ``--ntasks=2``) and make sure you are **not** specifying ``--exclusive=""``. 

Jobs are allocated memory according to how many tasks are requested, around 2.7 GB per task, so if your job need  more memory, request more tasks accordingly. 

For further details, see the [Cirrus serial jobs documentation.](https://docs.cirrus.ac.uk/user-guide/batch/#serial-jobs)

## Globus 

**TODO** Advise to run pptransfer tasks on a login node (cylc use platform = cirrus-bg) to avoid being changed for data transfer and needing to have .globus file in /epccfs??????

## Efficient use of Compute Nodes

Cirrus nodes are much larger than Archer2 with around 2 times as many cores and 3 times as much memory: 

|  | Archer2 | Cirrus |
| :--- | :--- | :--- |
| Cores per node | 128 | 288 |
| Memory per node | 256 | 768 |

Therefore your job should be running on around 2 times fewer nodes than on Archer2. 

**Make sure your are using resoures efficiently. If your job is using a compute node exclusively, then you will be charged for all cores irrespective of whether you are using all 288 or not.**

* If you don't need a full node for your job, then do not specify exclusive access. 

* Generally for the UM, we want to use all the cores on the node, with 1 core per parallel task or thread. So make sure the number of MPI tasks multiplied by the number of OpenMP threads is a multiple of 288. For example, an MPI decomposition of 9x18 with 2 OMP threads fully uses all 288 cores on a node. 

* For Cylc suites look in the `log/job` file to see what you have requested. You can see the `srun` command by looking in the `job.out` file. This can be useful for coupled jobs. 

* Make sure you are not still requesting 128 cores/node.

* If you want to run under-populated (running with fewer parallel tasks or threads than cores), make sure to space out the MPI tasks evenly across the node. This is the default, but we often specify `--distribution=block:block` which puts tasks next to each other on the node. In this case you also need to set `--cpus-per-task` to space out the tasks. 

The Cirrus documentation has some [example submission scripts.](https://docs.cirrus.ac.uk/user-guide/batch/#example-parallel-job-submission-scripts)

Contact the CMS helpdesk if you need further advice for your workflow. 
