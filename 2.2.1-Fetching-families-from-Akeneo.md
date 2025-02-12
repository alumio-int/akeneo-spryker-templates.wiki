# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Families"**

This incoming is created to get family axes in Akeneo to determine a super attribute in Spryker.
The family axes exists in the family variants but Akeneo require code in the end point that is why we fetch the family first to get the code.

### Akeneo - Fetch and update storage - Family Variants - Axes

  * This transformer is a custom pagination HTTP call to get family variants.
  * It will then be save the family axes in the storage **"Akeneo - Family Variants - Axes"**.
