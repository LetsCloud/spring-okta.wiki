# Create Application Integration in Okta
Since the login process to be implemented by us is performed by the react frontend, it is not considered a confidental client.
- Therefore we choose the OIDC - OpenID Connect as sign-in method ([Create OIDC app integrations](https://help.okta.com/en-us/Content/Topics/Apps/Apps_App_Integration_Wizard_OIDC.htm)).
- From the Application type options, we choose Single-Page Application.
- The **App integration name** parameter appears in the header of the login window, so it is mandatory to enter it.
- Select Authorization Code as the Grant type parameter ([OAuth 2.0 and OpenID Connect Overview](https://developer.okta.com/docs/concepts/oauth-openid/)).
- Sign-in redirect URIs
-  
