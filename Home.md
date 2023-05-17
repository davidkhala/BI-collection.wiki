Welcome to the BI-collection wiki!
# Challenges
- As analytics engineers, how we prep data for analysis makes all the difference in how trustworthy it is to the rest of our organisation. If your end users don’t trust the data, it does not matter how much work you put in to all the previous steps - they will still silo their work in excel sheets and bury important business logic in one off dashboard filters.

# Best Practise
- Multiple, smaller tools for specific jobs
- Robust security models within the reporting platform
- Cost optimisation strategies
- Centralised dimension datasets
- Templating for rapid development
- Although many BI tools provide convenience functions for time transformations, we recommend that these transformations be persisted at the database level. 
  - This will provide a convenience layer for persisting time transformed aggregates into summary/aggregate tables.

# Legacy/Tradictional Practise
- monolithic approach to data modeling: each consumer of data would rebuild their own data transformations from raw source data. 
- one tool should service all reporting requests. 
- expensive proposition
- embedding too much business logic in the tool itself.
- Utilize a rich set of convenience functions provided by reporting environments to provision common business logic will mean restricted reuse 
and a requirement to duplicate the logic wherever the original tool can’t be used. 

# Sibling
- [davidkhala/oracle-analytic](https://github.com/davidkhala/oracle-analytic)
