# Description 

In Alumio, go to **"Integrations → Route → Akeneo Synchronize Products to Spryker"**.

The task that was created through Incoming **"Akeneo - Fetch Storage - Product Model Alumio Base"** will then processed further by the Route **"Akeneo Synchronize Products to Spryker"** and will be send using the Outgoing **"Spryker - Send - Products"**.

The sending in the Outgoing will be processed by the transformer
1. Spryker - Set - Base Information.
2. Spryker - Fetch storage - Base Information - All IDs.
3. Spryker - Convert - Abstract product List - From Alumio base product model.
4. Spryker - Convert - Assign Base information values to Abstract and Concrete Product List.
5. Spryker - Send - Abstract products.

### Spryker - Fetch IDs for default config
  * This is the transformer to set Predefined default values, user can input any default values in here.
  * Example of the data is looked like.

![image](https://github.com/user-attachments/assets/6c32e71e-a2d1-497d-93e9-f65a9872ba54)

### Spryker - Fetch storage - Base Information - All IDs
  * This transformer fetch the ID from the default values.
  * Example of the data is looked like.

![image](https://github.com/user-attachments/assets/1324ef37-f603-4b53-a376-ce680b897b63)

### Spryker - Convert - Abstract product List - From Alumio base product model
  * The parent sort order is default with 100 at the transformer **"Spryker - Convert - Alumio Base Category - To Spryker Category"**, this transformer is designed to increase the sort order whenever more categories being added.


### Spryker - Convert - Assign Base information values to Abstract and Concrete Product List.
  * This transformer will check current Spryker categories from the Incoming **"Spryker - Fetch - Categories"** to determine either we need to create or update the category in the Spryker System.

### Spryker - Send - Abstract products
  * This transformer will save the current created or updated category to be use in future iteration of the transformer **"Spryker - Check and send - Category"**.
