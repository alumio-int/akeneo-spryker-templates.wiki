# Description
In the Incoming section of data synchronization from the Alumio schema to the Spryker system, minimal setup is required. The key configuration to adjust is the number of products processed per task.

* Navigate to Incoming and locate the  **“Akeneo - Fetch Storage - Product Model Alumio Base”** configuration.

* Open the configuration settings.

* Find the field labelled “Items in group”.

* Enter the desired number of products to be synchronized per task. Example: If you want to process 15 products per task, set the value to 15.

![image](https://github.com/user-attachments/assets/0112bf36-a14f-4908-a225-3696025582f9)

By adjusting this setting, you can control the batch size of product synchronization, optimizing performance based on your system’s needs.