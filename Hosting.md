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

You may wish to access this instance directly from your machine without having to log into the Google Cloud Platform website every time. To do so, we can create a password for our user account so that we can access it from our desktop.



