## 1 Document Scope

ℹ️ This document explains how to generate new [ETS](https://github.com/icub-tech-iit/electronics-legacy/tree/master/projects/proposal/P2011_14_ETS) installers for `2FOC` and `EMS4` boards

## 2 Requirements

- PC with Windows 10 or higher
- [NSIS](https://nsis.sourceforge.io/Download) Windows installer
- [electronics-legacy](https://github.com/icub-tech-iit/electronics-legacy) repository

## 3 2FOC 
Here is described how to modify the `XML` configuration file for `ETS` test suite (i.e. add/remove/modify a test) and generate the new installer.

### 3.1 Modifying the XML
In the [electronics-legacy](https://github.com/icub-tech-iit/electronics-legacy) repository go to the `2FOC` board install package [folder](https://github.com/icub-tech-iit/electronics-legacy/tree/master/projects/boards/P2009_05_2FOC/test/InstallPackage/src)

The test is split in 2 phases, the first is for the board with the only SMD components solderd and its XML configuration file is [default.xml](https://github.com/icub-tech-iit/electronics-legacy/blob/master/projects/boards/P2009_05_2FOC/test/InstallPackage/src/default.xml), the second phase is made after `THT` components soldering and its XML file is called [fase2.xml](https://github.com/icub-tech-iit/electronics-legacy/blob/master/projects/boards/P2009_05_2FOC/test/InstallPackage/src/fase2.xml).

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/2foc-folder.png">

Edit the `XML` file as per need, a documentation is provided [here](https://github.com/icub-tech-iit/electronics-legacy/blob/master/projects/proposal/P2011_14_ETS/docs/TechnicalSpecification/SC2011_EDL_ETS_0000.docx).

ℹ️ The tests which will be executed are inside the [sequence](https://github.com/icub-tech-iit/electronics-legacy/blob/2bed517b67a4eb9db1de543123e6fd65a4f962ee/projects/boards/P2009_05_2FOC/test/InstallPackage/src/default.xml#L64) XML tag

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/2foc-sequence.png">

### 3.2 Adding/Removing files
If you need to add or remove any file you must edit the [NSIS script](https://github.com/icub-tech-iit/electronics-legacy/blob/master/projects/boards/P2009_05_2FOC/test/InstallPackage/src/installer.nsi) with a text editor (recommended [VS code](https://code.visualstudio.com/) + [NSIS extension](https://marketplace.visualstudio.com/items?itemName=idleberg.nsis)) in the [Section "2FOC TEST sw (required)"](https://github.com/icub-tech-iit/electronics-legacy/blob/2bed517b67a4eb9db1de543123e6fd65a4f962ee/projects/boards/P2009_05_2FOC/test/InstallPackage/src/installer.nsi#L110) section: 

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/2foc-nsis.png">

Add/remove the files needed in the section in the file list : 

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/2foc-files.png">

### 3.3 Compile the script
To generate the new installer, open `NSIS` and click on `Compile NSI scripts` 

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/2foc-compile.png">

It opens the `NSIS` GUI, then `File -> Load Script...` and browse for the [installer.nsi](https://github.com/icub-tech-iit/electronics-legacy/blob/master/projects/boards/P2009_05_2FOC/test/InstallPackage/src/installer.nsi) file:

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/2foc-load.png">
<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/2foc-nsi-installer.png">

The script will be automatically compiled, then check for successful operation : 

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/2foc-check-compilation.png">

The new installer is located here :

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/2foc-setup.png">

## 4 EMS4 
Here is described how to modify the `XML` configuration file for `ETS` test suite (i.e. add/remove/modify a test) and generate the new installer.

### 4.1 Modifying the XML
In the [electronics-legacy](https://github.com/icub-tech-iit/electronics-legacy) repository go to the `EMS4` board install package [folder](https://github.com/icub-tech-iit/electronics-legacy/tree/master/projects/boards/P2012_01_EMS4/sw/PC%20application)

The XML file that configures the tests is [default.xml](https://github.com/icub-tech-iit/electronics-legacy/blob/master/projects/boards/P2012_01_EMS4/sw/PC%20application/default.xml)

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ems-folder.png">

Edit the `XML` file as per need, a documentation is provided [here](https://github.com/icub-tech-iit/electronics-legacy/blob/master/projects/proposal/P2011_14_ETS/docs/TechnicalSpecification/SC2011_EDL_ETS_0000.docx).

ℹ️ The tests which will be executed are inside the [sequence](https://github.com/icub-tech-iit/electronics-legacy/blob/2bed517b67a4eb9db1de543123e6fd65a4f962ee/projects/boards/P2012_01_EMS4/sw/PC%20application/default.xml#L117) XML tag

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ems-sequence.png">

### 4.2 Adding/Removing files
If you need to add or remove any file you must edit the [NSIS script](https://github.com/icub-tech-iit/electronics-legacy/blob/master/projects/boards/P2012_01_EMS4/sw/PC%20application/installer.nsi) with a text editor (recommended [VS code](https://code.visualstudio.com/) + [NSIS extension](https://marketplace.visualstudio.com/items?itemName=idleberg.nsis)) in the [EMS4 (STM32F407) - V 1.0"](https://github.com/icub-tech-iit/electronics-legacy/blob/2bed517b67a4eb9db1de543123e6fd65a4f962ee/projects/boards/P2012_01_EMS4/sw/PC%20application/installer.nsi#L50) section: 

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ems-nsis.png">

Add/remove the files needed in the section in the file list : 

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ems-files.png">

### 4.3 Compile the script
To generate the new installer, open `NSIS` and click on `Compile NSI scripts` 

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ems-compile.png">

It opens the `NSIS` GUI, then `File -> Load Script...` and browse for the [installer.nsi](https://github.com/icub-tech-iit/electronics-legacy/blob/master/projects/boards/P2012_01_EMS4/sw/PC%20application/installer.nsi) file:

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ems-load.png">
<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ems-nsis-installer.png">

The script will be automatically compiled, then check for successful operation : 

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ems-check-compilation.png">

The new installer is located here :

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ems-setup.png">

## 5 Produce a new ETS release
To produce a new `GitHub` release of `ETS` both for `2FOC` and `EMS4` boards : 

#### 5.1 Go to the [Releases](https://github.com/icub-tech-iit/ipts/releases) section of the repo

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ipts/ipts-releases.png >

Search the last `ETS` release available to know which tag has to be created

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/ets-release.png" px >

In this case, the new release will be `1.0.4`

#### 5.2 Click on `Draft a new release`

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ipts/new-release.png">

#### 5.3 Fill in the Release title and body following the previous formats

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/release-format.png" px >

#### 5.4 Add attachments to the release

  Needed attachments are the new installer, the test procedure (i.e. [2FOC](https://icub-tech-iit.github.io/procedures/tp-2foc/))
 
<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ets/assets-release.png" px >

#### 5.5 Tag the new release

<img src ="https://github.com/icub-tech-iit/ipts/blob/master/assets/wiki/ipts/tag-release.png">

ℹ️  The link to the new release should be provided to the supplier who will test the new boards