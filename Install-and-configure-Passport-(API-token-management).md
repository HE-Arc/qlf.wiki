# Install and configure Passport (API token management)

[Laravel documentation](https://laravel.com/docs/6.x/passport)

`composer require laravel/passport`

`php artisan migrate`

`php artisan passport:install`

This creates the encryption keys needed to generate secure access tokens. In addition, the command will create « personal access » and « password grant » clients which will be used to generate access tokens.

## Deploying

When deploying Passport to your production servers for the first time, you will likely need to run the passport:keys command. This command generates the encryption keys Passport needs in order to generate access token.