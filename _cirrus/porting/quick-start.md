---
layout: page-fullwidth
title: Quick Start
subheadline: Porting a UM suite to Cirrus
permalink: '/cirrus/porting/quick-start/'
breadcrumb: true
---

These instructions should be appropriate for most UM vn13.x versions. UM suites can be configured in multiple ways, and there is no definitive standard UM job configuration, so this may not cover all the changes required for your workflow. See also the [detailed instructions](({{ '/cirrus/porting/detailed' | relative_url }})) for additional information. 

If you have any problems please contact the CMS Helpdesk. 

### Overview 

First, copy the Archer2 suite you wish to run on Cirrus, check it out and `cd` into its rose directory.

Then follow each of these steps in turn: 
 
* Edit the `flow.cylc` file to add Cirrus.
* Copy the template `cirrus` site file and update for your suite. 
* Edit the metadata file to add Cirrus options.
* Update the suite to use Cirrus and change the processor decomposition.
* Update paths to input files, and optional configurations 

### `flow.cylc` file

Search the `flow.cylc` for any reference to **archer2**. If there are none, go onto the next step. Otherwise, change each instance of a reference to `archer2` with `cirrus`.

For example change

`{% raw%}{% set L_REMOTE_SETUP = true if SITE == 'archer2' else false %}{% endraw %}`

to

`{% raw%}{% set L_REMOTE_SETUP = true if SITE == 'cirrus' else false %}{% endraw %}`

### Cirrus site file

You will need a cirrus site file for your suite. 

We have provided template files for some common workflows, stored under `~annette/site-files`: 

| Config              | Archer2 file                  | Cirrus file |
| :---------          | :-----------                  | :--------------- | 
| Atmos only          | `archer2.cylc_ga`             | `cirrus.cylc_ga` |
| Coupled atmos-ocean | `archer2.rc_ukcm2`            | `cirrus.rc_ukcm2` |
| UKESM1.1 AMIP       | `archer2.rc.ukesm1.1_amip`    | `cirrus.rc.ukesm1.1_amip` |
| UKESM1.1 coupled    | `archer2.rc_ukesm1.1_coupled` | `cirrus.rc_ukesm1.1_coupled` |

* Copy the appropriate template Cirrus file to the `site/` directory of your suite. 

* Then rename the file as either `cirrus.cylc` or `cirrus.rc` depending on whether the other files under `site` have a `.cylc` or `.rc` suffix. 

***Note:*** To check if these are suitable for your suite, compare your `archer2.cylc` or `archer2.rc` to the archer2 templates. If there isn't a suitable template file, follow the [detailed instructions](detailed#cirrus-site-file) for how to modify an Archer2 file for Cirrus, then follow the rest of the steps on this page. If you aren't sure, contact the CMS helpdesk for advice. 

* Your suite may require some additional changes. For example, your suite may have some extra apps which need resource blocks. See the [detailed guide](detailed#serial-jobs) for advice on resources for serial jobs.

### Metadata

In `meta/rose-meta.conf`, locate and change all instances of `archer2` to `cirrus`, `ARCHER2` to `CIRRUS`, `Archer2` to `Cirrus`, etc. For example:

```diff
-[template variables=CIRRUS_GROUP]
+[template variables=ARCHER2_GROUP]
compulsory=true
description=
help=Account code under which to run HPC tasks (e.g. n02-ncas)
ns=host
-sort-key=archer2_2
+sort-key=cirrus_2
title=Account group for HPC tasks
```

Then, search for the string `Max number of processes/node` and update the range to have a maximum value of 288. For example: 

```diff
[template variables=MAIN_ATM_PPN]
compulsory=true
description=
help=
ns=domain/atmos
-range=1:192
+range=1:288
sort-key=1
title=Max number of processes/node
type=integer
```

  There may be more than one of these variables, for example one each for the atmos and ocean components. 

### GUI

Now start up the `rose edit` GUI. 

#### Machine

There will be a warning triangle next to the **suite conf** section. We need to fix the errors to get rid of the warning triangles.  You will likely need to click on the plus sign next to each of the settings below to add it to the configuration.

 * In *suite conf→Host Machine*:
   * Set **Site** to be **Cirrus**
   * Set the **Queue** to **Standard**
   
 * In *suite conf->Host Machine*:
   * Set **Account group**  to the required value.
   * Set **User account** to be your Cirrus username. You can set this to `$USER` and it will pick up your username from your environment. 
   
   Note: *Account group* and *user account* may be contained in the *Host Machine* panel. 

#### Decomposition

 * In *suite conf -> Domain Decomposition -> Atmosphere*:
   * Set the **Max number of processors/node** to be **288** or set **Use max processes per node** to be **true**
   * Change the **Atmosphere decomposition** so that the EW x NS x (OpenMP threads) is some multiple of 288 for most efficient running. Keep the total number of cores roughly the same as for ARCHER2.

   **IMPORTANT**: Please read the [guidance on node usage for Cirrus](general-guidance#efficient-use-of-compute-nodes). As Cirrus nodes are large it is very important to configure jobs correctly to not waste resources, not doing this could be costly to your project. 

 * (Coupled models only) In *suite conf -> Domain Decomposition -> Ocean*:
   * Set the **Max number of processors/node** to be **288** or set **Use max processes per node** to be **true**
   * Depending on the NEMO version, change the **Ocean decomposition** so that the EW x NS equals a multiple of 288; or 
   * If **NEMO: Use land suppression** is set, then set **NEMO: Total number of processors** to be close to a multiple of 288. 

   Note: Depending on the NEMO version you may need to update the EW and NS even with land-suppression. If you get the values wrong, you should get an error in the `ocean.output` file telling you the correct values to use. 

#### Configuration file

 * In *fcm_make_um -> Configuration file*:
   * Set **config_root_path** to `fcm:um.xm_br/dev/jonnyhtwilliams/vnX.Y_cirrus_compile` where **X.Y** is the UM version of the suite.  
   * Remove the revision number from **config_revision** so that the field is blank.
   
   Note: If your suite uses optional configurations you may need to change this in the `app/fcm_make_um/rose-app-cirrus.conf` file.

**Save** the changes.

### General Suite changes

* Update any input file paths as appropriate, e.g. change `/work` to `/epccfs`

* If your suite contains optional configuration override files for ARCHER2 (named `rose-app-archer2.conf`) you will need to copy these to `rose-app-cirrus.conf` and update as appropriate. To find all `rose-app-archer2.conf` files in your suite run:
   * `cd ~/roses/<suite-id>`
   * ` find . -name rose-app-archer2.conf -print`

***Note:*** If your suite uses ozone redistribuiton, see the [detailed guide](detailed#ozone-redistribuition). 

You should now be able to submit the workflow to Cirrus.

See the [troubleshooting guide](detailed#troubleshooting) for help resolving some common issues.  

