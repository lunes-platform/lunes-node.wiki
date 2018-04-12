# Testnet: running a LunesNode

This is a guide for developers who want to run tests in our development environment.
Any problems found you can create a new issue [here](https://github.com/Lunes-platform/LunesNode/issues)

## Requirements

For to compile the project, you'll need to install:

* Java 8 (openjdk8 or oracle), how to install [here](https://www.java.com/en/download/help/download_options.xml){:target="_blank"}
* SBT (Scala Building Tool), how to install [here](https://www.scala-sbt.org/1.0/docs/Setup.html){:target="_blank"}
* GIT for clone the project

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

In the root of project there is a lunes.conf file, you can edit this with any text editor. The actual config is for testnet only.

### Seed

LunesNode need a wallet for the minning process, at first run a new wallet will be created:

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

Write the seed, edit the lunes.conf file in section _**Wallet Settings**_ 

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

Use sbt for compile and run the project, pass the path of the file lunes.conf:

```
sbt "run lunes.conf"
```
For stop press CTRL+C

## Web API

After run a local node, access the web api via address 127.0.0.1:5555.

