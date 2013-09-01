To add a provider on oauthd, you just have to add a new JSON file that contains all information about the endpoint of your OAuth provider. This JSON is structured as follow:

<pre>{
    "name": <a href="#name">{Name}</a>
    "provider": <a href="#provider">{Provider}</a>
    "url": <a href="#url">{URL}</a>,
    "oauth1": <a href="#oauth1">{OAuth1 Object}</a>,
    "oauth2": <a href="#oauth2">{OAuth2 Object}</a>,
    "href": <a href="#name">{Href Object}</a>
}</pre>

All fields are described below.

<a id="name"></a>Name
----

The name of the OAuth provider. it is used for display purpose

*e.g. `name: "Facebook"`*

<a id="provider"></a>Provider
--------

The developer-friendly name of the OAuth provider.

*e.g. `"provider": "google_plus"` (`Google Plus` is the name and `google_plus` is the provider.)*

<a id="url"></a>Url
---

Base URL of your OAuth provider. All relative path requests will use this base.

*e.g. `"url": "https://graph.facebook.com/"`*

<a id="oauth1"></a>OAuth1 Object
-------------

<pre>"oauth1": {
    "request_token": <a href="#request">Request Object</a>
    "authorize": <a href="#request">Request Object</a>
    "access_token": <a href="#request">Request Object</a>
    "parameters": <a href="#parameters">Parameters Object</a>
}</pre>

<a id="oauth2"></a>OAuth2 Object
-------------

<pre>"oauth2": {
    "authorize": <a href="#request">Request Object</a>
    "access_token": <a href="#request">Request Object</a>
    "parameters": <a href="#parameters">Parameters Object</a>
}</pre>

<a id="request"></a>Request Object
--------------

To authorize your users, we need to have informations about your OAuth API. So for the request_token, authorize and access_token step, you have to define a RequestObject

a Request Object contains:

* __url__: relative or absolute url of the request token

 e.g. `"url": "/request_token"`

* __format__: the format of parameters. It can be `url` (default value)  or `json`

 e.g. `"format": "json"`

* __method__: the method determines if the request_token / access_token request have to be done using GET (default value) or POST.

 e.g. `"method": "post"`

* __query__: The query contains the parameters for the request. It’s an object with arbitrary key and value.

 e.g. <pre>"query": {
    "client_id": "{client_id}",
    "scope": "{scope}",
    "redirect_uri": "{{callback}}"
}</pre>

In a Request Object, you can use parameters and keywords to customize your call

Parameters are described in Parameters Object section. They are into braces and let your user defined their API Keys/scope etc…

Keywords are used to allow you to perform all your request:

* __{{callback}}__ => replaced by the callback URL 

* __{{token}}__ => replaced by the access token

* __{{state}}__ => replaced by the state of your app. If not present in the query, it will be included in 

* __{{callback}}__ => configured in oauth.io when adding a new provider in your apikey manager

Example of a valid Request Object used for the Authorize step of Facebook:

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

This object contains every configurable parameter from the Key manager and can be used in a Request Object when used into braces (e.g. "{client_id}"). Generally, users have to set a client_id and a client_secret with an optional scope. 

e.g. <pre>"parameters": {
  	"client_id": "string"
	“scope”: {
		“values”: {
			“choice1”: “choice1 allow your user to do x”,
			“choice2”: “choice2 allow your user to do y”
		},
		cardinality: “*”,
		separator: “,”
	}
}</pre>

If your parameter is a simple string, just set “string” as value

If your parameter is a list of item user have to choose, you can set an object with a cardinality (“1” or “*”) to know if the user can take one or many item and a separator to be correctly passed in the request.

_e.g. The facebook API has a parameter scope which can contains several predefined values_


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
       "type":"string", // Type of the parameter ("string",........)
       "separator":",", // Separator for multiples values
       "cardinality":"*", // Number of possible values number or "*" (default: 1)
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

* `provider` is the url of your site, with the sign up and login bouton.

e.g. for Github:

<pre>"href": {
    "keys": "https://github.com/settings/applications/new",
    "docs": "http://developer.github.com/v3/",
    "apps": "https://github.com/settings/applications",
    "provider": "https://github.com/"
}</pre>