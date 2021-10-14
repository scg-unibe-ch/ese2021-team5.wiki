# Register a user from the frontend

To register a user do a `httpClient.post(localhost/user/register,<body according to backend readme>)`

If the username does not yet exist the User is created and will be returned as a response. else there will be an errormessage.