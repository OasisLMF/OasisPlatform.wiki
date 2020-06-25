Adding Model Tests to Jenkins
=============================

Each model connected to the Jenkins CI/CD server has the option to add tests using example sets of OED input files and an `analysis_settings.json`.  This document will focus on how to extend these using the PiWind model as an example. 

## Test configuration file 

All available test case is set in a `config.ini` file stored within the model repository, for PiWind this is [tests/test-config.ini](https://github.com/OasisLMF/OasisPiWind/blob/master/tests/test-config.ini).

#### Default section
In general, this section should not need to be edited, with the exception of `TEST_MODEL` which selects which model section to pickup settings and tests cases from. 
```
[default]
TEST_OUTPUT_DIR=output    # Sets the download path for fetching output TAR files (relative to the conf.ini location)
TEST_LOG_DIR='./'         # Sets the log storage location, (relative to the conf.ini location)
TEST_MODEL=PiWind         # Sets which model sub-section to use from the test conf.ini 
CLEAN_UP=false            # Send cleanup `DELETE` calls to the API after a test has completed 
```

#### Model sub-section 

```
[piwind]
MODEL_ID=PiWind 
VERSION_ID=1 
SUPPLIER_ID=OasisLMF
RUN_TEST_CASES=0_case 1_case control_set
EXPECTED_OUTPUT_DIR=ci/expected
```



### Adding a new test case




