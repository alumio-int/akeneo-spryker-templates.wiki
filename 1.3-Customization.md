# Description
This section explains how to customize the Akeneo-Spryker Template.

# Customization

### Customizing Categories Synchronization from Akeneo to Spryker - Set store

* Navigate to **"Transformer → Spryker - Convert - Alumio Base Category - To Spryker Category"**.

* Find the first value setter and change the array according to your need.

* Save the transformer.

![image](https://github.com/user-attachments/assets/992ef267-dba8-4c36-a2be-2cc33289983b)

### Customizing Categories Synchronization from Akeneo to Spryker - Set locale

* Navigate to **"Transformer → Spryker - Filter Category - Filter localized attributes by locale"**.

* Please add or remove locale in the first node filter.

* Save the transformer.

![image](https://github.com/user-attachments/assets/7dc1c6f0-0a72-4a05-ac5e-872d75335e24)

### Customizing Attributes Synchronization from Akeneo to Spryker - Set boolean attribute

* Navigate to **"Transformer → Akeneo - Check and fetch - Attribute options"**.

* Find the first value setter and change the object of boolean according to your need.

* Save the transformer.

![image](https://github.com/user-attachments/assets/dd6af08c-8858-4745-9369-6768d44002f2)

### Customizing Attributes Synchronization from Akeneo to Spryker - Set locale

* Navigate to **"Transformer →  Spryker - Filter Attribute - Filter locale name by locale"**.

* Please add or remove locale in the first Node Filter.

* Save the transformer.

![image](https://github.com/user-attachments/assets/e8e58689-03c5-4ae1-bb51-aea380ca8a95)

### Customizing Akeneo Synchronize Products to Spryker - Set channel code

* Navigate to **"Transformer →  Akeneo - Prepare Convert - Localizations filter for Spryker"**.

* Please add or remove channel code in the first Node Filter.

* Save the transformer.

<img width="1067" alt="Screenshot 2025-02-07 at 15 10 00" src="https://github.com/user-attachments/assets/4017071c-370c-40c5-bb50-b2e12d64f044" />

**Customizing Akeneo Synchronize Products to Spryker - Set Default Information**

* Navigate to **Transformer → Spryker - Set default information.**

* Go to the “Overview” tab to see what kind of information you can set.

![image](https://github.com/user-attachments/assets/4d2b9178-2db6-4df6-a1f8-1d557d9d5f87)

* Go to each data transformer and make necessary adjustments.

* Save the transformer.

 
**Customizing Akeneo Synchronize Products to Spryker - Set How many Products per task**

* Navigate to **Incoming → Akeneo - Fetch Storage - Product Model Alumio Base.**

* Go to the subscriber section.

![image](https://github.com/user-attachments/assets/641643bb-8c07-4861-8e3f-c7e65a798e68)

* Adjust the value for the “Item in group” field, for example, if you set 15 then it’ll be 15 products per task.

* Save the incoming configuration.

