# Description
This guide provides step-by-step instructions on exporting the Akeneo-Spryker Template in Alumio.

# Guide

* Log in to your Alumio dashboard.

* Navigate to **Integrations > Schedulers**.

![image](https://github.com/user-attachments/assets/4c5ad4a7-3650-4f71-8450-1d7deaab39df)

* Pick up Scheduler for export. Currently, 11 Schedulers can be exported, as displayed below.

![image](https://github.com/user-attachments/assets/6eea7918-f2c3-4eb6-8a94-184791e49c36)

* You can export single or multiple Scheduler. 

1. For a single Scheduler, navigate to one of the configurations in **Scheduler > … (Three dots on the top right) > Export.**

![image](https://github.com/user-attachments/assets/182f5f7b-c828-4e20-aaf3-732d3553c6b2)

2. To export multiple Schedulers,  mark checkbox **Scheduler > Export (top right).**

![image](https://github.com/user-attachments/assets/1c65ae27-1d29-4a97-979c-be986ec2afa5)

* A .ndjson file will be downloaded.

![image](https://github.com/user-attachments/assets/9f0e9275-ccf1-4f82-918f-ca5dab783262)

**Note: The values under "System > Environment Variable" are not included when exporting and must be entered manually. These variables are required because they are used in the HTTP (API) Client.**

* You can find the Environment Variable used in **Connections > HTTP (API) Client.**
* Here is the list of HTTP (API) Clients used.

![image](https://github.com/user-attachments/assets/dd0d0f3c-ed02-4d5c-9b97-80d4eb7cc79e)

* Here is the list of Environment Variables used,  you can create it on **System > Environment Variables.**

![image](https://github.com/user-attachments/assets/6d288c7c-8376-4fea-957e-c0aadb1c61c5)
