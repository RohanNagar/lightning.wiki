In addition to testing the endpoints with the script, you can run the following commands using [HTTPie](https://github.com/jkbrzt/httpie). Simply replace the brackets with the appropriate information and run the command via the command line.

### Dropbox
- `http -a {application}:{secret} GET localhost:9000/dropbox/oauthUrl`

### Facebook
- `http -a {application}:{secret} GET localhost:9000/facebook/users?email={email} password:{password}`
- `http -a {application}:{secret} GET localhost:9000/facebook/photos?email={email} password:{password}`
- `http -a {application}:{secret} GET localhost:9000/facebook/videos?email={email} password:{password}`
- `http -a {application}:{secret} GET localhost:9000/facebook/extendedToken?email={email} password:{password}`
- `http -a {application}:{secret} GET localhost:9000/facebook/oauthUrl`
- `http -a {application}:{secret} -f POST "localhost:9000/facebook/publish?email={email}&type={type}" file@path/to/file message="Some Message" title="Some Title" password:{password}`

### Twitter
- `http -a {application}:{secret} GET localhost:9000/twitter/users?email={email} password:{password}`
- `http -a {application}:{secret} GET localhost:9000/twitter/oauthUrl`