The important thing here is token freshness.

A fresh access token is given to users immediately after logging in.
A non-fresh access token is given to users when they use their refresh token.
This is important, because it means that we can protect certain routes by requiring a fresh access token. Since these tokens are only generated in response to login, we know that the user is probably who they say they are, and they haven't simply forgotten to log out.

As an example, if the user goes to their "delete my account" page, we might want a fresh token to access that endpoint. However, if they're simply going to their profile page, we may accept a non-fresh token.

How to create refresh tokens with Flask-JWT-Extended
When a user logs in, we can create the access token and the refresh token at the same time. We will also make sure that the access token is marked as fresh.

First, let's add new imports: