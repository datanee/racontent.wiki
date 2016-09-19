Want a recommendation system for your website? We are here to serve you **for free**

First, please let us collect your website content to enable our recommendation engine.

**NOTE**: consider to [speeding up the process](https://github.com/datanee/racontent/wiki/Speeding-up-the-process) by embedding [tracking script](https://github.com/datanee/racontent/wiki/Speeding-up-the-process#tracking-scripts), so we can start recommendation engine quicker. You can remove that script anytime you want.

# Content API

We need an API with secret key, so that we can send a POST request with json body, example
```
{
  "key": "x1y3z5t7",
  "from": "2016-08-19T07:16:57Z",
  "to": "2016-09-19T07:16:57Z"
}
```
Your can also specific some post header suitable for your API (see example bellow).

Your API returns an array of content objects, whose created dates are in the time range [from, to]

(We use [date time format](https://github.com/datanee/racontent/wiki/Date-time-format) as ISO 8601)

## Example:

#### 1. You provide us an API PATH target, needed request's headers (optional for you) and a SECRET KEY to access

**Path**
```
https://abc.com/content/provider
```

**Post request headers** (optional, you don't need to provide them)
```
cache-control: no-cache
postman-token: 69430bc5-56e4-47b4-ea29-3d9boobc8d43
```

**Secret key** (don't share to third-party)
```
x1y3z5t7
```

#### 2. Our POST request body
```
{
  "key": "x1y3z5t7",
  "from": "2016-08-19T07:16:57Z",
  "to": "2016-09-19T07:16:57Z"
}
```

#### 3. API's result (can be empty)

Return us json array of [content object](https://github.com/datanee/racontent/wiki/Content-json-object).
```
[
{content_object_1},
{content_object_2},
...
{content_object_N}
]
```

Result [example](https://github.com/datanee/racontent/blob/master/contents.json)

# Authentication

### Simple is better

We recommended you provide us API path and secret key as above to access content API. We can notice each other when some info is changed.

### OAuth2

If you really need a secured method to access the API, try OAuth2. In that case please notice us about the access method.