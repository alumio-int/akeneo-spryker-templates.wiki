## Description
This section will explain how to properly sync all categories from Akeneo into Spryker System.
The step to do this is by
1. Fetching families from Akeneo by running the Incoming Akeneo - Fetch - Families
2. Fetching attributes from Akeneo by running the Incoming Akeneo - Fetch - Attributes
3. Fetching attributes from Spryker by running the Incoming Spryker - Fetch - Attributes
4. Sending attributes into Spryker by running the Route Akeneo Attributes Categories to Spryker and the Outgoing Spryker - Send - Attribute

## Fetching families from Akeneo 
### Akeneo - Prepare convert category - Labels - To localizations
## Fetching attributes from Akeneo
## Fetching attributes from Spryker
## Sending attributes into Spryker
## Setup automatic attributes synchronization
- In Alumio, go to "Integrations → Schedulers → Akeneo - Fetch and check Attributes";
- Set a schedule expression and enable the configuration;
- In Alumio, go to "Integrations → Schedulers → Spryker - Send Attributes";
- Set a schedule expression and enable the configuration.
