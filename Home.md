##Welcome to the SurveyMonkey Owin wiki!

    app.UseSurveyMonkeyAuthentication(
                ConfigurationManager.AppSettings["survey_monkey_clientId"],
                ConfigurationManager.AppSettings["survey_monkey_clientSecret"],
                ConfigurationManager.AppSettings["survey_monkey_redirectUri"],
                ConfigurationManager.AppSettings["survey_monkey_api_key"],
                "SurveyMonkey",
                "api.SurveyMonkey.net",
                "/v{0}/users/me",
                3,
                "oauth/authorize",
                "oauth/token"
            );