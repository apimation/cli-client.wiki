All appimation CLI client commands are explained here.

# Commands 
1. [`deploy`](Apimation-cli-client-commands#deploy)
2. [`generate`](Apimation-cli-client-commands#generate)
3. [`help`](Apimation-cli-client-commands#help)
4. [`invite`](Apimation-cli-client-commands#invite)
5. [`restore`](Apimation-cli-client-commands#restore)
6. [`run`](Apimation-cli-client-commands#run)
7. [`user`](Apimation-cli-client-commands#user)
8. [`worker`](Apimation-cli-client-commands#worker)

# Global flags 
1. [`--clientToken`](Apimation-cli-client-commands#--clienttoken)
2. [`-h, --help`](Apimation-cli-client-commands#-h---help)
3. [`-p, --project string`](Apimation-cli-client-commands#-p---project)
4. [`-testPath string`](Apimation-cli-client-commands#-testpath)
5. [`-v, --verbose`](Apimation-cli-client-commands#-v---verbose)
6. [`--version`](Apimation-cli-client-commands#--version)

# Commands description 

## `deploy`
### Description:    
Deploy your test assets to apimation cloud.    
### Usage:    
**Flags:**     
`apimation deploy --environments` - deploy only test environments with apimation cloud   
`apimation deploy -f, --force` - deploy assets without prompting user accept   
`apimation deploy -h, --help` - help for deploy    
`apimation deploy --parallel` - set the flag to deploy the test assets to cloud in parallel (default true)    
`apimation deploy -r, --regex string` - deploy test cases that match regex   
### Example:    
`apimation deploy --parallel false`      
`apimation deploy -r account`   

## `generate`
### Description:    
Generate test cases, steps, sets and environment.
### Usage:    
**Commands:**    
`apimation generate case string -f string` - generate new test case     
`apimation generate environment string` - generate new environment        
`apimation generate set string` - generate new set          
`apimation generate step string -f string` - generate new test step    

**Flags:**        
`apimation generate [command] -h, --help` - help for generate
### Example:     
`apimation generate case createAccount -f Feature1`         
`apimation generate environment PROD`       
`apimation generate set Smoke`     
`apimation generate step Login -f Feature1`     
`apimation generate set -h`

## `help`
### Description:    
Apimation CLI client help. 
### Usage:    
`apimation help`

## `invite`
### Description: 
Invite user to your apimation project.   
### Usage:       
**Flags:**     
`apimation invite -h` - help for invite
### Example:
`apimation invite jberzins@apimation.com`
## `restore`

### Description:    
Restore synchronised test assets from apimation cloud.
### Usage:    
**Commands:**    
`apimation restore cases` - restore the test cases to yaml, by default restores all   
`apimation restore environments` - restore environments to yaml, by default restores all   
`apimation restore sets` - restore tests sets to yaml, by default restores all   
`apimation restore steps` - restore the test steps to yaml, by default restores all   

**Flags:**    
`apimation restore [command] -h, --help` - help for restore    
`apimation restore [command] --outputPath string` - lets you restore yaml files into specified path (default "./")       
`apimation restore [command] -r, --regex string` - restores the test data to yaml based on given regex string
### Example:
`apimation restore cases -r account`   
`apimation restore sets --outputPath ~/Desktop/`    


## `run`
### Description:  
Execute created tests.  
### Usage:    
**Commands:**    
`apimation run case string` - run test case by providing the name   
`apimation run load` - run load test scenario   
`apimation run set string` - run test set by providing the name   

**Flags:**    
`apimation run [command] -e, --environment string` - test environment name for test run (default "Staging")    
`apimation run [command] -h, --help` - help for run       
### Example:
`apimation run case createAccount --environment Local`      
`apimation run load loadTestCreation --environment Local`        
`apimation run set Smoke --environment Local`     
`apimation run case -h`

## `user`
### Description:    
Manage user     
### Usage:    
**Commands:**    
`apimation user create` - create new user and generate project files   

**Flags:**    
`apimation user [command] -h, --help` - help for user    
### Example:
`apimation user create --email jberzins@gmail.com -p myProject`       
`apimation user create -h`    


## `worker`
### Description:       
Management for local Test Engine Worker     
### Aliases
worker, workers    
### Usage:    
**Commands:**    
`apimation worker list` - list available workers for this project        
`apimation worker start` - start worker process        
`apimation worker status` - get status of all locally running workers        
`apimation worker stop` - stop already running worker        

**Flags:**    
`apimation worker [command] -h, --help` - help for worker         
`apimation worker [command] --workerRoot string` - directory path for testEngineWorker files
### Example:      
`apimation worker start --workerRoot /Users/jberzins/Documents/apimation/worker/`

# Global flags description 

## `--clientToken`
### Description:       
Set specific client token for project authentification.       
### Usage:      
`apimation run case createAccount -e Local --testPath  apimation/ --clientToken NWFiODkyOTMtM2U1OC1lNWQyLTlmASHDTYzYy0wNWY4OWI2OTo5Y2E2M2Q2MC1ozMGJlLTExZTgtOGJjPO11ZDNlMmQ1ZDc112Q=`

## `-h, --help`    
### Description:     
Help for apimation     
### Usage:      
`apimation run -h`

## `-p, --project`    
### Description:     
Set project name. Works only when used without client token.    
### Usage:      
`apimation user create --email jberzins@gmail.com --project myProject`

## `-testPath `    
Specify specific path to test assets. If not specified project root directory is used (./)        
### Usage:      
`apimation run case createAccount -e Local --testPath  apimation/`      
  
## `-v, --verbose`     
### Description:     
Flag to enable apimation CLI verbose output.    
### Usage:      
`apimation run case createAccount -e Local --verbose`     

## `--version`      
### Description:     
Flag to retrieve apimation CLI client version.          
### Usage:      
`apimation --version`      
     

[Back to top](Apimation-cli-client-commands#commands)