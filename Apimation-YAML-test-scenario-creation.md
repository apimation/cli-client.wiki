**Test assets in yaml must be categorized in following:**
* All test environment files can be saved in any folder name, recommended to be under `Environments/`
* All test set files can be saved in any folder name, recommended to be under `Sets/`
* All test cases should be saved under folder `cases`
* All test steps should be saved under folder `steps`
* All load test scenarios can be saved under any folder name
* Steps can be defined either in test case yaml list section steps or in dedicated step yaml file 
* If step is defined in step yaml then in test case it is enough to declare its `name`, `collection name` and `load: true`, to overwrite any of step details for the test case you can use `overwrite: true` and just redefine the needed detail

### Legend
_Optional parameters are marked with: [optional]_



# Test environment
### Description
```yaml
test: environment `mandatory property key and constant value to define the test yaml type as test environment`
name: string `Name label of environment, used to set test environment in cli client`
globalVars: `Dictionary which holds all the global variable data (scoped through all test cases in run)`
    (varname:string): (varvalue:string|int)
```
### Example
```yaml
test: environment
name: Staging
globalVars:
  $mainURL: http://35.198.148.100:7777
```
# Test case
### Description
```yaml
test: case `mandatory property key and constant value to define the test yaml type as test case`
name: string `Name label of test case`
description: string `Description of test case` [optional]
save: boolean `true by default, set to false if test case does not need to be saved in the cloud` [optional]
overwrite: boolean `true by default, set to false if test case does not need to be overwritten in the cloud` [optional]
casedetails: `Case details is a dictionary which holds all the test case data`
    jsVars: `Dictionary of apimation variables as keys and executable javascript file paths as values, always started with '$'` [optional]
        (varname:string): (varvalue:string)
    vars: `Dictionary of apimation variables where the key is varname starting with '$' and the value is variable value` [optional]
        (varname:string): (varvalue:string|int)
        ...
    loop: `List of loop conditions for a range or single unit of steps` [optional]
        -   range: string(/^(\d+-\d+)|(\d+)/)
            count: (int|"$len($jsonArr)") `Values for loop count can be either static or dynamic, use $len() function call and provide an apimation variable with json array value for the dynamic calculation` 
            listInPositions: `Dictionary with apimation variables with list of values and each of them will be used for each loop iteration`
                (varname:string): [(varvalue:string),...]
                ...
            variableInPositions: `Dictionary with apimation variables with apimation variable as a value that represents a json list or a list variable from grep feature`
                (varname:string): (variable:string)
        -   ...
    defaultCollection: string `Name of default collection for all steps for loading`
    steps: `List of test case steps defined. Use environment, case variables and/or function calls if needed. For example in url value: $api/books/$id`
        -   name: string `Name label of test step`
            loadFrom: string `Name of collection to load step from` [optional] unless `defaultCollection` is not defined for loading or overwrite of defaultCollection is necessary
        -   ...
```

### Example
```yaml
test: case
name: Retrieve user
setName: user
casedetails:
  vars:
    $assertEpochDate: $dateToEpoch(2006-01-02T15:04:05.000Z)
  jsVars:
    $assertUserDescription: "Tests/UserTests/js/getUserDescription.js"
  loop:
    - range: 1
      count: 3
      listInPositions:
        $userRole: ["Administrator",
                    "Author",
                    "Subscriber"]
        $assertAge: [37
                     27,
                     34]
      variableInPositions:
        $roleID:   $roleIDList,
        $roleRate: $roleRateList
  steps:
    - name: GET $userRole
      collection:
        name: user
      load: true
```
Apimation also offer possibilities to include [javaScript](https://www.javascript.com/) in your test case. To start using javaScript in your tests you need to provide path to javaScript file.
Provided example test case includes javaScript file `getUserDescription.js` with following content: 
```javaScript
getUserDescription();

function getUserDescription() {
    return "User descripton"
}
``` 

# Test step 
### Description
```yaml
test: step `mandatory property key and constant value to define the test yaml type as test step`
name: string `Name label of test step`
collection:
    name: string `Name label of collection to which the step belongs (like a category)`
exitOnFail: bool `Set to true if test case execution needs to be stopped after this step failure`
method: string("GET"|"POST"|"PUT"|"DELETE"|"HEAD"|"OPTIONS") `http method for the http request, if not set GET is default`
url: string `URL value for http request`
type: ("x-www-form-urlencoded"|"form-data"|"raw"|"binary"|"assert"|"system-cmd") `Type of step, mandatory for POST method; For non-http request steps: use 'assert' to test string/int/float assertions; use 'system-cmd' to be able to use shell scripts or system commands in 'body' property of step definition`
queryParams: `Dictionary with query parameters` [optional]
    (paramname:string): [(paramvalue:string),...]
headers: `Dictionary of http headers` [optional]
    (headername:string): (headervalue:string)
    ...
delay: int `step execution delay after the previous step in seconds` [optional]
#Depending on type use the according content
#if type=="x-www-form-urlencoded"
urlEncodedParams: `Dictionary of url encoded parameters` [optional]
    (paramname:string): [(paramvalue:string|int),...]
    ...
#if type=="form-data"
formData: `List of form data parameters` [optional]
    -   name: string
        value: string
        type: ("file"|"text")
        filename: string
    -   ...
#if type=="raw"
body: string `Raw body of string or multiline strings` [optional]
#if type=="binary"
binaryContent: `Binary data body option` [optional]
    value: string `Content of binary data in base64`
    filename: string
greps: `List of greps: apimation way of calling extracts from any part of the response` [optional]
    -   varname: string `name of apimation variable in which the extracted value will be saved, points to variable position when used together with listname`
        type: ("json"|"xml"|"text"|"headers"|"status"|"rtt"|"rsize") `Type of extraction; json and xml will enable usage jsonpath and xpath expressions; text type is used to extract everything that is in the response body and it possible to use regex groups to extract specific parts of it; headers is used to get specific header value; status used to get response status message; rtt is round trip time i.e. response time in milliseconds; rsize is responpacket size in bytes`
        expression: "$.webhook.id" `For json use jsonpath expression, for xml use xpath expression, for text use strivalues or regex expression with group, for headers use header name, index and regex if needed, i.e. Location{http://(\d+)}, for status, rtt and rsize expression is not needed,`
        listname: string `name of apimation list that the value will be saved into`
    -   ...
assertQuick: `shortcuts of asserts` [optional]
    status: string `Response status assertion`
    responseTime: string `Response time assertion`
asserts: `List of assertions` [optional]
    -   key: string `depends on type, see greps section expression property`
        type: ("json"|"xml"|"text"|"headers"|"status"|"rtt"|"rsize"|"string"|"int"|"float"|"cmd") `string, int, float types are used to compare given value in 'key' property to 'expected' property value; 'cmd' is used to assert either cmd output or exitCode, for other types see grep type section`
        operator: ("eq"|"ne"|"gt"|"lt"|"ge"|"le"|"regex") `operator values`
        expected: string `expected value`
        description: string `description of assert`
        jsonValueType: ("value"|"count") `only for json type: by default set to value, set to count if length comparison needed`
conditionalGreps: `conditional grep is used to filter an array of json or xml object nodes by a given node property and saeach of filtered nodes expected property value into a json array list which is then saved to an apimation variable` [optional]
    -   type: ("json"|"xml") `see information on types of 'greps' property`
        srcPath: string `xpath or jsonpath that points to the list of json or xml objects, the one that will be filtered`
        dstVar: string `apimation var list in which the filtered values will be saved, the list format is json array`
        positionVar: string `variable name used by load test to iterate through the apimation var list provided`
        srcField: string `node property name to filter by`
        operator: ("eq"|"ne"|"gt"|"lt"|"ge"|"le"|"regex") `operator values`
        expected: string `expected value to compare the srcField to`
        resultField: string `node property to extract and save into the list if the condition is true`
loop: `Holds step loop conditions` [optional]
    interval: int `loop interval in seconds`
    loop: boolean `set if loop is needed`
    count: int `maximum loop count`
    conditions: `loop exit conditions, has same properties as assert object`
        -   ...
nostore: boolean `false by default, set to true if step does not need to be saved into the specified collection` [optional]
load: boolean `false by default, set to true if step needs to be loaded` [optional]
append: boolean `false by default, set to true if given step properties need not to be overwritten or else those step properties that are defined will be appended` [optional]
```
### Example
```yaml
test: step
name: GET $userRole
collection:
  name: user
url: $mainURL/user
queryParams:
  query: ["$userRole"]
assertQuick:
  status: 200 OK
greps:
  - varname: $userName
    type: json
    expression: $.name
  - varname: $userId
    type: json
    expression: $.id
asserts:
  - key: $.role
    operator: eq
    expected: $userRole     
  - key: $.age
    operator: eq
    expected: $assertAge
  - key: $.serverTime
    operator: eq
    expected: $assertEpochDate  
  - key: $.description
    operator: eq
    expected: $assertUserDescription
```

# Test set (test suite)
### Description
```yaml
test: set `mandatory property key and constant value to define the test yaml type as test set`
name: string `Name label of test set, used to trigger test set execution in cli client`
description: string `Description of test set`
cases: `list of test case names to be included in test set`
  - string
  ...
```
### Example
```yaml
test: set
name: calls
description: GET and POST calls set
cases:
- getCalls
- postCalls
```
# Simulation load test
### Description

Simulation load tests run on principle that one test case can be executed for a number of users within a duration of certain time frame. The user load can be distributed across many worker types. The distribution is random as it usually is in production. Although the load will be very close to average request per second metric.


```yaml
test: load `mandatory property key and constant value to define the test yaml type as test load`
name: string `Name label of test load case`
loadtype: "simulation"
details:
    setupCases: [string, string,...] `List of test case names which will be executed before main tests` [optional]
    testCase: string `Name of test case for load scenario that is defined under project scope`
    finalCases: [string, string,...] `List of name labels of test cases which must be executed after all test has been executed` [optional]
    environment: string `Name of default environment for load test execution` [optional]
    users: int `Number of total users in scope of which testCase will be executed`
    duration: string `duration of load test scenario in seconds(s), minutes(m), hours(h)`
    distribution: "random" `For now only random distribution is allowed as value`
    workers: `list of workers through which load test will be distributed`
        -   worker: string `Type name of worker`
            users: int `Number of users for particular worker`
        -   ...
    input-positions:
        fromList: `Dictionary which holds variables as keys and list of values for each of them`
            (varname:string): [(varvalue:string|int), varvalue, varvalue...]
            example:
            $variable1: ["var value", "var value 2", "value 3"]
            $variable2: ["var value"]
        fromVar: `Dictionary which holds variables as keys and variables that are resolved to list during runtime`
            (varname:string): (varvalue:string|int)
            example:
            $variable1: $varList1
            $variable2: $varList2
    secondaryWorker: string `Worker type for setup and final case execution` [optional]
    writeVariablesInYamlToFile: string `Path to yaml file to which to write all load test scoped (load test, setup and final test cases) variables` [optional]
    writeVariablesToFile: string `Path to ini type file to which to write all load test scoped (load test, setup and final test cases) variables` [optional]
    asserts: `List of performance type assertions` [optional]
        -   type: string ("latency"|"wait"|"requestrate"|"requestcount"|"status")
            metric: string ("max"|"mean"|"50th"|"95th"|"99th"|"total"|status code)
            operator: ("eq"|"ne"|"gt"|"lt"|"ge"|"le"|"regex") `operator values, defaults to 'le' less than or equals`
            expected: (string|int) `Latency,wait types: duration in milliseconds(ms), seconds(s) or minutes(m); requestrate and requestcount types: int; status type: int(response count)`

```
### Example
```yaml
test: load
name: loginLoadTest
loadtype: simulation
details:
  setupCases: ["Create account"]
  finalCases: ["Delete user account"]
  testCase: Login
  users: 100
  duration: 180s
  distribution: random
  workers:
    - worker: loc
      users: 100
  input-positions:
    fromList:
      $userName: ["testUser"]
      $userPassword: ["password"]
  asserts:
    - type: latency
      metric: 95th
      expected: 5s
```
# Constant load test 
### Description

Constant load tests run on principle that all requests that are defined in the test case and set as property 'testCase' will be run in loop at a constant request rate per second set as property 'rate' for duration of time that is set as property 'duration'.

```yaml
test: load `mandatory property key and constant value to define the test yaml type as test load`
name: string `Name label of test load case`
loadtype: "constant"
details:
    testCase: string `Name of test case for load scenario that is defined under project scope`
    environment: string `Name of default environment for load test execution` [optional]
    rate: int `Requests per second, constant load rate`
    duration: string `Duration of constant load test in seconds(s), minutes(m), hours(h) - 10s, 10m, 1h`
    workerType: string `Worker type that are setup for the load test`
    maxIdleConnections: int `Number of maximum idle connections` [optional] `500 by default`
    httpTimeout: string `HTTP timeout for each request, example: 30s` [optional] `30s by default`
    asserts: `List of performance type assertions` [optional]
        -   type: string ("latency"|"wait"|"requestrate"|"requestcount"|"status")
            metric: string ("max"|"mean"|"50th"|"95th"|"99th"|"total"|status code)
            operator: ("eq"|"ne"|"gt"|"lt"|"ge"|"le"|"regex") `operator values, defaults to 'le' less than or equals`
            expected: (string|int) `Latency,wait types: duration in milliseconds(ms), seconds(s) or minutes(m); requestrate and requestcount types: int; status type: int(response count)`
```

### Example
```yaml
test: load
name: constantLoginLoadTest
loadtype: constant
details:
    testCase: Login
    environment: Staging 
    rate: 1
    duration: 60s
    workerType: loc
    maxIdleConnections: 400
    httpTimeout: 25s
    asserts:
      - type: latency
        metric: 50th
        operator: lt
        expected: 5s
```
# Increment load test 
### Description

The goal of increment load tests is to find the point of failure at certain request rate. 
Increment load tests run on the principle that all requests that are defined in the test case which is set as 'testCase' will be run in multiple parallel threads. Execution starts with initial request rate set as 'startRPS' and continues for the duration of warm-up time set as 'warmUP'. It is followed by regular request rate increase which is defined as request rate increments set as 'incrementRPS' per time interval set as 'incrementInterval'. Request rate increase proceeds until first failure or maximum duration timeout set as 'maxDuration' has been reached.

```yaml
test: load `mandatory property key and constant value to define the test yaml type as test load`
name: string `Name label of test load case`
loadtype: "increment"
details:
    testCase: string `Name of test case for load scenario that is defined under project scope`
    environment: string `Name of default environment for load test execution` [optional]
    startRPS: int `Requests per second, load rate at test start`
    maxDuration: string `Max duration of increment load test in seconds(s), minutes(m), hours(h) - 10s, 10m, 1h`
    incrementRPS: int `Added requests per second, every increment interval`
    incrementInterval: string `Increment RPS increase time in seconds(s), minutes(m), hours(h) - 10s, 10m, 1h`
    warmUp: string `Execution time with start RPS in seconds(s), minutes(m), hours(h) - 10s, 10m, 1h`
    workerType: string `Worker type that are setup for the load test`
```

### Example
```yaml
test: load
name: incrementLoginLoadTest
loadtype: increment
details:
    testCase: Login
    environment: Staging 
    startRPS: 100
    maxDuration: 20s
    incrementRPS: 10
    incrementInterval: 1s
    warmUp: 1s
    workerType: loc
 ```
[Back to top](Apimation-YAML-test-scenario-creation#test-environment)