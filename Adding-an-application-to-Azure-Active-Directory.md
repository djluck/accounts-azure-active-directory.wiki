

## Creating an Azure AD account
Setting up a mirror of your organization's Active Directory is beyond the scope of this introduction. However, you can create a free [Azure AD account](http://azure.microsoft.com/en-gb/pricing/free-trial/) for the purposes of testing this package.

## Adding your meteor app as an application

Once you have an Azure AD account, please follow these steps to add meteor as an application to Azure AD. These steps are not meant to be comprehensive and assume some knowledge of Azure AD- please refer to this guide for more details.

1. Visit and log into https://manage.windowsazure.com
2. Select the Azure Active Directory you wish to authenticate with.
3. Add a new application with the Sign-on Url set to [x]. The application name and id are unimportant (but the App Id must be unique, see here for more information)
Generate a new secret key for the application.