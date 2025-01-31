## Description
Before we do products synchronization we need make sure we already have all the categories in Spryker system. 
The step to do this is by
1. Fetching categories from using the Incoming Akeneo - Fetch - Categories
2. Fetching categories from Spryker using the Incoming Spryker - Fetch - Categories
3. Sending category into Spryker using the Route Akeneo Synchronize Categories to Spryker and the Outgoing Spryker - Send - Category

## Fetching categories from Akeneo
We use an Incoming Akeneo - Fetch - Categories to get data from Akeneo Server this will create a task inside Alumio with data structured as Alumio Base Categories.
![image](https://github.com/user-attachments/assets/903da805-80db-4507-a1ba-537c5efb5a77)
### Akeneo - Prepare convert category - Labels - To localizations

  * Akeneo giving us some labels look like this<br/>
<img width="196" alt="Screenshot 2025-01-31 at 14 25 01" src="https://github.com/user-attachments/assets/a36f48c6-924c-45c7-8e62-08b26cb42fbc" />

  * As this structure is not friendly to Spryker we need to convert them to a more workable structure, that is why we use this transformer to transform it into this instead<br/>
<img width="205" alt="Screenshot 2025-01-31 at 14 33 22" src="https://github.com/user-attachments/assets/5cacba4b-8fa8-4ba2-b652-dc8a71578722" />

## Fetching categories from Spryker
## Sending categories to Spryker
## Setup automatic categories synchronization
- In Alumio, go to "Integrations → Schedulers → Akeneo - Fetch Categories";
![image](https://github.com/user-attachments/assets/f1e35433-6590-4cfd-a02b-e8cb6574931a)
- Set a schedule expression and enable the configuration;
- In Alumio, go to "Integrations → Schedulers → Spryker - Send Categories";
![image](https://github.com/user-attachments/assets/3fd20565-b619-413e-bf09-254b058aa4d9)
- Set a schedule expression and enable the configuration.
