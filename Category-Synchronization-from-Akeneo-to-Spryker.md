## Description
Before we do products synchronization we need make sure we already have all the categories in Spryker system. 
The step to do this is by
1. Fetching categories from using the Incoming Akeneo - Fetch - Categories
2. Fetching categories from Spryker using the Incoming Spryker - Fetch - Categories
3. Sending category into Spryker using the Route Akeneo Synchronize Categories to Spryker and the Outgoing Spryker - Send - Category

## Fetching categories from Akeneo
We use an Incoming Akeneo - Fetch - Categories to get data from Akeneo Server this will create a task inside Alumio with data structured as Alumio Base Categories.
![image](https://github.com/user-attachments/assets/903da805-80db-4507-a1ba-537c5efb5a77)
### Convert categories data from Akeneo
## Fetching categories from Spryker
## Sending categories to Spryker
## Setup automatic categories synchronization
- In Alumio, go to "Integrations → Schedulers → Akeneo - Fetch Categories";
![image](https://github.com/user-attachments/assets/f1e35433-6590-4cfd-a02b-e8cb6574931a)
- Set a schedule expression and enable the configuration;
- In Alumio, go to "Integrations → Schedulers → Spryker - Send Categories";
![image](https://github.com/user-attachments/assets/3fd20565-b619-413e-bf09-254b058aa4d9)
- Set a schedule expression and enable the configuration.
