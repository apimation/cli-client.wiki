
## Introduction 
Apimation team offer Apimation CLI client - test management and execution tool. Apimation CLI client installation is simple and should only take a few minutes. To execute Apimation CLI client, you will need to run commands from a  command prompt(Windows) or a terminal(Linux, OSX). 
## Brew installation
[Brew](https://brew.sh/) is the easiest way to start using apimation CLI client.     
First, register apimation brew tap:
```
brew tap apimation/brew-taps https://github.com/apimation/brew-taps.git
```

 Then update brew tap:  
```
brew update
```

 Finally, you need to install latest apimation version:
```
brew install apimation
```

***

To update installed Apimation CLI client execute: 
```
brew update
```
 and then:
```
brew upgrade apimation
```

## Binary installation

* To start using Apimation CLI client from binaries you need to [Download](https://github.com/dlocmelis/apimation-cli-client/releases/latest) it. 

We recommend to create an alias for CLI client, like in this example:
```
alias apimation="<path to apimation>"
```


***

 To make sure that apimation cli client successfully installed execute: 
```
apimation -h
```
