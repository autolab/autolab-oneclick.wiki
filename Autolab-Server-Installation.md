## Guide for Autolab Server Installation

These are the instructions for deploying Autolab together with Tango by using [Docker](https://www.docker.com). It is the simplest and fastest way to deploy the whole autolab project on a server for real-world use. 

You can also check [Guide for One Click Installation on Local Machine] if you just want to play Autolab around for trail.

#### 0. Overview

This guide comes up with 4 parts in total:

1. Provision a server
2. Download the installation package
3. Configurations
4. One command install


#### 1. Provision a Server
##### Server:
If you don't already have a server, we recommend a VPS (virtual private server). 

There are plenty of VPS providers online. If you're looking for a recommendation, Digital Ocean is probably the most popular VPS provider right now.

And if you sign up with this [referral link](https://www.digitalocean.com/?refcode=79a9a15d963c), you can get enough credit to set up and try out Autolab for a month for free.

Here are some things you may need for preparing the server:

* [Set up your server](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04)

* [Connect to your server](https://www.digitalocean.com/community/tutorials/how-to-connect-to-your-droplet-with-ssh)

##### Domain name:
(A domain name is both required by SSL and email service.)

In your DNS provider:

* Add www and @ records pointing to the ip address of your server.
* Add DKIM and SFF records by creating TXT records after you finish the email service part.

##### SSL
You can run Autolab with or without HTTPS encryption. We strongly recommend you run it with HTTPS.

Here are a few options to get the SSL certificate and key:

1. Go through your school
    
    Many universities have a program whereby they'll grant SSL certificates to students for free. Some of these programs require you to be using a school-related domain name, but some don't. You should be able to find out more information from your school's IT department.

2. Use paid service: SSLmate

	You can follow this [simple guide](https://sslmate.com/help/getting_started) to get your paid SSL with [SSLMate](https://sslmate.com/) in the simplest way.
	
	

##### Email Service

The Rails app (Autolab) uses email for various features, include sending out user confirmation emails and instructor-to-student bulk emails. Here we pick Mandrill for demonstration:

Mandrill became a paid MailChimp add-on recently, you may have to register a Mailchimp account and go to your account panel to check out "Transactionl" tag then you will find the mandrill service.

In Mandrill:

- Go to the settings page and create a new API key
- From the Mandrill Domains settings page, add your domain 
- Configure the DKIM and SFF settings by creating TXT records with your DNS provider.(They link to some instructions for how to do this, but the process will differ depending on which DNS provider you are using. Try google!)



#### 2.Download the Installation Package
##### 1) It is required to install Autolab on root
```
$ sudo -i
```

##### 2) Grab the installation package
```
$ git clone https://github.com/autolab/autolab-oneclick.git
```

#### 3. Configurations:

Enter the configs directory for Autolab project on server:

```
$ cd autolab-project/server/configs
```

##### 1）Configure Devise Authentication: ``devise.rb``

Generate a new secret key update the value of ``config.secret_key`` with it:

```
$ python -c "import random; print hex(random.getrandbits(512))[2:-1]"
```

Change the hostname to ``your domain name`` in the email address under ``config.mailer_sender``

##### 2) HTTPS

Copy your SSL certificate and key file into ``server/ssl`` folder.

##### 3)Configure Nginx: ``nginx.conf``
Update the ``server_name`` with your domain name of the server.

Update the ``ssl_certificate`` and ``ssl_certificate_key`` with the name identical to the filenames in the ``server/ssl`` folder.

##### 4)Configure Email with Mandrill: ``production.rb``

[Placeholder]

Update the address, port, user_name, password and domain with your email service informations.

For Mandrill, go to "SMTP & API Info" to see the informations.



#### 4. One command install
##### 1) Back to autolab-project directory and start installation
```
$ cd autolab-oneclick
$ ./install -s
```

##### 2) Wait about xx minutes until you see ``Autolab Installation Finished``
To make sure the docker containers are running

```
$ docker ps
```
and you will see some information like this: there are three running containers at the backgroud

[PLACEHOLDER]

Now the Autolab is successfully installed and running on your virtual machine.
Open your browser and visit ``https://yourdomainname``, you will see the landing page of Autolab.


We have populated some dummy data for you to play around Autolab as an instructor.

```
email: admin@foo.bar
password: adminfoobar
```

#### Addition

To clean up the initial data

```
$ cd local
$ docker-compose run --rm -e RAILS_ENV=production web rake autolab:depopulate
```


To experience creating assesments and autograding them, check [Guide for test]!






