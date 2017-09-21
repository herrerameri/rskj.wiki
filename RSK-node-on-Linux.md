Here you have the steps to compile and run a RSK node on Linux.
This explanation use Bodhi Linux, on Ubuntu Linux with a Moksha desktop (it's pretty lightweight). 

This page is organized in this way:

[Pre-requisites](#pre-requisites)

[Get the source code](#get-the-source-code)

[Get external dependencies](#get-external-dependencies)

[Ensure the security chain](#ensure-the-security-chain)

[Compiling and running the node](#compiling-and-running-the-node)

## Pre-requisites
First of all, you will need to install:


| Dependency        | Link           | Details|
| ------------- |:-------------:|:-------------:|
|Git for Windows|[Git](https://git-scm.com/download/linux)| Command line tool|
|Java JDK 8 |  [Java 8 JDK](http://www.webupd8.org/2012/09/install-oracle-java-8-in-ubuntu-via-ppa.html) |To check if installation went correctly, check the version with command: `java-version`. Then, as admin, modify `/etc/enviroment` adding JAVA_HOME="/usr/lib/jvm/java-8-oracle"|
|SDKMAN |   |To check if installation went correctly, check the version with command: `sdk version`.|
|GRADLE| `sdk install gradle 4.1` ||
| IntelliJ IDEA |  [IntelliJ IDEA Community](https://www.jetbrains.com/idea/download/#section=linux) | Java IDE |


## Get the source code 
Using the installed command-line tool Git, you need to retrieve (or clone) the RskJ Github source code from [here](https://github.com/rsksmart/rskj).

Run this command on Git command line:
```
git clone --recursive https://github.com/rsksmart/rskj.git
```
*Note:* it is better to download the code into a short path.

## Get external dependencies
Before we can launch IntelliJ IDEA, we need an important step.
Browse in your RskJ clone directory and then launch `configure.sh` with the following terminal command:
`./configure.sh`
This will download and set important components (e.g. Gradle Wrapper). 

## Ensure the security chain
Ensure the security chain of the downloaded source code as explained [here](https://github.com/rsksmart/rskj/wiki/Ensure-security-chain-of-RskJ-source-code).

## Compiling and running the node
After opening IDEA we need to load the RskJ project, this can be done by using the *Import project* option in IDEA.

To do that follow the next steps:

- Go to *File* -> *New* -> *Project from Existing Sources...*
- Browse in the RskJ downloaded code the file `rskj\build.gradle` and select it.
- Within the dialog select *Use default gradle wrapper* and then press *Finish*.

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/IdeaRskJWelcome.png)


### IDEA Build/Run configuration

We need to create a new configuration profile to run the node from IDEA.
Part of the configuration information that needs to be provided is related to the node itself, you can find a sample configuration file on: /classes/production/rskj-core/config/rsk-sample.conf. Some settings need to be initialized and you can learn to do that [here](https://github.com/rsksmart/rskj/wiki/How-to-initialize-RSK-node-configuration-file-settings).

Next step is to create a new configuration profile on IDEA, that can be done by clicking on *Run* -> *Edit Configurations* or as shown in the following picture:

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/EditConfigs.png)

Then set the options as shown below:

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/AddNewConfig.png)

- Main Class: co.rsk.Start
- VM Options: -Drsk.conf.file=/path/to/rsk-sample.conf
- Working directory: /path/to/code/rskJ
- Use classpath of module: rskj-core_main

### Running the node

We are ready to run the node using IDEA, just press the *Start* button at the right of the configuration we've just created.

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/Run.png)

If everything is OK you should see the debug information like that

![img](https://github.com/rsksmart/rskj/wiki/img/howToInstallAndRun/Running.png)

And yes! Congratulations! Now you're running a local RSK node :)
