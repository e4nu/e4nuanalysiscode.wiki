* Check your jobs status: `jobsub_q -G <group>`, where for the geniegvpms, group=genie
* Cancel jobs: `jobsub_rm -G genie --jobid <jobid>`, where <jobid> can be obtained with the command above. 
* Delete all jobs: `jobsub_rm -G genie --all`
* Check why jobs are on hold: `jobsub_q -G genie --hold`
* Fetch job output: `jobsub_fetchlog -G genie --jobid <jobid>`
* Release job: `jobsub_release -G genie --jobid <jobid>`


Useful documentation: [https://indico.fnal.gov/event/19455/contributions/52455/attachments/32586/39899/DUNE_Jan2018_Tutorial.pdf](https://indico.fnal.gov/event/19455/contributions/52455/attachments/32586/39899/DUNE_Jan2018_Tutorial.pdf)