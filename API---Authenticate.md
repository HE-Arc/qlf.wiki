# API - Authenticate

[Laravel Passport](https://laravel.com/docs/6.x/passport) is used to manage the API authenticate tokens.

When using the API via an AJAX request, no user information is sent to the server ; the user cannot be authenticated. In order to authenticate the user, the `creditentials: 'same-origin'` HTTP header option is added to the AJAX request ; it allows the browser to send the stored cookies to the server.

A middleware - AddAuthHeader - handles the request by adding the _api_token cookie value (cookie managed by Passport) to the request headers in order to authenticate the user and to validate its request.