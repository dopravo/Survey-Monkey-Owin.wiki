##Welcome to SurveyMonkey Owin
######> > > > > > You Can Use the following Code to Authenticate your Web Application Users with their SurveyMonkey Accounts> > > > > > .
___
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