* To prevent constant request to backend we should store the feature flags in some config file and only makes requests to update this file infrequently

* BehaviourGroup should be a table in the DB containing our feature flags and a relation to a specific invite code.

* https://martinfowler.com/articles/feature-toggles.html 

* https://gist.github.com/threepointone/2c2fae0622681284410ec9edcc6acf9e 

* Feature flags should be created and modified using a simple dashboard.

## Inspiration:

<img width="743" height="475" alt="image" src="https://github.com/user-attachments/assets/55c1b101-2898-4525-9f75-7b9565230c56" />

## Abstraction sketch:

<img width="931" height="625" alt="image" src="https://github.com/user-attachments/assets/abf16748-3c5f-4a75-a2bd-bc1f274b3f86" />

Action plan:
- Move dashboard into second half of sprint and lower priority for working days implementation