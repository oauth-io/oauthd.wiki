Understanding the oauth.io client-side flow
===========================================

The user calls OAuth.popup or OAuth.redirect in javascript. It does a request to oauth.io with the provider to connect, in a popup or the same tab.

OAuth.io sends a redirect to the provider's authorization form.

Once the user authorize the app, the provider redirect him to oauth.io which will request the token and send back to the js callback in OAuth.popup / OAuth.callback

We added an implicit state to check the flow integrity:

1. this state is generated in js when requesting auth with OAuth.popup / redirect, and stored client side (simple var for popup, cookie for redirect)

2. the state is sent back and checked against the local one just before calling the callback of OAuth.popup / OAuth.callback

![client side flow](https://raw.github.com/oauth-io/blog/master/assets/client-side-flow.png)

Understanding the oauth.io server-side flow
===========================================

The server-side flow is basically the same but you get a code instead of the token: the code is exchanged by requesting oauth.io with the endpoint /auth/access_token from your server (with the secret key) to get the final token.

This permit to do not store any token on the browser so that it cannot be exploited with a XSS / CSRF vulnerability

Moreover the state is no longer optional when calling OAuth.popup or OAuth.redirect: it must be generated from your server, and checked once the code is exchanged. This step is required to avoid any CSRF exploit.

![server side flow](https://raw.github.com/oauth-io/blog/master/assets/server-side-flow.png)

Getting an access token server-side
-----------------------------------

You can configure your application to receive the access token on server side. This avoid to expose the token on client side when it is not required, and directly use the api calls on your server.

To do so, first configure your providers to enable the server side option.

![server side options](https://raw.github.com/oauth-io/blog/master/assets/server-side-options.png)

You still can edit the provider's configuration if you already created it.


The first step is to generate a state on your server, to bind it to the session of the user, and pass it to OAuth.io when calling it. Here is an example with node.js with a session plugin (expressjs, restify + client-sessions...). Of course you still can use it for your own language or tweak it as wished:

```js
var csrf_token = generateUid(); // generate any random string
req.session.csrf_tokens = req.session.csrf_tokens || [];
req.session.csrf_tokens.push(csrf_token);
if (req.session.csrf_tokens.length > 4)
    req.session.csrf_tokens.shift(); // keep 4 tokens max
// ...
res.render('login_page', { oauthio_state: csrf_token });
```

On client-side you can include the layout and pass your generated state. In the callback, you can send the received code to your server (by example with a redirection or ajax):

```js
OAuth.initialize(....);
OAuth.popup('facebook', {state:#{oauthio_state}}, function(err, res) {
    $.ajax("/mycallback", {type:"post", data:{code:r.code}, success:function(data) {
        console.log ("result", data);
        // ...
    }});
});
```

Back on server-side, you must exchange this code with the final token, and check the state validity between the one from your session and the state received with the call to /auth/access_token. e.g. using request for node.js, in /mycallback:

```js
request.post({
        url: 'https://oauth.local/auth/access_token',
        form: {
            code: req.body.code,
            key: "...",            // The public key from oauth.io
            secret: "..."         // The secret key from oauth.io
    }}, function (e,r,body) {
        var data = JSON.parse(body);
        req.session.csrf_tokens = req.session.csrf_tokens || [];
        if ( ! data.state) {
            res.send("Got error:" + body);
            return next();
		}
		if (req.session.csrf_tokens.indexOf(data.state) == -1) {
            res.send("Oups, state does not match !");
            return next();
        }
        // ... do whatever with data.access_token, data.expires_in, etc.
    });
});
```

Security concerns related to OAuth and our implementations

* Every calls to oauth.io is SSL encrypted (https)

* The received codes are single use and with a short expiration time, so that a third person cannot reuse a code

* The valid domains/url depend on the detail level. The user can restrict to a single url scheme/domain/port/path: more detailed the url is, smaller is the surface attack.

* The "state" parameter is now mandatory when doing server-side auth, to avoid CSRF exploit.

* The client-side/server-side (token/code) is decided in the app configuration, and not in the request.

* We do not store any access_token.

Even if none website is invulnerable:

* We have avoided url fragment leak (to get an access_token from a referer)

* We checked lots of CSRF/XSS potential security exploits and what we have done with Angular.js passed with success all tests

* and globally, the website is API based/driven, so its security is easier to manage.