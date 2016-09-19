## Guide for One Click Installation on Local Machine


These are the instructions for installing Autolab together with Tango by using [Docker](https://www.docker.com). It is the simplest and fastest way to set up the whole autolab project and play it around on your local machine. You can also check [Guide for One Click installation on Server] if you want a real-world deployment for use.


#### 0.Overview
The only 3 steps you will go through:

* Prepare a ubuntu VM
* Download the installation package
* one command Install


#### 1.Prepare a Ubuntu VM
These installation instructions are for Ubuntu. If you're on other operating system, we recommand you to set up a Ubuntu virtual machine first with [Virtual Box](http://www.ubuntu.com/download/alternative-downloads).

About the System Configuration(系统配置)

* [Ubuntu 14.04( or higher) 64bit](https://www.virtualbox.org/wiki/Downloads)
* 2GB memory + 20GB disk

To set up, [Install Ubuntu on Virtualbox](http://www.wikihow.com/Install-Ubuntu-on-VirtualBox) may help you.


##### Optional:

For better experience, we also recommand you to "insert guest addtional CD image" for your virtual machine to enable full screen. 
(If you installed Ubuntu 16+, you can skip this)

```
Devices > Insert guest additional CD image
```

Also enable clipboard share for easier copy and paste between host and VM.

```
Settings > Advanced > Shared Clipboard > Bidrectional
```

You need to restart your virtual machine to validate these optional changes.


#### 2.Download the Installation Package

Ensure your **network** inside virtual box is connected and open **terminal**:

##### 1) It is required to install Autolab on root
```
$ sudo -i
```

##### 2) Grab installation package

```
$ git clone https://github.com/autolab/autolab-oneclick.git
```

#### 3. One Command Install
##### 1) Entering autolab-project directory and start installation
```
$ cd autolab-oneclick
$ ./install -l
```

##### 2) Wait about xx minutes until you see ``Autolab Installation Finished``
To make sure the docker containers are running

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

Have fun!

#### Addition

To clean up the initial data

```
$ cd local
$ docker-compose run --rm -e RAILS_ENV=production web rake autolab:depopulate
```


To experience creating assesments and autograding them, check [Guide for test]!



