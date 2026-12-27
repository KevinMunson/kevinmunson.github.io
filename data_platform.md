***One data platform for field operations***

[Back to the portfolio](/)

At work, crew management, job tracking, and daily reports lived in separate tools: Power Apps,
SharePoint lists, and Excel workbooks. I merged them into one platform on Azure.

<img src="images/data_platform.svg?raw=true" alt="Diagram: the field apps call one FastAPI service, the service reads and writes one Azure Postgres database, and scheduled jobs sync timecards, employees, and fleet data into it."/>

### Architecture

- **One database.** Azure Postgres, with one schema for each domain.
- **One API for all apps.** FastAPI on Azure App Service, with Azure AD JWT authentication.
  A new feature is a new router.
- **Automated data sync.** Eleven scheduled Container App jobs share one image. Timecards
  and employees sync every two hours. Fleet data syncs daily through a chain of five steps.
- **Schema control.** Alembic migrations manage the database. Bicep templates hold the
  infrastructure as code.
- **Secrets and identity.** A Key Vault with a managed identity holds the secrets.

### Apps on the platform

- **Crew management**, moved from Power Apps and SharePoint to Postgres and FastAPI:
  24 tables, more than 38 endpoints, and crew history as a type 2 slowly changing dimension.
- **Daily reports**, entered in the crew app. This replaced the workbooks.
- **An offline PWA** for job flowsheets, and a live crew dashboard.
- **A PPE intake app** (a PWA with Azure Functions) with lifecycle tracking.
