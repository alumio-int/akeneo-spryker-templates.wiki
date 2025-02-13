# Description

This section will explain how to properly sync all attributes from Akeneo into Spryker System.
The step to do this is by
1. [Fetching families from Akeneo](https://github.com/alumio-int/spryker-templates/wiki/Fetching-families-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Families"**.
2. [Fetching attributes from Akeneo](https://github.com/alumio-int/spryker-templates/wiki/Fetching-attributes-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Attributes"**.
3. [Fetching attributes from Spryker](https://github.com/alumio-int/spryker-templates/wiki/Fetching-attributes-from-Spryker) by running the Incoming **"Spryker - Fetch - Attributes"**.
4. [Sending attributes into Spryker](https://github.com/alumio-int/spryker-templates/wiki/Sending-attributes-into-Spryker) by running the Route **"Akeneo Attributes Categories to Spryker"** and the Outgoing **"Spryker - Send - Attribute"**.

You can make this at once using scheduler in [Automatic attributes synchronization setup
](https://github.com/alumio-int/spryker-templates/wiki/Automatic-attributes-synchronization-setup).