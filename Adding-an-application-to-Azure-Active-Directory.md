(not ready)

Before getting set up with Azure AD, you're going to need an Azure AD account. You can sign up for free http://azure.microsoft.com/en-gb/pricing/free-trial/.
Once you have an Azure AD account, please follow these steps to add meteor as an application to Azure AD. These steps are not meant to be comprehensive and assume some knowledge of Azure AD- please refer to this guide for more details.
Visit and log into https://manage.windowsazure.com
Select the Azure Active Directory you wish to authenticate with.
Add a new application with the Sign-on Url set to http://localhost:3000/_oauth/azuread. The application name and id are unimportant (but the App Id must be unique, see here for more information)
Generate a new secret key for the application.