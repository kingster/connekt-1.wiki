#### Running _integration_ tests :

##### Introduction

Banta is testing framework written in python utilizing the functionalities provided by a python library called [pytest](http://pytest.org/latest/index.html) similar to testing. The framework has the following features:

 - parallel test runs
 - generate allure reports
 - log jira for failed tests
 - send out status notification emails

##### Installation

Install pip if already not installed. sudo easy_install pip
 1. go to banta folder
 2. provision the framework prior to test run:

	```sh
	sudo pip install -r requirements.txt
	```
 3. execution of Tests:

	```bash
	git clone https://github.com/Flipkart/banta
	```
 4. run tests as:

	```python
	python main.py -t Testfolder_name -g testgroup -n number_of_parallel_processess
	```

	for example to execute tests in the folder `/customer_engagement/connekt` which are marked by group "API" (includes all tests) with a parallelism factor (of say 10) on `stage` (aka sandbox) env, run:
	```python
	python main.py -t connekt -g api -n 10 -e stage
	```

#### Running _unit_ tests :