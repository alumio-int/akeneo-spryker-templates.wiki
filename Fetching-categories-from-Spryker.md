# Description 

In Alumio, go to **"Integrations → Incoming → Spryker - Fetch - Categories"**.

Before we send categories into Spryker system, we need to know first which categories are already exists in the Spryker System.
So, this Incoming is intended to fetch the categories data in Spryker System and save them with transformer **"Spryker - Update storage - Category full data"**.
The result of this Incoming would not be created into Task but will be saved into storage name **"Spryker - Categories - Full Data"**.

<img width="1070" alt="Screenshot 2025-01-31 at 19 24 01" src="https://github.com/user-attachments/assets/cfec28df-885a-4f9c-99b5-b3242ebbb467" />