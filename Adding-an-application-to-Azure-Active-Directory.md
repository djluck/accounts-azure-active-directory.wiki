

### Creating an Azure AD account
Setting up a mirror of your organization's Active Directory is beyond the scope of this wiki. However, you can create a free [Azure AD account](http://azure.microsoft.com/en-gb/pricing/free-trial/) for the purposes of testing this package.

### Adding your meteor app as an application

Once you have an Azure account and have created an Azure AD tenant, follow these steps to add meteor as an application to Azure AD.

1. [Log into your Azure account](https://manage.windowsazure.com)
2. Click **ACTIVE DIRECTORY** in the menu on the left. This will bring up a list of your Azure AD tenants.
2. **Select the Active Directory tenant** (each individual Azure AD instance is referred to as a 'tenant') you want your meteor app to authenticate against.
3. Select the **APPLICATIONS** tab.
4. Click **ADD** at bottom of the page.
5. Select **Add an application my organization is developing**.
6. **Enter a name** for your meteor application and make sure the **WEB APPLICATION AND/OR WEB API** type is selected.
7. Enter the **SIGN-ON URL**. This can be one of the Reply Url's listed when you click the "Configure AzureAd Login" button (requires the accounts-ui package installed and the {{> loginButtons }} template). 
8. Enter the **APP ID URI** This can be any Uri you like, provided that it is unique for your tenant. This does not have to be valid Uri. For example, http://thisdomaindoesnotexist.com would be acceptable.
9. Create the application by clicking the tick.
10. Your application should have now been created and visible to you. Select the **CONFIGURE** tab.
11. Check the **REPLY URL** section. Add the missing Reply Url that is listed in the "Configure Azure Ad login" popup.
12. Under the **Keys** section, add a new key by clicking on the **Select Duration** dropdown and selecting either 1 or 2 years (your secret keys will need to be updated either every 1 or 2 years).
13. Click **SAVE**. Your Secret key will now be visible. Make a note of it.
14. Locate the **CLIENT ID** and make a note of it.
15. Click the **VIEW ENDPOINTS** button at the bottom of the page. In the popup that appears, make a note of the Guid that appears in the **OAUTH 2.0 AUTHORIZATION ENDPOINT** (a guid looks something like this: 93aea0df-f872-44a6-86aa-1f87271427f4). This is your tenant id- make a note of it.

You should now have all the information you need to configure meteor.
Add a new application with the Sign-on Url set to [x]. The application name and id are unimportant (but the App Id must be unique, see here for more information)
Generate a new secret key for the application.