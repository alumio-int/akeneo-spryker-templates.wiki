# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Attributes"**

### Akeneo - Prepare convert category - Labels - To localizations
  * This is the transformer to convert labels data from Akeneo.
  * Akeneo giving us some labels look like this

<img width="196" alt="Screenshot 2025-01-31 at 14 25 01" src="https://github.com/user-attachments/assets/a36f48c6-924c-45c7-8e62-08b26cb42fbc" />

  * As this structure is not friendly to Spryker we need to convert them to a more workable structure, that is why we use this transformer to transform it into this instead

<img width="205" alt="Screenshot 2025-01-31 at 14 33 22" src="https://github.com/user-attachments/assets/5cacba4b-8fa8-4ba2-b652-dc8a71578722" />

### Akeneo  - Check and fetch - Attribute options
  * This transformer is to check if there any attribute options for the attribute.
  * When getting a boolean value it will try to make options base on the value you can change it in the transformer value setter

![image](https://github.com/user-attachments/assets/dd6af08c-8858-4745-9369-6768d44002f2)

### Akeneo - Fetch and convert - Attribute Options - To Alumio Base Attribute Options
  * This transformer is a custom pagination HTTP call to get attribute options.
  * It will then convert the options into Alumio base attribute options.

### Akeneo - Convert - Attribute - To Alumio Base Attribute

  * This is the transformer to convert the whole attribute data into Alumio Base data.
  * Example of the Alumio Base Attribute is looked like

![image](https://github.com/user-attachments/assets/4d0265f5-1408-4651-80f2-6ca6f567cf01)

### Akeneo - Map - Type code - To Spryker Code
  * This transformer use to map the type code in Akeneo into a Spryker one.
  * For example :
    * pim_catalog_boolean -> select
    * pim_catalog_select -> select

### Akeneo - Check - Axes - Is Super Attribute
  * This transformer checks the super attribute using storage **"Akeneo - Family Variants - Axes"** that created by the Incoming **"Akeneo - Fetch - Families"**

### Akeneo - Filter - Attribute
  * We use this transformer to filter previously created into task attributes to avoid duplication.

![image](https://github.com/user-attachments/assets/d4e71ef8-9249-47d8-99de-5f192eedcf93)

  * So, if there a need to recreate a task please remove the entity first from the storage **"Akeneo - Filter - Attributes"**.