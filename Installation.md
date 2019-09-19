Hi Welcome to Lunes Platform, a new exciting Blockchain platform. This document describes the overall view for the Lunes Node installation and structure.

A Lunes Node is a node of Lunes Blockchain network. Every Lunes Node comprises a set of 
* command scripts
* lunesnode jar file
* lunesnode directory structure

## Installation Steps
The installation process will create a series of root subdirectories, as explained in *Lunes Directory Structure*, and a configuration file.

If you choose to install LunesNode as service, the installation script will create a *lunesnode* service, your *wallet* and seed words file, and a root structure.

If you choose to run LunesNode from source, this will create a local folder in which you should run the building command from a terminal or a command prompt.

Please, read the following sections carefully to see which option suits you best.

## Lunes Directory Structure
Lunes Node creates a lunesblockchain directory in the home user folder. The lunesblockchain directory structure encapsulates the *data*, *log* and *wallet* directories. The *data* and *log* directories are the main loca installation the *data* directory keeps the Blockchain data, as the *log* directory keeps local logs for the Lunes Node.

*wallet* directory keeps data about the wallet. It is set for the first tyme your blockchain run. In this directory is kept the *wallet.dat* file this file contains the hash of your wallet's seed and the password set as a configuration on the *lunes.conf* file.

## Use LunesNode as a service on a Linux Machine
In a Linux Machine, clone the https://github.com/Lunes-platform/install_node.git repository at GitHub.

Login as *root* and run the install_node.sh script and follow the instructions.

Before you run the service start command, set the *seed* option at *wallet* section in *lunes.conf* file at */etc/lunesnode/* directory to the seed hash informed in the *PASSWORD.TXT* file.

Then run
`systemctl start lunesnode.service`

If you need to stop the service use the command
`systemctl stop lunesnode.service`

For status checkin use the command
`systemctl status lunesnode.service`


## Build LunesNode from source files
Install java JDK 8 or newer. If you are on a Linux machine, use your package manager to install the newest version of openjdk or install Oracle's JDK. If you are on a Windows Machine, go to Oracle's website and download the newest version of JDK and follow the instructions.

Install sbt (Scala Build Tool). Go to the SBT website (www.scala-sbt.org), download the latest version and follow the installation instructions.

Clone LunesNode from GitHub with the command git clone https://github.com/Lunes-platform/LunesNode.git 

Open the *lunes.conf* file on LunesNode directory. At the section *wallet* set an ecryption password for you local machine and the Base58 hash for your Lunes Wallet seed words.

On a terminal run the command
`sbt "run lunes.conf"`

Your terminal will start the forging process.

## Troubleshooting
If you need to break the blockchain, just type Ctrl-C. In this case there might be a file in *data* directory named *LOCK* which will prevent the restart of the mining. Delete this file in order to start mining again. In a Windows machine you might need to log off (or restart the machine) to be able to do so.

Whenever you need to check an error at the LunesNode see the file *lunes.log* at the *log* directory. This file keeps several layers of logs, including error logs. In case you have any issues, please, contact the LunesNode team.