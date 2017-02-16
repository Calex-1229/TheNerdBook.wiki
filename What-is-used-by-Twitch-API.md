#Which scopes are used from Twitch API ?

`user_follows_edit` and `user_read`

You can find more informations on [This Link](https://dev.twitch.tv/docs/v5/reference/streams/#get-followed-streams).

These scopes use your name and your targets by using :  
GET /users/:user/follows/channels/:target

Returns `404 Not Found` if `:user` is not following `:target`. Returns a follow object otherwise.

## Here an exemple of the request : 
```
curl -H 'Accept: application/vnd.twitchtv.v3+json' \
-X GET https://api.twitch.tv/kraken/users/test_user1/follows/channels/test_channel
```