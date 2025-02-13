# Description 

In Alumio, go to **"Integrations → Route → Akeneo Synchronize Atrributes to Spryker"**

### Spryker - Prepare Convert - Check type code for metric and change into text
  * We found out that type metric is not suitable currently in Spryker so we change it into text instead.

### Spryker - Convert - Attribute - From Alumio Base
  * This is the transformer to convert Alumio attribute data inside the task into Spryker attribute data.
  * Example of the Spryker attribute data is looked like

![image](https://github.com/user-attachments/assets/4d558917-a722-4ffd-8b41-cbf9a03eda14)

### Spryker - Filter Attribute - Filter locale name by locale
  * Spryker system need only the locale you add in the store for the synchronization to happened without error. So, this transformer is designed to only add the locale you approved with.
  * Please add or remove for locale in the first node filter.

![image](https://github.com/user-attachments/assets/e8e58689-03c5-4ae1-bb51-aea380ca8a95)

### Spryker - Prepare Send Attribute - Check localized keys translation for system and add period
  * There is a bug in Spryker that will reject payload with locale name contain the word **"System"**, this will add period **"."** after the word **"System"** to avoid the bug.

### Spryker - Check and send - Attribute
  * This transformer will check current Spryker attributes from the Incoming **"Spryker - Fetch - Attributes"** to determine either we need to create or update the attribute in the Spryker System.

### Spryker - Update storage - Attributes
  * This transformer will save the current created or updated attribute to be use in future iteration of the transformer **"Spryker - Check and send - Attribute"**.