In case you are planning yo use HTTPS proxying (running `mockpy start -x`) you will need to install the certificates.

The easiest way to install the certificates is to visit `http://mockpycerts.com` or `http://mitm.it`. Visiting those links will present a web page that facilitates installing the certificates on all the different client machines.

![img](http://mitmproxy.org/doc/certinstall-webapp.png)

Since mockpy uses `mitmproxy`, please refer to [About Certificates](http://mitmproxy.org/doc/certinstall.html) from mitm for detailed info.

Alternatively you can stop HTTPS proxying by running `mockpy start -x --no-https`