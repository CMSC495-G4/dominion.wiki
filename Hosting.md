# Google Cloud Platform (GCP)

## Getting Started

GCP's free tier includes a f1-micro instance, which can be used to host the dominion web application or other personal projects. Here are the [details](https://cloud.google.com/free/):

* 1 f1-micro instance per month (US regions only - Excluding Northern Virginia)
* 30 GB of Standard persistent disk storage per month.
* 5 GB of snapshot storage per month.
* 1 GB egress from North America to other destinations per month (excluding Australia and China).

To set up an instance, log into the Google Cloud Console (https://console.cloud.google.com) and create a new project. Then, go to the [compute engine->vm instances](https://console.cloud.google.com/compute/instances) page and create an instance.

On the instance creation page, you can enter the following details

| Field               | Suggested Value                                        |
| ------------------- | ------------------------------------------------------ |
| Name                | A unique identifier                                    |
| Zone                | Anywhere nearby, except for us-east-4 (Northern VA)    |
| Machine Type        | micro (1 shared vCPU)                                  |
| Boot Disk           | 30 GB standard persistent disk, Debian GNU/Linux 9 (click on **Change** to increase disk size) |
| Service Account     | No changes necessary |
| Allow HTTP traffic  | Yes |
| Allow HTTPS traffic | Yes |

After your instance is created, it will be booted (which takes around 30 seconds) and you will be given the option to connect to it via SSH via browser.

## Next Steps

You may wish to access this instance directly from your machine without having to log into the Google Cloud Platform website every time. To do so, we can create a password for our user account. 

1. Connect to your instance using SSH via the google cloud web interface
2. When connected, make a note of your username
3. Use the `passwd` tool to change the password for your account
4. After changing your password, you may log out from your ssh session
5. Next, you must determine the external ip address for your instance, which will be used to connect to it. On the instances page, click on your instance and scroll down until you see the **Network interfaces** section. Your external ip address should be shown in the table. 
6. Finally, we are ready to connect to our instance. If you do not have an ssh client installed, now would be a good time to install [git-scm](https://git-scm.com/) which comes with an essential set of command line tools.
7. In your command line, enter: **ssh _your_username_@_hostname_** where the hostname is the external ip address for your instance.
8. If everything went well, you will be prompted to enter your password and log in.


## Installing Dependencies
Dominion uses the Docker container engine, which is used to provide a portable deployment environment for the application. In order to run dominion, all we need to do is [install docker](https://docs.docker.com/install/linux/docker-ce/debian/) and run the [start script](https://github.com/CMSC495-G4/dominion/blob/master/deploy/run.sh). This script will build the application image and start it as a container.