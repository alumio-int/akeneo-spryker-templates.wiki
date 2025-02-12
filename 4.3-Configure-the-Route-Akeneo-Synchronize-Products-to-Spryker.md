# Description

In the Route section of data synchronization from the Alumio schema to the Spryker system, minimal setup is required. The main configuration involves setting the number of parallel jobs that will run simultaneously.

* Navigate to Routes and locate the configuration **“Akeneo Synchronize Products to Spryker”** configuration.

* Open the configuration settings.

* Enable the “Enable parallel execution” checkbox.

* Locate the “Maximum parallel executions” field and set the value based on the number of parallel jobs you want to run.

![image](https://github.com/user-attachments/assets/e72940d2-7c48-4c5d-901a-473abf2e19de)

**Important: Ensure that this value does not exceed the maximum number of data engines available in your environment.**