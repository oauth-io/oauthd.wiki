In the <a href="Specs:-Provider's-configuration">Specs: Provider's configuration</a>, you can find a lot of defaults values and contractions. If you are not sure of one of them, you still can write it extended and let `npm test` tell you what you can compact (warnings).

If you want to see the full expended configuration, you can request **{api_path}**/providers/**{your provider name}**?extend=true

The main points are:
 - A <a href="Specs:-Provider's-configuration#request">{Request Object}</a> can be compacted as its __url__ string.
 - An url can be relative to the __url__ in the root object.
 - If no <a href="Specs:-Provider's-configuration#parameters">{Parameters Object}</a> is present, this will create a default client_id & client_secret key pair.
 - Take a look at the defaults values in <a href="Specs:-Provider's-configuration">Specs: Provider's configuration</a>, you don't need to add a field it if it is already the default one.

Moreover there also are defaults object. If this matches entirely, you can omit it. Here are the list of these objects:

* __oauth2.authorize.query__:
<pre>"query": {
    "client_id": "{client_id}",
    "response_type": "code",
    "scope": "{scope}",
    "redirect_uri": "{{callback}}",
    "state": "{{state}}"
}</pre>

* __oauth2.access_token.query__:
<pre>"query": {
    "client_id": "{client_id}",
    "client_secret": "{client_secret}",
    "redirect_uri": "{{callback}}",
    "grant_type": "authorization_code",
    "code": "{{code}}"
}</pre>

* __oauth2.request.headers__:
<pre>"headers": {
    "Authorization": "Bearer {{token}}"
}</pre>

* __oauth2.refresh__:
<pre>"query": {
    "client_id": "{client_id}",
    "client_secret": "{client_secret}",
    "grant_type": "refresh_token",
    "refresh_token": "{{refresh_token}}"
}</pre>