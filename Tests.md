#### Running _integration_ tests :

##### Introduction

Banta is testing automation framework written in python utilising the functionalities provided by a python library called pytest similar to testng. The framework has the following features:

 * It can run tests parallelly
 * Generates allure reports
 * Logs Jira for failed tests
 * Sends out status emails

##### Installation

Install pip if already not installed. sudo easy_install pip
 * Go to banta folder
 * Run the command sudo pip install -r requirements.txt
 * The framework is ready to be run
 * Execution of Tests

Clone the framework from [here](https://github.com/Flipkart/banta)

To run any tests, the command is python main.py -t Testfolder_name -g testgroup -n number_of_parallel_processess

for example to execute tests in the folder connekt in customer_engagement which are marked by group "TEST" and run with 10 parallel processes then run the command python **main.py -t connekt -g test -n 10**

#### Running _unit_ tests :