# Backend Deployment

This app was developed using an Azure Backend. As such the mobile-backend, admin-portal, active directory authentication, and sql-server are all deployed in the Azure Cloud. This wiki page will explain how to redeploy the templates for the mobile-backend.

## Templates
The deployments folder contains Azure Resource Manager templates for our backend resources. The active-directory template is an [AD Manifest file](https://docs.microsoft.com/en-us/azure/active-directory/develop/reference-app-manifest) which can be loaded through the portal or with powershell. The reminder of the templates in the deployments folder are standard ARM Templates which can be easily deployed referencing the [docs here](https://docs.microsoft.com/en-us/azure/azure-resource-manager/templates/overview).