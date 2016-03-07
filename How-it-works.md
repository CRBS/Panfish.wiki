[opengridscheduler]: http://gridscheduler.sourceforge.net/
[tree]: https://en.wikipedia.org/wiki/Tree_(Unix)

#### Overview

The figure below shows an example job **test.sh** and how it would be run normally via [Open Grid Scheduler formerly Sun/Oracle Grid Engine (OGS)][opengridscheduler] and how it would be run via Panfish.

![how it works overview](images/how_it_works_overview.png)

The following sections break down the steps from the above figure.

#### Uploading Data

**panfishchum** is basically a wrapper for **rsync.**  The job of **panfishchum** is to send the data to the remote clusters following the structure seen in the figure below. 

![panfishchum upload](images/panfishchum_upload.png)

#### Submitting a Job
**panfishcast** is used to submit a job to Panfish.  **panfishcast** attempts to have a similar interface to **qsub** as seen below:

![panfishcast submit](images/panfishcastsubmit.png)

What is happening is **panfishcast** submits **panfishline** jobs to [OGS][opengridscheduler] via **qsub** to special queues known as **shadow** queues for the local and remote clusters.  [OGS][opengridscheduler] assigns the **panfishline** job to a queue and runs it.

![panfishcast run](images/panfishcastrun.png)

**Panfishline**, also known as a **shadow** job since it merely shadows the real job, inserts information about the real job into the **Panfish** database and waits for the database state to change to complete.  This arrangement lets [OGS][opengridscheduler] control the quantity and destination where jobs are being run.

![panfishline](images/panfishline.png)

Although not depicted in the figure at the start of this page, the **Panfish** daemon takes the jobs from the database, batches, generates submit files, and submits the jobs to the local and remote clusters to run.  

![panfishdaemon](images/panfishdaemon.png)

The **Panfish** daemon also watches for job completion and updates the database.

The **Panfish** daemon is a simple command line program that can be invoked directly or via a periodic cronjob that is run on the local [OGS](opengridscheduler) cluster and on all of the remote clusters in the same manner.

#### Downloading Data

**panfishland** is also basically a wrapper for **rsync.**  The job of **panfishland** is to download the data from the remote clusters as seen in the figure below. 

![panfishland download](images/panfishland_download.png)
