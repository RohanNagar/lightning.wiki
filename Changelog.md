## Upcoming

### v1.0.0

_No changes yet._

## Release

_No release versions available yet._

## Pre-Release

### v0.3.0
* Added support for publishing text to Facebook
* Added support for publishing text or media to Twitter
* Added support for Twitter OAuth Flow with `/twitter/oauthUrl` and `/twitter/accessToken`
* Added support for custom redirect URL for Facebook and Twitter `/oauthUrl`
* Changed `/*/oauthUrl` to return JSON instead of a String
* Improved logging
* Improved exception handling, particularly from Facebook
* Upgraded Thunder to 1.0.0
* Upgraded RestFB to 1.45.0
* Upgraded Facebook Graph API Version to 2.10

### v0.2.0
* Log information and requests are now logged in files instead of to the console
* Upgraded Checkstyle to 7.5.1
* Upgraded Dagger to 2.9
* Upgraded Dropwizard to 1.0.6
* Upgraded Guava to 21.0
* Upgraded Jackson to 2.7.8
* Upgraded Thunder to 0.5.0
  * Changed all references of `username` to `email`
* Upgraded Twitter4J to 4.0.6
* Improved unit tests
* Added an automated testing script
* Integrated project with Coveralls

### v0.1.0
* Initial pre-release
  * Support for fetching Facebook users, photos, and videos
  * Support for Facebook OAuth flow
  * Support for Facebook photo and video uploads
  * Support for fetching Twitter users
  * Support for Twitter OAuth flow
  * Basic authentication on all endpoints