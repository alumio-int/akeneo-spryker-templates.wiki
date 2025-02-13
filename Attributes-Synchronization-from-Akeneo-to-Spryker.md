# Description

This section will explain how to properly sync all attributes from Akeneo into Spryker System.
The step to do this is by
1. [Fetching families from Akeneo](https://github.com/alumio-int/spryker-templates/wiki/2.2.1-Fetching-families-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Families"**.
2. [Fetching attributes from Akeneo](https://github.com/alumio-int/spryker-templates/wiki/2.2.2-Fetching-attributes-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Attributes"**.
3. [Fetching attributes from Spryker](https://github.com/alumio-int/spryker-templates/wiki/2.2.3-Fetching-attributes-from-Spryker) by running the Incoming **"Spryker - Fetch - Attributes"**.
4. [Sending attributes into Spryker](https://github.com/alumio-int/spryker-templates/wiki/2.2.4-Sending-attributes-into-Spryker) by running the Route **"Akeneo Attributes Categories to Spryker"** and the Outgoing **"Spryker - Send - Attribute"**.

You can make this at once using scheduler in [Setup automatic attributes synchronization](https://github.com/alumio-int/spryker-templates/wiki/2.2.5-Setup-automatic-attributes-synchronization).