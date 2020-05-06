# Admin Portal
## Azure Active Directory Authentication
The Admin Portal's controller methods are protected using Azure AD Authentication using the University of Wyoming's Active directory. For example, if someone is visiting the portal and they attempt to create, edit, or delete an artifact from the database, they will be prompted to log in to their University of Wyoming account. Authentication is limited to "owners" denoted on the Azure Portal. In this section, we'll go over re-deploying and setting up AD Authentication.
### Redeployment
1. Go to [portal.azure.com](https://portal.azure.com/) and sign in using your University of Wyoming email.
2. Under Azure Services Click on "Azure Active Directory" <br><img src ="https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/portalLogin.PNG?raw=true" width="1500"><br><br>
3. You should now be viewing the University of Wyoming's Active Directory. From there, click on App Registrations. <br><img src ="https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/App-Registrations.PNG.jpg?raw=true" width="1500"><br><br>
4. Make sure "Owned Applications" is selected, and click "New Registration" <br><img src ="https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/newregistration.jpg?raw=true" width="1500"><br><br>
5. On the New Registration Page, under "Name", type "UWAbroadAdminPortal"(case sensitive).<br> Under "Supported account types" select "Accounts in this organizational directory only (University of Wyoming only - Single tenant)".<br> Under Redirect URI, select "Web" and enter "uw-abroad.azurewebsites.net"(case sensitive). Then click Register <br><img src ="https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/registerAD.PNG?raw=true" width="1500"><br><br>
6. From the Overview, select Manifest <br><img src ="https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/manifest.jpg?raw=true" width="1500"><br><br>
7. In the project's Git repository, navigate to deployments->uw-abroad-active-directory and open the UW Abroad Admin Portal.json file. Replace the content of the Manifest file on Azure with the contents of this file and click Save.<br><img src ="https://github.com/cosc495x2019/sd-project-study-abroad-app/blob/master/docs/picture_assets/replaceManifest.jpg?raw=true" width="1500"><br><br>




