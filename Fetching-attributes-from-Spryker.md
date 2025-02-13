# Description

In Alumio, go to **"Integrations → Incoming → Spryker - Fetch - Attributes"**

Before we send attributes into Spryker system, we need to know first which attributes are already exists in the Spryker system. So, this Incoming is intended to fetch the Categories data in Spryker System and save them with transformer **"Spryker - Update storage - Attributes"**. The result of this Incoming would not be created into Task but will be saved into storage name **"Spryker - Attributes"**.

![image](https://github.com/user-attachments/assets/a1fcac13-c529-4379-8738-bf880b197708)