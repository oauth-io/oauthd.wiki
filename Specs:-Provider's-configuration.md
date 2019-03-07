To add a provider on oauthd, you just have to add two files:
- `/providers/{provider}/logo.png`: 32x32px PNG logo
- `/providers/{provider}/conf.json`: JSON file that contains all information about the endpoints.

To test the validity of your description, you can run `npm test` to see errors and warnings.

<pre>{
    "name": <a href="#name">{Name}</a>
    "url": <a href="#url">{URL}</a>,
    "oauth1": <a href="#oauth1">{OAuth1 Object}</a>,
    "oauth2": <a href="#oauth2">{OAuth2 Object}</a>,
    "parameters": <a href="#parameters">{Parameters Object}</a>,
    "href": <a href="#name">{Href Object}</a>
}</pre>

All fields are described below. You should keep them as compact as possible, they will be expanded using the <a href="Expanded-providers">default values and sugar</a>

<a id="name"></a>Name
----

The name of the OAuth provider. it is used for display purpose

*e.g. `name: "Facebook"`*

<a id="url"></a>Url
---

Base URL of your OAuth provider. All relative path requests will use this base, and the API requests will use this scheme and host.

*e.g. `"url": "https://graph.facebook.com/"`*

<a id="oauth1"></a>OAuth1 Object
-------------

<pre>"oauth1": {
    "request_token": <a href="#request">{Request Object}</a>
    "authorize": <a href="#request">{Request Object}</a>
    "access_token": <a href="#request">{Request Object}</a>
    "request": <a href="#request">{Request Object}</a>
    "parameters": <a href="#parameters">{Parameters Object}</a>
}</pre>

<a id="oauth2"></a>OAuth2 Object
-------------

<pre>"oauth2": {
    "authorize": <a href="#request">{Request Object}</a>
    "access_token": <a href="#request">{Request Object}</a>
    "request": <a href="#request">{Request Object}</a>
    "parameters": <a href="#parameters">{Parameters Object}</a>
}</pre>

<a id="request"></a>Request Object
--------------

To authorize your users, we need to have informations about your OAuth API. So for the request_token, authorize and access_token step, you have to define a <a href="#request">{Request Object}</a>.

If the request object contains only an __url__ field, you can compact it to the __url__ string itself.

a Request Object contains:

* __url__: relative or absolute url of the endpoint. For the __request__ field and if present, this must be an absolute url and only the scheme and domain are used (else this will use the __url__ from the root scope).

 e.g. `"url": "/request_token"`

* __format__: the format of the provider's response in the callback. This set the "Accept" header in the request and forces the response parsing. It can be `url`, `json`, or an equivalent mime type.

 e.g. `"format": "json"`

* __method__: the method determines if the request_token / access_token / refresh or revoke request have to be done using `post` (default value) or `get`. In the `revoke` field, this can also be `delete`

 e.g. `"method": "post"`

* __query__: The query contains the parameters for the request. It’s an object with arbitrary keys and values.

 e.g. <pre>"query": {
    "client_id": "{client_id}",
    "scope": "{scope}",
    "redirect_uri": "{{callback}}"
}</pre>

* __headers__: An object containing the http headers for the request. It's an object with arbitrary keys and values. This is not available in authorize fields.

* __extra__: For authorize / access_token, this is an array of field name to pass in the final callback of the authorization process. This also permit to pass a value from authorize to access_token as a keyword (double braces, see below)

* __cors__: Only for the request field, if set to true this will let the browser to do the API call instead of proxyfying by oauthd.

* __ignore_verifier__: Only for oauth1.authorize, this tell to ignore oauth_verifier and set the defaults for an OAuth 1.0 authorization (first version)

In a Request Object, you can use parameters and keywords to customize your call

Parameters are described in a {Parameters Object} section. They are into simple braces and let your user define their API keys/scope etc…

Keywords are used to allow you to perform all your request:

* __{{callback}}__ => replaced by the callback URL 

* __{{state}}__ => replaced by the state of your app. If not present in the query, it will be included in __{{callback}}__

* __{{code}}__ => for oauth2.authorize, the received code

* __{{token}}__ => in oauth2.request and oauth2.refresh, replaced by the access token

* __{{refresh_token}}__ => in oauth2.refresh, replaced by the refresh token

* __{{nonce}}__ => replaced by a random string

* __{{code_verifier}}__ => replaced by a random 50 symbols length string for PKCE challenge.

* __{{code_challenge}}__ => replaced by a base64 URL-encode sha256 hash from {{code_verifier}}. 

Example of a valid Request Object used for the Authorize step:

<pre>"authorize": {
      "url": "/authorize",
      "query": {
        "scope": "{scope}",
        "redirect_uri": "{{callback}}",
        "client_id": "{client_id}"
      }
}</pre>


<a id="parameters"></a>Parameters Object
-----------------

This object contains every configurable parameter from the Key manager and can be used in a Request Object when used into braces (e.g. "{client_id}").

If no parameters are present in the configuration, it will create a default client_id and client_secret pair.

You often have to add a scope which can take many values from a set.

e.g. <pre>"parameters": {
  	"client_id": "string"
	"scope": {
		"values": {
			"choice1": "choice1 allow your user to do x",
			"choice2": "choice2 allow your user to do y"
		},
		"separator": ","
	}
}</pre>

If your parameter is a simple string, just set “string” as value

If your parameter is a list of item user have to choose (object __values__), you can set an object with a __cardinality__ (“1” or “*”) to know if the user can take one or many item (defaults to “*”, say multiple) and a __separator__ to be correctly passed in the request (defaults to " ", a space).

Parameters can be passed in the query using the following syntax: 

<pre>"query": {
 	"client_id": "{client_id}",
  	"scope": "{scope}"
}</pre>

here, if the format is url,  and if the user has set `client_id` to `“qwerty”` and `scope` to `[“choice1”, “choice2”]`, the query string will be `client_id=qwerty&scope=choice1,choice2`

Here is the example of parameters used for the Facebook configuration file:

<pre>{
   "client_id": "string",
   "client_secret": "string",
   "scope": {
       "separator":",", // Separator for multiples values
       "values": { // Possible values and descriptions
          "read_friendlists":"Provides access to any friend lists the user created. All user's friends are provided as part of basic data, this extended permission grants access to the lists of friends a user has created, and should only be requested if your application utilizes lists of friends.",
          "read_insights":"Provides read access to the Insights data for pages, applications, and domains the user owns.",
          ...
       }
   } 
]</pre>


<a id="href"></a>Href Object
-----------

the href object contains a list of url for help the developers to discover fastly helpful links:

* `keys` is the url to get all the API keys (secret key / public key)

* `docs` is the url to view the doc of your API

* `apps` is the url to create and manage the user’s apps.

* `provider` is the url of your site, with the sign up and login button.

e.g. for Github:

<pre>"href": {
    "keys": "https://github.com/settings/applications/new",
    "docs": "http://developer.github.com/v3/",
    "apps": "https://github.com/settings/applications",
    "provider": "https://github.com/"
}</pre>