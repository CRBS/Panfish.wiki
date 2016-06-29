[opengridscheduler]: http://gridscheduler.sourceforge.net/
[qstat]: http://gridscheduler.sourceforge.net/htmlman/htmlman1/qstat.html
[cluster]: https://en.wikipedia.org/wiki/Computer_cluster
[perl]: https://www.perl.org/
[metaschedulers]: https://en.wikipedia.org/wiki/Meta-scheduling

Panfish is a multi-cluster submission system written in [Perl][perl] that semi-automatically enables submission of jobs to multiple [clusters][cluster].  Panfish leverages [Open Grid Scheduler formerly Sun/Oragle Grid Engine (OGS)][opengridscheduler] for scheduling jobs.

I know what your thinking, another [meta-scheduler][metaschedulers]... Aren't there enough already... 

Panfish was created for those that use [OGS][opengridscheduler] and want to run jobs on external clusters without making too many changes to the application and want to keep [OGS][opengridscheduler] in charge.

![Panfish overview](images/overview.png)

#### Job submission is similar to [OGS][opengridscheduler]  and [qstat][qstat] can be used to check status

![Panfish example job submission](images/examplesubmission.png)

#### Makes [OGS][opengridscheduler] [cluster][cluster] look bigger then it is

![Panfish Open Grid Scheduler with Shadow Queues](images/biggercluster.png)

#### Makes data transfer easier

![Panfish data transfer](images/datatransfer.png)

#### Panfish supports batching of jobs

![Panfish batching jobs](images/batchingjobs.png)