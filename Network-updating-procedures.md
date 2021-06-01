1. Download the LunesNode version 0.1.2 jar package for [Tag 0.1.2](https://github.com/Lunes-platform/LunesNode/releases).

2. Open a terminal to your server and copy the downloaded jar to your home folder. Rename it to `lunesnode-latest.jar`

3. Stop current Lunes service by typing `sudo service lunesnode BlockchainUpdaterImpl`.

4. Rename the current lunesnode jar by typing `sudo mv /opt/lunesnode/lunesnode-latest.jar /opt/lunesnode/lunesnode-0.0.7.jar`.

5. Move the downloaded jar by typing `sudo mv lunesnode-latest.jar /opt/lunesnode`.

6. Edit your lunes.conf configuration file by typing `sudo nano /etc/lunesnode/lunes.conf`.

7. Search for the line containing the config `known-peers`. The line contains a sequence of IP addresses followed by port 7770. **Before the actual updating period, the new IP addressed will be released for public update**.

8. After updating the IP addressed, type Ctrl-X to exit the editor. You will be prompted to save the file. Type Y for Yes. And Enter on the filename confirmation.

9. Start the lunesnode service by typing `sudo service lunesnode start`.

10. Check the server status by typing `sudo service lunesnode status`.