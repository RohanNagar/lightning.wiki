There are multiple endpoints available for each 3rd party platform that has been implemented.
Most endpoints require user authentication, but some, such as OAuth URL provider methods, can be reached with application-level authentication only. All endpoints require application-level authentication.

# Platforms
- [Facebook](#facebook)
  - [/users](#/facebook/users)
  - [/photos](#/facebook/photos)
  - [/videos](#/facebook/videos)
  - [/extendedToken](#/facebook/extendedToken)
  - [/oauthUrl](#/facebook/oauthUrl)
  - [/publish](#/facebook/publish)
- [Twitter](#twitter)
  - [/users](#/twitter/users)
  - [/oauthUrl](#/twitter/oauthUrl)
  - [/publish](#/twitter/publish)

## Facebook
<a name="/facebook/users"></a>
- `/facebook/users`

  Returns Facebook user information for the specified user registered in Thunder.

  **Query Parameters**

    - `email` The email of the user to retrieve Facebook information for.

  **Header Parameters**

    - `password` The (hashed) password of the user for authentication purposes.

  **HTTPie Example:**

  `http -a {application}:{secret} GET localhost:9000/facebook/users?email={email} password:{password}`

[Back to Top](#platforms)
***
<a name="/facebook/photos"></a>
- `/facebook/photos`

  Returns a list of `FacebookPhoto` objects that contain information about the photos the specified user has contained on Facebook.

  **Query Parameters**

    - `email` The email of the user to retrieve Facebook information for.

  **Header Parameters**

    - `password` The (hashed) password of the user for authentication purposes.

  **HTTPie Example:**

  `http -a {application}:{secret} GET localhost:9000/facebook/photos?email={email} password:{password}`

[Back to Top](#platforms)
***
<a name="/facebook/videos"></a>
- `/facebook/videos`

  Returns a list of `FacebookVideo` objects that contain information about the videos the specified user has contained on Facebook.

  **Query Parameters**

    - `email` The email of the user to retrieve Facebook information for.

  **Header Parameters**

    - `password` The (hashed) password of the user for authentication purposes.

  **HTTPie Example:**

  `http -a {application}:{secret} GET localhost:9000/facebook/videos?email={email} password:{password}`

[Back to Top](#platforms)
***
<a name="/facebook/extendedToken"></a>
- `/facebook/extendedToken`

  Updates a specified user's Facebook access token and secret through Thunder. Returns the updated token as a String.

  **Query Parameters**

    - `email` The email of the user to retrieve Facebook information for.

  **Header Parameters**

    - `password` The (hashed) password of the user for authentication purposes.

  **HTTPie Example:**

  `http -a {application}:{secret} GET localhost:9000/facebook/extendedToken?email={email} password:{password}`

[Back to Top](#platforms)
***
<a name="/facebook/oauthUrl"></a>
- `/facebook/oauthUrl`

  Returns a URL that can be used to authenticate a new user's Facebook account.

  **Query Parameters**

    - `redirect` The URL to redirect to after a user authenticates with the OAuth URL.

  **HTTPie Example:**

  `http -a {application}:{secret} GET localhost:9000/facebook/oauthUrl?redirect={redirect}`

[Back to Top](#platforms)
***
<a name="/facebook/publish"></a>
- `/facebook/publish`

  Publishes content to the specified user's Facebook account.

  **Query Parameters**

    - `email` The email of the user to publish to Facebook for.
    - `type` The type of the media to publish. Either `text`, `photo`, or `video`.
    - `message` The text message to post. This is included as a caption when publishing a photo or video.

  **Header Parameters**

    - `password` The (hashed) password of the user for authentication purposes.

  **Form Data**

    - `file` The path to the file that is to be uploaded. If posting only text, this field **must** be populated with an empty string.
    - `title` The title of the media to be posted.

  **HTTPie Example:**

  `http -a {application}:{secret} -f POST "localhost:9000/facebook/publish?email={email}&type={type}&message={message}" file@path/to/file title="Some Title" password:{password}`

[Back to Top](#platforms)

## Twitter
<a name="/twitter/users"></a>
- `/twitter/users`

  Returns Twitter user information for the specified user registered in Thunder.

  **Query Parameters**

    - `email` The email of the user to retrieve Facebook information for.

  **Header Parameters**

    - `password` The (hashed) password of the user for authentication purposes.

  **HTTPie Example:**

  `http -a {application}:{secret} GET localhost:9000/twitter/users?email={email} password:{password}`

[Back to Top](#platforms)
***
<a name="/twitter/oauthUrl"></a>
- `/twitter/oauthUrl`

  Returns a URL that can be used to authenticate a new user's Twitter account.

  **HTTPie Example:**

  `http -a {application}:{secret} GET localhost:9000/twitter/oauthUrl`

[Back to Top](#platforms)
***
<a name="/twitter/publish"></a>
- `/twitter/publish`

  Publishes content to the specified user's Twitter timeline.

  **Query Parameters**

    - `email` The email of the user to publish Twitter for.
    - `type` The type of the media to publish. Either `text`, `photo`, or `video`.
    - `message` The text message to post. This is included as a caption when publishing a photo or video.

  **Header Parameters**

    - `password` The (hashed) password of the user for authentication purposes.

  **Form Data**

    - `file` The path to the file that is to be uploaded. If posting only text, this field **must** be populated with an empty string.

  **HTTPie Example:**

  `http -a {application}:{secret} -f POST "localhost:9000/twitter/publish?email={email}&type={type}&message={message}" file@path/to/file password:{password}`

[Back to Top](#platforms)