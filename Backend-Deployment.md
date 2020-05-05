# Backend Deployment

This app was developed using an Azure Backend. As such the mobile-backend, admin-portal, active directory authentication, and sql-server are all deployed in the Azure Cloud. This wiki page will explain how to redeploy the templates for the mobile-backend.

## Templates
The deployments folder contains Azure Resource Manager templates for our backend resources. The active-directory template is an AD Manifest file which can be loaded through the portal or with powershell.