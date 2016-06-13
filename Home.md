##Welcome to the SurveyMonkey Owin wiki!
__    
    app.UseSurveyMonkeyAuthentication(
        clientId: ConfigurationManager.AppSettings["survey_monkey_clientId"],
        clientSecret: ConfigurationManager.AppSettings["survey_monkey_clientSecret"],
        callbackPath: ConfigurationManager.AppSettings["survey_monkey_redirectUri"],
        apiKey: ConfigurationManager.AppSettings["survey_monkey_api_key"],
        displayName: "SurveyMonkey",
        domain: "api.SurveyMonkey.net",
        userInfoPath: "/v{0}/users/me",
        apiVersion: 3,
        authorizationPath: "oauth/authorize",
        tokenPath: "oauth/token"
    );