# DIY Security

By default, the app runs on HTTP on `localhost`. This is fine if you are
connecting on the same computer that the server is running on. But, if you want
to open it up to other connections (such as on your phone), you will exposed to
others messing with your files or connection.

The best way to go about this is to set up a reverse proxy with a self-signed
HTTPS certificate. But, that requires a level of expertise or dedication that
many people may not have (and is probably overkill for running on a home network
and defending against roommates who probably don't care).

So, I have included a few features to make things somewhat secure against
roommates and other non-experts. **Please understand:** these are not perfect.
These will not stop dedicated attackers. These will stop unmotivated, and
unskilled attackers (like a bicycle lock)

**Note:** All of these features are disabled by default. If you are going down
the more advanced route of reverse proxies and etc., then you can ignore
everything here.

## Self-signed HTTPS

Add the `--ssl_adhoc` argument to generate an HTTPS certificate on the fly every
time the application is launched. This will encrypt your connection to the
server, and prevent people from intercepting and reading what you are up to. 

Note that your browser will give you an ominous warning every time you connect.
That can't be helped. Just ignore it.

This is somewhat inferior to having a reverse proxy with its own certificate,
and installing yourself as an authority on all your devices, but it takes
substantially less effort and expertise :)

## Custom password

Adding the `--password "raspberry"` option will require everyone who connects to
enter `raspberry` before they can do anything.

The password is not hashed/salted, there is no protection against brute forcing
(beyond just making a strong password), and if you are using HTTP, then anyone
can in theory see the password with a man in the middle attack. So, it is
recommended you couple this with `--ssl_adhoc`.
