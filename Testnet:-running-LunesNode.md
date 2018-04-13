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

Get updates with the command:

```
git pull
```

## Config and run

In the root of the project, there is a lunes.conf file, you can edit it with any text editor. The actual config is for testnet only.

### Seed

LunesNode needs a wallet for the minning process, at the first run a new wallet will be created:

```
2018-04-12 12:04:59,096 INFO  [main] io.lunes.LunesNode$ - Starting...
2018-04-12 12:05:00,739 INFO  [main] kamon.Kamon$Instance - Initializing Kamon...
2018-04-12 12:05:02,070 INFO  [ctor.default-dispatcher-3] a.event.slf4j.Slf4jLogger - Slf4jLogger started
2018-04-12 12:05:02,633 INFO  [ctor.default-dispatcher-2] a.event.slf4j.Slf4jLogger - Slf4jLogger started
2018-04-12 12:05:02,668 INFO  [main] io.lunes.LunesNode$ - Lunes v0.0.X Blockchain Id: 0
2018-04-12 12:05:23,231 INFO  [main] s.wallet.Wallet$WalletImpl - Your randomly generated seed is XXXXXXXXXXXXXXXXXXXX
2018-04-12 12:05:24,521 INFO  [main] s.wallet.Wallet$WalletImpl - Added account #1
2018-04-12 12:05:25,489 INFO  [main] io.lunes.LunesNode - ATTENTION: edit the config file and add your seed in wallet section.
```

Write the seed and edit the lunes.conf file in the section _**Wallet Settings**_ :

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

Use sbt for compile and run the project, type the path of the file lunes.conf:

```
sbt "run lunes.conf"
```
To stop, press CTRL+C

## Web API

After run a LunesNode, access the web api via your local address, port 5555:
```
   http://127.0.0.1:5555
```
