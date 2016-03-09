midb uses an implementation of [HMAC authentication](https://en.wikipedia.org/wiki/Hash-based_message_authentication_code). There are no sessions, every request must be authenticated - as, generally, the digest changes according to the body of the request.

## Privacy settings
As of v2.0.0, midb allows the API owner to set which methods are private (i.e. need authentication) and which are public. By default, GET is public while POST, PUT and DELETE are private.

If you're setting up a standalone file API, the keys in the configuration hash are `config["privacyget"]`, `config["privacypost"]`, `config["privacyput"]` and `config["privacydelete"]`, which are booleans.

If you're running midb from the terminal, the commands to set the privacy settings are: 

    $ midb set [privacy:get/privacy:post/privacy:put/privacy:delete] [true/false]

## API keys
There is only one API key by default, stored in the `config["apikey"]` key  (on future releases, it will be somehow encoded but at the moment it's the plain key). It can be set with the command:

    $ midb set api:key [whatever-key]

As of v2.0.0, it's possible to set a different API key for GET requests; as, in some scenarios, it's possible to own a private API and only grant permission to perform GET requests to some people, without giving them the API key.

In order to achieve this, there's the setting `config["apigetkey"]`, and it can be set with the command:

    $ midb set api:getkey [whatever-key/nil]

**If this key wants to be disabled, it has to be set to "nil"**

## Authenticating requests
To illustrate how to authenticate, we'll use `curl` as an example. The authentication header has to follow this model:

    Authentication: hmac [digest]


### GET and DELETE requests
Say we want to perform a GET request to a server whose key is `illustrative` and has the resource `/api/art`. Firstly, the HMAC hash has to be created - this can be done with the script `/utils/hmac.rb` in the root of this project.

Since this is a GET request that targets `/api/art`, we need to encode `art` with the key:

```bash
$ ruby utils/hmac.rb art illustrative # art is the endpoint, illustrative is the key
[hmac digest] ABCDEFG # this is not a HMAC digest, but it works as an example :P
```

Now we got the digest, we can perform the request:

    $ curl -H "Authentication: hmac ABCDEFG" http://artsy.io/api/art

And the request would be properly identified!

This applies to DELETE requests as well, since their hash has to be a digest of the endpoint as well:

    $ curl -H "Authentication: ABCDEFG" -X DELETE http://artsy.io/api/art/4

Note that the hash is the same because the digest is of the **endpoint**, in this case `art`, even if the request targets `art/4`.

### POST and PUT requests
POST and PUT requests are encoded differently because the hash isn't a digest of the endpoint, but rather of the body of the request. The body is the parameters that are sent to the request, as a query string (e.g. `name=john&age=31&password=haha`).

Say we want to do a PUT request to `/api/art/1` and change the field `artist` to *Myself*. As this is a PUT request, the body of the request has to be encoded, so we can use the `hmac.rb` util:

    $ ruby utils/hmac.rb artist=Myself illustrative # illustrative is the example key
    [hmac digest] EHELEHE # not a real hash

So now we can perform the request with curl:

    $ curl -H "Authentication: hmac EHELEHE" --data "artist=Myself" -X PUT http://artsy.io/api/art/1

It's exactly the same with POST requests, except the URL doesn't include any ID (e.g. `POST http://artsy.io/api/art [...]`).

There's a wide variety of libraries and gems for ruby and other languages that allow to do this much quickly, like [HTTPClient](https://github.com/nahi/httpclient).