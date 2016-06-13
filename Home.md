##Welcome to SurveyMonkey Owin
####Getting started
1. Create a new Asp.net Application.
1. In the Startup.Auth, in the App_Start Folder, add the following Code to Authenticate your Web Application Users with their SurveyMonkey Accounts.

_____________
```c#
    app.UseSurveyMonkeyAuthentication(
        clientId: "Your Survey Monkey Client Id",
        clientSecret: "Your Survey Monkey Client Secret",
        callbackPath: "Your Survey Monkey redirect Uri",
        apiKey: "Your Survey Monkey API Key",
        displayName: "SurveyMonkey",
        domain: "api.SurveyMonkey.net",
        userInfoPath: "/v{0}/users/me",
        apiVersion: 3,
        authorizationPath: "oauth/authorize",
        tokenPath: "oauth/token"
    );
```