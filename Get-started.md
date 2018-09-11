## Get invited to an existing apimation project
Ask anyone of your team members who already have apimation account to invite you: 
```
apimation invite <your@email>
```

## Create apimation account and project 
To start using apimation you need to create you user account and apimation project. This is necessary for test execution and test asset management.

Before executing this command we recommend that you create a directory for your test project. Say `user_tests`.
* Now create a user by providing your email and setting the project name: 
```
apimation user create --email <your@email> --project <project name>
```

After executing this command apimation CLI client will ask you to set the password for your account. 
When password is set apimation CLI client will create project files and generate client token which will be used for any further access and test execution authorization. 


This is how project hierarchy will look like after project file generation: 


![project hierarchy](static/images/project%20hierarchy.png)


## Restore apimation project using existing account

If this is not your first date with apimation you can restore your project by executing this command: 
```
apimation restore --project <project name>
```

Apimation CLI client will ask you to sign into your account. After successful sign in, apimation CLI client will restore your project.  

## Create [YAML](http://yaml.org/) test assets
All apimation test assets are defined in user readable YAML definitions.
The smallest test asset part is a test step which can be either a HTTP request, system command or 
webhook test step. Steps can be arranged into test cases which form functional test scenarios. These
test case names can be listed in test sets for consequtive test case execution and specific functionality
test grouping like smoke testing, specific component testing and so on.       

### Create test step 
Step is smallest test assert part and is used in test case.      

**Step details**    
To define the test yaml type as test step it is mandatory to set `step` constant value to `test` parameter.      
Example: `test: step`    

To access test step from test case you need to set step `name`.      
Example: `name: <test name>`

**Request details**      
Using apimation you can send request with different HTTP methods, multiple query parameters and headers. This is description of the main request parameters: 
* `method`: available methods are GET, POST, PUT, DELETE, HEAD, OPTIONS. If method is not set GET is default method.     
* `url`: set your request URL. 
* `headers`: you can set any key-value pair as the header. This parameter is optional. 
* `queryParams`: you can set any key-value pair as the URL parameters. This parameter is optional. 

**Step types**      
As mentioned before there are different types of steps. Type of step, mandatory for POST method.    
* `x-www-form-urlencoded` type: used if you want to send simple text/ASCII data. All characters are encoded before sent (spaces are converted to "+" symbols, and special characters are converted to ASCII HEX values)     
* `form-data` type: no characters are encoded. This value is required when you are using forms that have a file upload control.       
* `raw` type: used if you want to send plain text or JSON or any other kind of string.      
* `binary` type: used to send image, audio, video and text files.    
* `assert` type: used for non-http request steps to test string/int/float assertions.         
* `system-cmd` type: used to be able to use shell scripts or system commands in 'body' property of step definition. 

**Variables**     
In the test step you can use variables defined in test case or test environment.      
Example: variable `$url` defined in test environment and query parameter variable `$query` defined in test case can be used in the following way:
```yaml
url: $url
queryParams:
  query: ["$query"]
``` 

**Grep**        
To find and save data from response to variable you can use `greps`. You can use following types: json, xml, text, headers, status, rtt and rsize. 
* `json` and `xml` will enable usage jsonpath and xpath expressions.     
* `text` type is used to extract everything that is in the response body and it possible to use regex groups to extract specific parts of it.
* `headers` is used to get specific header value.     
* `status` used to get response status message.      
* `rtt` is round trip time i.e. response time in milliseconds. 
* `rsize` is responpacket size in bytes.

**Assert**     
Apimation offer two types of asserts:
1. `assertQuick` by using this assert you can assert response status and response time.
2. `assert` by using this assert you can assert json, xml, text, headers, status, rtt, rsize, string, int, float, cmd.

**There are two options to create test step:**
1. Generate test step using Apimation CLI client by execute following command:
```
apimation generate step <step name> -f <feature name>
```
You also can generate test step type with defined type using flag `-t` or `--type`:   
```
apimation generate step <step name> -t <type name> -f <feature name>
```
Available test step types: x-www-form-urlencoded, form-data, raw, binary and system-cmd.

2. Create new YAML test step manually:       
Create `<step name>.yaml` file in `steps` folder with following content: 
```yaml
test: step
name: <step name>
collection:
   name: Feature1
method: GET
url: $url
headers:
 - Content-Type: application/json
greps:
 - varname: $id
   type: json
   expression: $.[0].id
asserts:
 - key: $.[0].title
   type: json
   expected: $bookTitle
   operator: eq
```

Test step advanced documentation available [here](Apimation-YAML-test-scenario-creation#test-step)

### Create test case 
Test case contains test steps and can be run as single case or as set.        

**Case details**    
To define the test yaml type as test case it is mandatory to set `case` constant value to `test` parameter.       
Example: `test: case`    

To access case you need to set case `name`.         
Example: `name: <test name>`      

You also can set case description which will be displayed at test report. This parameter is optional.      
Example: `description: <test case description>`

**Cloud settings**        
All cloud settings are optional and set to `true` by default.         

To manage whether that case need to be saved to cloud you can use `save` parameter.        
Example: `save: false`

To manage whether that case need to be overwritten in the cloud apimation team offer `overwrite` parameter.      
Example: `overwrite: true`     

**Variables**      

You can define standard or JavaScript variables. To define JavaScript variable you need to set its value to executable JavaScript file. Variables defined in test case is reachable in test case steps.       
Example of standard variable definition: 
```yaml
vars:
    $foo: "bar"
```     
Example of JavaScript variable definition:  
```yaml
jsVars:
    $foo: <path to JavaScript file>
```

**There are two options to create test case:**        
1. To generate test case you need to execute following command:
```yaml
apimation generate case <case name> -f <feature name>
```

You also can generate test case with defined type using flag `-t` or `--type`:
```yaml
apimation generate case <case name> -t <type name> -f <feature name>
```

Available test case types: functional, simulationLoad, constantLoad and incrementLoad.         

  2. Create <case name>.yaml file in cases folder with following content: 
```yaml
test: case
name: <case name>
description: GET available books 
casedetails:
  vars:
    $bookTitle: Don Quixote 
  defaultCollection: Feature1
  steps:
  - name: getBooks
```

Please see full description of test case creation [here](Apimation-YAML-test-scenario-creation#test-case) 


### Create test set     
Test set is a group of tests that belong to specific tasks or feature and executed together.      
**Case details**       
To define the test yaml type as test set it is mandatory to set `set` constant value to `test` parameter. Set name is required to execute test set.        
Example: `test: set`    

To execute test set you need to set `name`.         
Example: `name: <test name>`

You also need to define set `description`. 
Example: `description: <test set description>`     

To add cases to set you need to write required cases under `cases` parameter. 
Example: 
```yaml
  cases:
     - <test case name>
     - <test case name>
``` 
        
* To generate test set you need to execute following command:
```
apimation generate set <set name>
```     
or       
 * Create `<set name>.yaml` file in `Sets` folder with following content: 
```yaml
test: set
name: <set name>
description: Book API test set
cases:
  - <case name> 
```

Please see full description of teste set creation [here](Apimation-YAML-test-scenario-creation#test-set-test-suite) 

## Start test engine worker
Test engine worker is component which will execute your tests. It can be started on a different machine than the one where CLI client was started. It is possible to start more than one worker with same configuration as well. 
To start worker you will need worker access token which you can get by contacting us at dev@apimation.com

**There are 3 ways to start a test engine worker:**
1. Easiest way to do so when you just need one worker is by using `--auto` or `-a` on any `apimation run` commands
2. If you want manual control over the worker you can use:
```
apimation worker -h
```
To manually start the worker with `worker` subcommand use:

```
apimation worker start
```
3. To start a worker separate from the CLI you can download the binary found [here](https://github.com/apimation/testEngineWorker/releases/latest)

* Refer to help manual to configure the worker:
```
testEngineWorker -h
```

On first use of apimation CLI client it will ask you to insert worker access token. 
When worker access token is set apimation will create worker configuration. 
This is how worker directory will look like after configuration:

![worker folder](static/images/worker%20folder.png)

* For manual worker you run this command to see if worker is running and its current configuration:
```
apimation worker status
```

* Run this command to see all available workers for current project:
```
apimation worker list
```

**NOTE**

If worker is not available in the returned list output, please check worker log, usually found under worker/logs directory. Contact support if needed.

## Test execution

**NB! Make sure you have read [Test Engine Worker](Get-started#start-test-engine-worker) section before continuing**

* Deploy your first test assets to apimation cloud, this will serve as your backup and as your stable test platform:
```
  apimation deploy
```

**Apimation CLI client provides several options to execute tests** 
```
apimation run -h
```

When using run commands with default options the tests will always run in the state that they are saved on the apimation cloud. For local or branch tests please use `-l`,`--local` flag if you are testing local or branch changes.

* To run tests set with multiple test cases you need execute following command:
```
apimation run set <set name> -e <environment name> [--auto --local]
```
* By executing this command you can run single test case: 
```
apimation run case <case name> -e <environment name> [--auto --local]
```
* To run load test execute:
```
apimation run load <load test name> -e <environment name> [--auto --local]
```
When test run is done apimation CLI client will print HTML link which contains test run results.


Please see the description of apimation CLI client commands [wiki page](Apimation-cli-client-commands) for more information.

[Back to top](Get-started#create-apimation-account-and-project)