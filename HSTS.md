
## HTTP Strict Transport Security

HSTS is a web security policy mechanism which helps to protect websites
against protocol downgrade attacks and cookie hijacking. It allows web servers 
to declare that web browsers (or other complying user agents) should only interact 
with it using secure HTTPS connections, and never via the insecure HTTP protocol.
You can read more about HSTS [**here**](https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security)

<dl>
    <dt>How is it implemented in React-PWA</dt>
    <dd>
        In <code>src > config > config.js</code> it is enabled by default.
        When the domain is <em>https</em> it will work and 
        wont work when domain is on <em>http</em>. If the developer wants to 
        disable it just use <code>enabled: false</code> in the following code. 
    </dd>
</dl>

```javascript
...
hsts: {
    enabled: true,
    // mageAge: Must be at least 18 weeks to be approved by Google, but we are setting it to 1 year
    maxAge: 31536000,
    // Must be enabled to be approved by Google
    includeSubDomains: true,
    preload: false,
},
...
```