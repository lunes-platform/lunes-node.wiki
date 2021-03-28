# Testnet: running LunesNode

This is a guide for developers who want to run tests in our development environment. 

Any problems found you can create a new issue [here](https://github.com/Lunes-platform/LunesNode/issues)

## Requirements

To compile the project, you'll need to install:

* Java 8 (openjdk8 or oracle), how to install [here](https://www.java.com/en/download/help/download_options.xml)
* SBT (Scala Building Tool), how to install [here](https://www.scala-sbt.org/1.0/docs/Setup.html)
* GIT to clone the project

## Download and updates

Clone the repository using git:

```
git clone https://github.com/Lunes-platform/LunesNode.git
```

Checkout to the **test** branch:
```
git checkout test
```

Get updates with the command:

```
git pull
```

## Config and run

In the install_node project, there is an example for a [**lunes.conf** file](https://github.com/Lunes-platform/install_node/blob/master/resources/lunes-testnet.conf), you can edit it with any text editor. This config is for testnet only.

### Seed

LunesNode needs a wallet for the minning process, at the first run a new wallet will be created:

```
 INFO  [main] io.lunes.LunesNode$ - Starting...
 INFO  [main] kamon.Kamon$Instance - Initializing Kamon...
 INFO  [ctor.default-dispatcher-3] a.event.slf4j.Slf4jLogger - Slf4jLogger started
 INFO  [ctor.default-dispatcher-2] a.event.slf4j.Slf4jLogger - Slf4jLogger started
 INFO  [main] io.lunes.LunesNode$ - Lunes v0.0.X Blockchain Id: 0
 INFO  [main] s.wallet.Wallet$WalletImpl - Your randomly generated seed is XXXXXXXXXXXXXXXXXXXX
 INFO  [main] s.wallet.Wallet$WalletImpl - Added account #1
 INFO  [main] io.lunes.LunesNode - ATTENTION: edit the config file and add your seed in wallet section.
```

Write the seed Base58 string relative to your seeds. If don't have seeds generate one with the assistance of the [Wallet Project](https://github.com/Lunes-platform/WalletGenerator). Download the [latest release](https://github.com/Lunes-platform/WalletGenerator/releases/download/0.0.1/walletgenerator.jar) and run the following command:
 and edit the lunes.conf file in the section _**Wallet Settings**_ :

```
java -jar walletgenerator.jar
```

After getting your seeds on the screen given by the Wallet, edit the lunes.conf file in the section _**Wallet Settings**_ :

```
  # Wallet settings
  wallet {
    # Password to protect wallet file
    password = "SetALongAndComplexPassword!"

    # Wallet seed as BASE58 string
    seed = "XXXXXXXXXXXXXXXXXXXX"
  }
```

### Run the LunesNode

Use sbt to run the project and type the path of the file lunes.conf:

```
sbt "run lunes.conf"
```
To stop, press CTRL+C

## Web API

While running a LunesNode, access the web api by your local address, port 5555:
```
   http://127.0.0.1:5555
```

##

