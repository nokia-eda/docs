# Signing in

To sign in to the Nokia EDA UI, you must have:

- the URL to the Nokia EDA server; for example, `https://<server URL>:9443/`
- a valid user account and password for Nokia EDA

/// html | div.steps

1. Go to the URL for the Nokia EDA server, in the format `https://<server>:<port>`.

    /// admonition | Note
        type: subtle-note
    The default port for Nokia EDA is 9443, but consult your local administrator for your organization's URL for Nokia EDA.
    ///

2. Enter your credentials.

    - Enter your username or email address and password. Then, click **Sign in**.

        If you have forgotten your password, click the **Forgot password?** link. Enter your email address in the field displayed and click **Submit** to receive instructions for resetting your password.[^1]

        If an identify provided is configured, a separate link or button will be present on the EDA login page. See [Signing in with an IdP](#signing-in-with-an-identity-provider-idp) for more information.

3. Click **Sign in**.

    If more than 15 minutes have elapsed from when you opened the login page and when you click **Sign in**, Nokia EDA rejects your login attempt and displays an error message indicating that you took too long to log in. If this happens, enter your credentials again and click **Sign in**.

///

You are now logged into the Nokia EDA UI.

/// admonition | Note
    type: subtle-note
You can open multiple tabs displaying the Nokia EDA UI in your browser. If any of the Nokia EDA session tabs has been idle for longer than the idle timeout (default 15 minutes), a message displays in the active tab indicating this. It offers the options to either sign out, or remain signed in. If you do not choose to remain signed in within 30 seconds, Nokia EDA automatically signs you out.
///

## Signing in with an identity provider (IdP)

If an identity provider is configured (single-sign on is configured), the EDA login page will display a link or button that will take you to the IdP login page. Click the button or link (the look will vary depending on how IdP is configured).

Enter your credentials at the IdP login page. You will be redirected to the EDA UI after authentication.

[^1]: To receive a password reset email, the EDA administrator must configure email in the **Keycloak Admin Console** `EDA` realm settings.