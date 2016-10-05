## Local Installation Guide


These are the instructions for installing Autolab together with Tango by using [Docker](https://www.docker.com). It is the simplest and fastest way to set up the whole Autolab project and experiment with it on an Ubuntu machine. You can also check [Guide for One Click installation on Server](https://github.com/autolab/autolab-oneclick/wiki/Autolab-Server-Installation) if you want a real-world deployment for use.


### Overview
The only 3 steps you will go through:

* Prepare a ubuntu VM
* Download the installation package
* One command Install


### 1. Prepare an Ubuntu VM
These installation instructions are for Ubuntu. If you're on other operating system, we recommend you set up an Ubuntu virtual machine first with [Virtual Box](http://www.ubuntu.com/download/alternative-downloads).

About the System Configuration:

* [Ubuntu 14.04( or higher) 64bit](https://www.virtualbox.org/wiki/Downloads)
* 2GB memory + 20GB disk

To set up, [Install Ubuntu on Virtualbox](http://www.wikihow.com/Install-Ubuntu-on-VirtualBox) may help you.


##### Optional:

For better experience, we also recommend you to "insert guest additional CD image" for your virtual machine to enable full screen. 
(If you installed Ubuntu 16+, you can skip this)

```
Devices > Insert guest additional CD image
```

Also enable clipboard share for easier copy and paste between host and VM.

```
Settings > Advanced > Shared Clipboard > Bidrectional
```

You need to restart your virtual machine to validate these optional changes.


### 2. Download the Installation Package

Ensure your **network** inside virtual box is connected and open **terminal**:

Root is required to install Autolab

```
$ sudo -i
```

Clone repo

```
$ git clone https://github.com/autolab/autolab-oneclick.git; cd autolab-oneclick
```

### 3. Installation
Run the following in the autolab-oneclick folder
```
$ ./install -l
```
This will take a few minutes. Wait until you see ``Autolab Installation Finished`` to make sure the docker containers are running

```
$ docker ps
```
and you will see some information like this: there are three running containers at the backgroud

![image](1.pic.jpg =600x)



Now the Autolab is successfully installed and running on your virtual machine.
Open your browser and visit ``localhost``, you will see the landing page of Autolab.


We have populated some dummy data for you to play around Autolab as an instructor.

```
email: admin@foo.bar
password: adminfoobar
```

Have Fun!

#### Addition

To clean up the initial data

```
$ cd local
$ docker-compose run --rm -e RAILS_ENV=production web rake autolab:depopulate
```


To experience creating assessments and autograding them, check [Guide for test]!



