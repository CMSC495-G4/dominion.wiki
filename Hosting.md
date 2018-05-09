# Google Cloud Platform (GCP)

## Getting Started

GCP's free tier includes a f1-micro instance, which can be used to host the dominion web application or other personal projects. Here are the [details](https://cloud.google.com/free/):

* 1 f1-micro instance per month (US regions only - Excluding Northern Virginia)
* 30 GB of Standard persistent disk storage per month.
* 5 GB of snapshot storage per month.
* 1 GB egress from North America to other destinations per month (excluding Australia and China).

To set up an instance, log into the Google Cloud Console (https://console.cloud.google.com) and create a new project. Next, we will want to navigate to the [compute engine->vm instances section](https://console.cloud.google.com/compute/instances) and create an instance.

Next, you will have to enter the details for your instance. Be sure to select the micro instance in Machine Types, and use to use a Linux-based operating system (Debian 9/Stretch is a good choice). We will also want to enable http and https traffic. Finally, remember to select an appropriate disk size (30 GB). 

After your instance is created, it will be booted (takes around 30 seconds) and you will be given the option to connect to it via SSH (via browser).

## Next Steps
