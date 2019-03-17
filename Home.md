Quick sketch of set-up

1. DEvelopment machine can be created by starting ec2 instance with right launch template. 
This sets-up the software, installs it, set-ups database, imports it, reads in code from gh and then starts the webserver.

2. Test machine can be set-up by codepipeline and deploy. It needs system with ScholarTest label. Is also automatically triggered by code commit. Test runs are not yet configured, neither prod stage defined or condition to progress there. Codepipe is buggy. When files are existing, it fails. Cold be fixed with pre-build-script to remove all files from the scholar folder. NO specifics defined for testing/prod. Nos cripts to populate db with standard set, or orchestrations of running test scripts. Mocha is installed, with simple test. More tests to be defined on python, and e.g. checking running processes.


