Documentation for the Terraform modules and client site configurations used across WDS Sites.

# How this wiki is organised

- **[Modules](Home#core-modules)** — documentation for each reusable Terraform module (core and feature modules), independent of any specific site
- **[Sites](Home#sites)** — one page per client site, listing which modules are enabled and any site-specific config

To find documentation on a feature (e.g. timesheets), check the **Modules** section. To find what a specific client's site actually runs, check the **Sites** section.

# Core Modules

Sites use these for configuring essential resources:

| Module | Purpose |
|---|---|
| [Site](Core-Modules#site) | Core resources for a website (S3, CloudFront, ACM, Route 53) - every site uses this |
| [API Gateway](Core-Modules#api-gateway) | Core resources for a site's API, enabling interaction between AWS resources and the React app |

# Feature Modules

Optional modules — not every site has every feature:

| Module | Purpose |
|---|---|
| [Enquiry Form](Feature-Modules#enquiry-form) | *ingesting enquiries, sending out receipts to user and entries to site owner* |

> Add a row here whenever a new feature module is created.

# Sites

| Site | Modules Enabled |
|---|---|
| [Chloe Leanne Fitness](Sites#chloe-leanne-fitness) | Site, API Gateway, Enquiry Form |

> Add a row here whenever a new client site is onboarded.

# Adding a new feature to a site

1. Check **Modules → Features** for existing documentation on the feature
2. If the module doesn't exist yet, create the Terraform module, then document it under **Modules → Features**
3. Implement and deploy the module for the site
4. Update the site's page under **Sites** to reflect the newly enabled module