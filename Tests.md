#### Running _integration_ tests :

##### Introduction

Banta is testing framework written in python utilizing the functionalities provided by a python library called [pytest](http://pytest.org/latest/index.html) similar to testing. The framework has the following features:

 - parallel test runs
 - enerate allure reports
 - log jira for failed tests
 - send out status notification emails

##### Installation

Install pip if already not installed. sudo easy_install pip
 1. Go to banta folder
 2. Provision the framework prior to test run:

	```sh
	sudo pip install -r requirements.txt
	```
 3. Execution of Tests:

	```bash
	git clone https://github.com/Flipkart/banta
	```
 4. Run tests as:

	```python
	python main.py -t Testfolder_name -g testgroup -n number_of_parallel_processess
	```

	for example to execute tests in the folder connekt in customer_engagement which are marked by group "TEST" with a parallelism factor (of say 10), run:
	```python
	python **main.py -t connekt -g test -n 10**
	```

#### Running _unit_ tests :