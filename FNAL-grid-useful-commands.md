* Check your jobs status: `jobsub_q -G <group>`, where for the geniegvpms, group=genie
* Cancel jobs: `jobsub_rm -G genie --jobid <jobid>`, where <jobid> can be obtained with the command above. 
* Check why jobs are on hold: `jobsub_q -G genie --hold`
* Fetch job output: `jobsub_fetchlog -G genie --jobid <jobid>`