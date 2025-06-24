
### Requirements (Unix-like systems)

- Java 21 or newer
- ``screen`` application
- ``wget`` and ``unzip`` or ``tar``
- Minimum disk space: 1GB
- Memory: At least 512MB

### Requirements (Windows)

- Windows Server 2010 or newer; Windows XP or newer (64 Bit recommended)
- Java 21 or newer
- Minimum disk space: 1GB
- Memory: At least 1GB free

> [!WARNING]  
> Natively, Windows XP is supported. But we don't officially support such old systems. Also, Windows 10 will be supported by us until October 2027.

### Getting started
This documentation is divided into the setup steps for Linux and Windows, as the setup may vary between these systems. First, we start by installing the Caesar Backend on your Linux server.

#### Installing on Linux server

> [!TIP]
> On Linux systems, we recommend using ``wget`` to download the zip-file. Alternatively, you may use 
> ```bash
> curl -O https://somefile.zip
> ```

Please make sure you have installed every software needed. If not, run this command:
```bash
sudo apt-get update
sudo apt-get install screen wget unzip nano
```

Download the .zip-file or .tar.gz-file from GitHub:
```bash
wget https://github.com/jweinelt/caesar/releases/version.zip
```
***or***
```bash
curl -O https://github.com/jweinelt/caesar/releases/version.zip
```
Replace ``version``  with the actual version of Caesar backend, mostly the newest.
You can either download the file with ``.zip`` or ``.tar.gz``.

Now, unpack the archive. If downloaded it as a zip-file, run
```bash
unzip Caesar.zip
```
When using tar, run
```bash
tar -xvzf Caesar.tar.gz
```
When running the command ``ls`` you should see an output similar to this:
```bash
root@someserver:-$ ls
caesar-server.jar    changelog.txt    modules    start.bat    start.sh
```
As we are using a Linux system, we can safely delete the file ``start.bat``:
```bash
rm start.bat
```
Now, we have to give the ``start.sh`` file the permission to be executed:
```bash
chmod +x start.sh
```

> [!TIP]
> We highly recommend creating a dedicated user for Caesar to enhance security. First, create a new user:
> ```bash
> sudo useradd -r -M -s /usr/sbin/nologin caesar
> ```
> This command will create a new user named 'caesar'. It has no home directory and you can't login to the server using this user. Now, we need to say the > user, that the Caesar directory is theirs:
> ```bash
> sudo chown -R caesar:caesar /home/Caesar
> ```
> Replace ``/home/Caesar`` with the actual path of your installation.
> Next, go into the installation directory and execute ``chmod``:
> ```bash
> cd /home/Caesar
> chmod +x start.sh
> ```

If you are using a dedicated user for Caesar, you have to edit the file ``start.sh`` as the following:
```bash
#!/bin/bash

# Remember: when changing this file, backups are good to go :-)

# Uncomment this line to get Caesar executed by its user.
# Change 'caesar' to the user you created.
sudo -u caesar

# Set the directory for the script
cd "$(dirname "$0")"

# Log file
LOGFILE="caesar.log"

# Only start if screen session does not exist
if ! screen -list | grep -q "Caesar-Backend"; then
    echo "Starting Caesar backend..."
    screen -dmS Caesar-Backend bash -c "java -Xmx2G -Xms2G -jar caesar-server.jar --check-updates | tee -a $LOGFILE"
else
    echo "Caesar backend is already running!"
fi
```

Now, you only have to execute
```bash
./start.sh
```
There you go! Caesar is now starting.

#### Installing on Windows
> [!WARNING]
> Although Windows is often used in business environments, we highly recommend using Caesar on Linux.

First, you have to download the latest version (or the version you want to use) from [GitHub](https://github.com/JWeinelt/Caesar/releases). Save it at any location you want to run later. You have two options on Windows:
- Download the .zip-File like on Linux
- Download the setup.exe file to automatically download and extract all needed files to a directory of your liking.

If you downloaded the zip-File, extract it into the location you want Caesar to be run.

> [!NOTE]
> If you are using the self-extracting `setup.exe` file, you may need administrative permissions if you want Caesar to be run in e.g. `C:\Program Files\`.

Now, you should have the following files and folders in your selected directory:
```bash
Caesar-Server.jar
start.bat
```

Run ``start.bat`` to start your Caesar Server. It will create all further folders during setup.

### Running the setup
The setup in the Caesar application itself is quite similar between all operating systems.
You will be asked questions on how you want Caesar to be installed and with which options.

---

#### Questions for basic configuration
Question format:
```
question [x1] <-- Default value. Hit RETURN to use it.
Available Answers: x1, x2, x3 <-- All available options. If missing, there is none.
```

**Q1: Which language do you want to use?**

Here you have to enter 2 letters depending on the language you want to use. Examples:
- ``en`` for English
- ``de`` for German

> [!TIP]
> If you want a particular language to be added, please open an [issue](https://github.com/JWeinelt/Caesar/issues)

**Q2: On which host do you want Caesar to run?**

Here you have to enter an IP address which should be used by Caesar to bind.
> [!IMPORTANT]
> You should use a public IP. Addresses like ``192.168.2.33`` or `127.0.0.1` will result in clients that are not able to connect to the server.

**Q3: Which port should Caesar use?**

Enter a port the main server should start on. Default is `48000`.
Note that services like the voice server, client link and other instances will use a port which got increased by this port.
The individual ports can be changed later.

After finishing the basics, you will have to enter the settings for the database.