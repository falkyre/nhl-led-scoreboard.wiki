# Step 1 - Raspberry Pi OS Lite

To be sure that you have the best performance possible, this project requires Raspberry Pi OS Lite.

This software has been tested on both 32 and 64 bit raspi OS Trixie and will also work on the Legacy 32 bit lite (bookworm)

This version does not have a GUI which allows the Pi to dedicate as much resource as possible to the scoreboard.

Follow these instructions to install Raspberry Pi OS Lite on your Raspberry Pi and once you are up and running comeback to

this page.  

>[!NOTE]
> The guide below is the official Raspberry Pi docuemnets and it uses the Raspberry Pi Imager for easy first boot setup.  This is the recommended way to get your Pi up and running to start.  This WILL NOT work on DietPi.

[RaspiOS Lite Installation](https://www.raspberrypi.com/documentation/computers/getting-started.html)

You will want to follow this section specifically for using the [Raspberry Pi Imager](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system)

>[!NOTE]
> In previous versions of the Raspberry Pi OS, the default user is named **pi**. This is no longer the case.  You choose your user name.  Anywhere in the following documentation, {username} references the username you created on OS setup.


# Step 2 - Time Zones
Before you start installing anything, make sure your raspberry pi is set to your local time zone. Usually, you do so when you install Raspian, but if you think you skipped that part, you can change it by running sudo raspi-config

# Step 3 - Installing Git
You will need to install Git on your raspberry pi in order to download the software. To do so, run this command.

`sudo apt install git`

# Step 4 - Installing the NHL scoreboard software

### Note about python
Everything python related is now installed in a virtual environment that is located in the /home/<username>/nhl-led-scoreboard/venv directory.  The bashrc script contains code that will auto activate the venv and deactivate upon entering and leaving the /home/{username}/nhl-led-scoreboard directory.  The purpose behind this is to keep the OS install as clean as possible and the Python 3.11 in Bookworm will not let you install over system installed packages.  In order to run the code from the command line using sudo, the python command **`must`** now reference the virtual environment installation and not the globally installed one.  Everything is handled when the install.sh image is run but if you are asked to run the code via command line for troubleshooting issues, see below.

**Run with the venv**
> `sudo /home/{username}/nhlsb-venv/bin/python3 ./src/main.py [command line options]`

Also, when you change to the nhl-led-scoreboard directory, your virtual environment will automatically be activate (and deactivated when you leave it).  You can tell your virtual environment is active by your shell prompt.  This is what it looks like:.

> `(nhlsb-venv){username}@scoreboard: ~/nhl-led-scoreboard (main)$`

The front part of your prompt shows the name of the virtual environment.  The part after the nhl-led-scoreboard shows the git branch.

>[!IMPORTANT]
>If you need to activate your venv for whatever reason, the command is:
>`source /home/{user name}/nhlsb-venv/bin/activate` and `deactivate` will deactivate it

This installation process might take some time because it will install all the dependencies.

```
git clone --depth 1 --recursive https://github.com/falkyre/nhl-led-scoreboard.git

cd nhl-led-scoreboard/
chmod +x scripts/install.sh
./scripts/install.sh
```
>[!IMPORTANT]
> The install.sh script has a check to see if you are running on the proper architecture first.  If you are on a supported architecture (raspberry pi zero 2w to raspberry pi4), then the script will continue.
> The install.sh script has checks after each major section (OS package install, python package installs and rgb matrix install) that will catch if there are any errors.  Typically, rerunning the install.sh can fix these as the errors might be due to slow internet or a dying SD card.  Pay attention to the output of the script.

## Important Step after successful installation.

### REBOOT 
Before you do anything/try else, a reboot is needed to get the Raspberry Pi into optimal operating order for the scoreboard software.

## Important after you reboot

Try to run the samples for the rgb-led-matrix first.  The commands below will give an idea how to run the samples.  Note the options for the rgb-led-matrix (--led*) can be different from what LED panel you may have.  This is where you need to experiment with the options to get them right.

```
rpi@nhl-led-scoreboard-office:~ $ cd nhl-led-scoreboard/
(nhlsb-venv) rpi@nhl-led-scoreboard-office:~/nhl-led-scoreboard $ which python
/home/rpi/nhlsb-venv/bin/python
(nhlsb-venv) rpi@nhl-led-scoreboard-office:~/nhl-led-scoreboard $ cd submodules/matrix/bindings/python/samples/
(nhlsb-venv) rpi@nhl-led-scoreboard-office:~/nhl-led-scoreboard/submodules/matrix/bindings/python/samples $ sudo env "PATH=$PATH" python runtext.py --led-gpio-mapping=adafruit-hat-pwm --led-brightness=60 --led-slowdown-gpio=3 --led-rgb-sequence=rgb --led-rows=64 --led-cols=128 --led-pwm-bits=10
Press CTRL-C to stop sample
```
If it's a first install of the software, there is no config.json only a config.json.sample. This is normal. You need to configure your scoreboard. Follow the steps in the [Configuration](https://github.com/riffnshred/nhl-led-scoreboard/wiki/Step-by-step-guide.#configuration) section of this documentation.

### Updating your software.
>[!NOTE]
> Read the new release notes as sometimes the release may have it's own instructions for doing an update.  If there are no instructions, use the below.
> The install.sh has an upgrade option, you will be able to use that to do your upgrade.  It does the stuff below for you (and some more).  
```
git reset --hard
git checkout main
git pull
chmod +x scripts/install.sh
./scripts/install.sh
```


If you face any issue after updating, rerun the install and it should fix it. otherwise check the issue section to see if a solution as been found for your problem. If not open an issue and I'll find a solution.

### Removing/uninstalling the software
Sometimes, the only way to fix the issues after an update is to delete and reinstall. From the home folder (where the nhl-led-scoreboard is installed to) ,run these commands

```
cd $HOME
sudo rm -R nhl-led-scoreboard
sudo rm -rf nhlsb-venv
```

Then run the installation commands above.

# Step 5 - Configuring your scoreboard.

There are 2 ways to configure your board:

## Using the nhl_setup app (recommended)
>[!NOTE] 
>This **ONLY** creates or updates the `config.json` that the scoreboard needs.  It doesn't produce any type of out to the LED Matrix.

From the root of the nhl-led-scoreboard, run this command: ./nhl_setup. Please take a look at the documentation here: [nhl_setup/README.md](https://github.com/falkyre/nhl-setup/blob/main/README.md)


## Configuring manually
If you have no issue working with json files in a prompt, you can still configure manually.

FIRST, you will need to make a copy of the config.json.sample and rename it config.json. Then open it and modify the options.

If it's a first install of the software, there is no config.json only a config.json.sample. This is normal. You need to configure your scoreboard. Fallow the steps in the [Configuration](https://github.com/riffnshred/nhl-led-scoreboard/wiki/Step-by-step-guide.#configuration) section of this documentation.

# Step 6 - Testing and Optimization


If you have been using a Led matrix on a raspberry pi before and know how to run it properly skip this part.

If you just bought your Led matrix and want to run this software right away, first thank you. Second, don't get too excited just yet.

Depending on your setup, you will need to configure the scoreboard using specific command flags when you run it.

The install.sh script takes care of the OS specific tweaks that are suggested by the owner of the rgb-led-matrix library.  He has them listed in his [Troubleshooting Section](https://github.com/hzeller/rpi-rgb-led-matrix?tab=readme-ov-file#troubleshooting) if you want to look.

Now let's show something on the screen. Get to the matrix submodule and run some samples.


```
cd $HOME
source $HOME/nhlsb-venv/bin/activate
cd nhl-led-scoreboard/submodules/matrix/bindings/python/samples
sudo $HOME/nhlsb-venv/bin/python3 runtext.py --led-rows=32 --led-cols=64 --led-gpio-mapping=adafruit-hat --led-brightness=60
```
>[!NOTE]
>If you've done the anti-flickering mod, use this flag instead --led-gpio-mapping=adafruit-hat-pwm

You should see "Hello World" scroll on screen.

Reference the [rpi-rgb-led-matrix library](https://github.com/hzeller/rpi-rgb-led-matrix/). Check out the section that uses the python bindings and run some of their examples on your screen. For sure you will face some issues at first, but don't worry, more than likely there's a solution you can find in their troubleshooting section.

Once you found out how to make it run smoothly, come back here and do what's next.

Flags
This is a list of Flags you can use to optimize your screen's performance. For more details check out the [rpi-rgb-led-matrix library](https://github.com/hzeller/rpi-rgb-led-matrix/).

--led-rows Display rows. 16 for 16x32, 32 for 32x32 and 64x32. (Default: 32)

--led-cols Panel columns. Typically 32 or 64. (Default: 32)

--led-chain Daisy-chained boards. (Default: 1)

--led-parallel For Plus-models or RPi2: parallel chains. 1..3. (Default: 1)

--led-pwm-bits Bits used for PWM. Range 1..11. (Default: 11)

--led-brightness Sets brightness level. Range: 1..100. (Default: 100)

--led-gpio-mapping Hardware Mapping: regular, adafruit-hat, adafruit-hat-pwm

--led-scan-mode Progressive or interlaced scan. 0 = Progressive, 1 = Interlaced. (Default: 1)

--led-pwm-lsb-nanosecond Base time-unit for the on-time in the lowest significant bit in nanoseconds. (Default: 130)

--led-show-refresh Shows the current refresh rate of the LED panel.

--led-limit-refresh Limit the refresh rate of the LED panel to a maximum number.

--led-slowdown-gpio Slow down writing to GPIO. Range: 0..4. (Default: 1)

--led-no-hardware-pulse Don't use hardware pin-pulse generation.

--led-rgb-sequence Switch if your matrix has led colors swapped. (Default: RGB)

--led-pixel-mapper Apply pixel mappers. e.g Rotate:90, U-mapper

--led-row-addr-type 0 = default; 1 = AB-addressed panels. (Default: 0)

--led-multiplexing Multiplexing type: 0 = direct; 1 = strip; 2 = checker; 3 = spiral; 4 = Z-strip; 5 = ZnMirrorZStripe; 6 = coreman; 7 = Kaler2Scan; 8 = ZStripeUneven. (Default: 0)

Best Performance
Using either a raspberry Zero, 3B+, 3A+ and 4B with an Adafruit HAT or Bonnet, here's what I did to run my board properly.

Do the hardware mod found in the [Improving flicker section](https://github.com/hzeller/rpi-rgb-led-matrix#improving-flicker).

Disable the onboard sound (install.sh does this for you). You can find how to do it from the [Troubleshooting sections](https://github.com/hzeller/rpi-rgb-led-matrix#troubleshooting)

From the same section, run the command that removes the Bluetooth firmware, Unless you use any Bluetooth device with your Pi.

Finally, these are the flag I use. (ONLY USE THESE FLAGS IF YOU'VE DONE THE HARDWARE ANTI-FLICKERING

MOD. If not, replace the first flag with --led-gpio-mapping=adafruit-hat).


--led-gpio-mapping=adafruit-hat-pwm --led-brightness=60 --led-slowdown-gpio=2

Once you are done optimizing your setup and configuring the software, you are ready to go.

Start by running your board and see if it runs properly. If you use the typical Pi 3b+ and HAT/Bonnet setup, here's the command I use.

If you've done the anti-flickering mod, change the --led-gpio-mapping=adafruit-hat for --led-gpio-mapping=adafruit-hat-pwm

Make sure you are in your home directory:  `cd $HOME`
`sudo $HOME/nhlsb-venv/bin/python3 src/main.py --led-gpio-mapping=adafruit-hat --led-brightness=60 --led-slowdown-gpio=2`

# Step 7 - NOW TO RUN IT

Once you know it runs well, turn off your command prompt. SURPRISE !!! the screen stop! That's because the SSH connection is interrupted and so the python script stopped.

There are multiple ways to run the Scoreboard on it's own.  This is the method that I suggest and the one used on the image.

## Supervisor

Supervisor is a Process Control System. Once installed and configured it will run the scoreboard for you and restart it in case of a crash. What's even better is that you can also control the board from your phone !!!!

To install Supervisor, run this installation command in your terminal.

`sudo apt-get install supervisor`

Once the process done, open the supervisor config file,

sudo nano /etc/supervisor/supervisord.conf
and add those two lines at the bottom of the file.

[inet_http_server]
port=*:9001
Close and save the file.

Press Control-x
Press y
Press [enter]
Now lets create a new file called scoreboard.conf into the conf.d directory of supervisor, by running this command,

sudo nano /etc/supervisor/conf.d/scoreboard.conf
In this new file copy and past these line.

[program:scoreboard]
command=[SCOREBOARD COMMAND]
directory=[LOCATION OF THE SCOREBOARD DIRECTORY]
autostart=true
autorestart=true


Then fill in the missing information. For the command, insert the command that worked for you when you tested the scoreboard, but without the sudo as supervisor runs as the root user. 

Here's an example from one of my boards.

```
[program:scoreboard]
command=/home/falkyre/nhlsb-venv/bin/python3 ./src/main.py  --led-rows=64 --led-cols=128 --led-slowdown-gpio=4 --led-brightness=40 --led-row-addr-type=3 --led-pwm-lsb-nanoseconds=300 --led-panel-type=FM6126A
directory=/media/falkyre/SSD/source/nhl-led-scoreboard
autostart=true
autorestart=true
```

Now, reboot the raspberry pi. It should run the scoreboard automatically. Open a browser and enter the ip address of your raspberry pi in the address bar following of :9001. It should look similar to this `http://192.168.2.19:9001`. You will see the supervisor dashboard with the scoreboard process running. If you see the dashboard but no process, reboot the pi and refresh the page.

You should be up and running now. From the supervison dashboard, you can control the process of the scoreboard (e.g start, restart, stop).

To troubleshoot the scoreboard using supervisor, you can click on the name of the process to see the latest log of the scoreboard. This is really useful to know what the scoreboard is doing in case of a problem.

# Reference GitHub Repositories
1. https://github.com/hzeller/rpi-rgb-led-matrix
2. https://github.com/riffnshred/nhl-led-scoreboard
3. https://github.com/riffnshred/nhl-led-scoreboard/wiki
