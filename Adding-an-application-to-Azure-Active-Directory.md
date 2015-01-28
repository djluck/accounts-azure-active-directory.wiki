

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

Add a new application with the Sign-on Url set to [x]. The application name and id are unimportant (but the App Id must be unique, see here for more information)
Generate a new secret key for the application.