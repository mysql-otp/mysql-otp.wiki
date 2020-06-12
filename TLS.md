Support for SSL/TLS was added in MySQL/OTP version 1.3.

Options passed as `{ssl, SslOptions}` to `mysql:start_link/1` are forwarded to the `ssl` library in Erlang/OTP, with the following modifications:

* `{verify, verify_peer}` is added by default, if not given. This options makes the client check the following in the server's certificate:
  * Check that the certificate is signed by a trusted certification authority (CA), so `{cacerts, CaCerts}` or `{cacertfile, CaCertFile}` should also be given.
  * Check that the certificate belongs to the hostname or the IP used to connect to the server. These identities are checked in subjectAltName in the certificate. This check secures against man-in-the-middle attacks. You need to provide the option `{server_name_indication, Sni}` where `Sni` typically is the host name used in `mysql:start_link/1`.
* In the next version of MySQL/OTP, the `{server_name_indication, Sni}` option will be added automatically (unless explicitly specified) and taken from the `host` option passed to `mysql:start_link/1`.
* `{versions, [tlsv1]}` is added by default. To allow TLS 1.1, 1.2 or 1.3, the `versions` option has to be given explicitly, e.g. `{versions, ['tlsv1.1', 'tlsv1.2', 'tlsv1.3']}`. (This will probably change in future MySQL/OTP versions.)

The identity check can be disabled by passing `{server_name_indication, disable}`.

To disable the certificate checking completely, including the chain of trust, pass `{verify, verify_none}`. This may be useful for testing, but is not recommended otherwise.