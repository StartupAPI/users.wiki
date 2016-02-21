**@TODO** Why APIs are important? ... well, because they bring a lot of power of external applications and some also bring users too.

## Links
### Authentication
* [[OAuth]] protocol for secure and auth
* Secret key authentication

## Supported in Startup API
### Simplified OAuth calls
Startup API support simplified OAuth calls on behalf of the user for providers that subclass [OAuthAuthenticationModule](https://github.com/StartupAPI/users/blob/master/classes/OAuthModule.php) and [OAuth2AuthenticationModule](https://github.com/StartupAPI/users/blob/master/classes/OAuth2Module.php). Here's the code from [sample Twitter client](https://github.com/StartupAPI/sample-twitter-client):
```php
$creds = $current_user->getUserCredentials('twitter');
$result = $creds->makeOAuthRequest('https://api.twitter.com/1.1/statuses/home_timeline.json', 'GET');
```