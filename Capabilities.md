"Manage sieve" and "Sieve" are both open standards published as RFC by the IETF.

## Manage Sieve

Manage Sieve is a protocol for remotely managing sieve scripts on a server.

The protocol itself is specified in:
* [A Protocol for Remotely Managing Sieve Scripts (RFC 5804)](https://wiki.tools.ietf.org/html/rfc5804).

Currently supported authentication mechanisms are:
* [SASL Plain](https://tools.ietf.org/html/rfc4616)
* [SASL SCRAM SHA1](https://tools.ietf.org/html/rfc5802)
* [SASL SCRAM SHA256](https://tools.ietf.org/html/rfc7677)
* [SASL SCRAM SHA512](https://tools.ietf.org/html/rfc7677)
* SASL Login - Deprecated
* ~SASL CRAM MD5~ - [Deprecated](https://www.gnu.org/software/gsasl/manual/html_node/CRAM_002dMD5.html) and removed since in 0.6.0

Other authentication mechanisms may be added by request.

## Sieve

Sieve is a filter language run directly on the mail server whenever an new message arrives.

All implementations are required to support the basic command set as specified in:
* [Sieve: An Email Filtering Language (RFC 5228)](https://tools.ietf.org/html/rfc5228)


The server may provide additional language extensions to a client. Currently the following extensions are supported.

* [Sieve Email Filtering: Body Extension (RFC5173)](https://tools.ietf.org/rfc/rfc5173)
* [Sieve Extension for Converting Messages before Delivery (RFC6558)](https://tools.ietf.org/rfc/rfc6558.txt)
* [Sieve Extension: Copying Without Side Effects (RFC3894)](https://tools.ietf.org/rfc/rfc3894.txt)
* [Sieve Email Filtering: Date and Index Extensions (RFC5260)](https://tools.ietf.org/rfc/rfc5260.txt)
* [Sieve Email Filtering: Detecting Duplicate Deliveries (RFC7352)](https://tools.ietf.org/rfc/rfc7352.txt)
* [Sieve Email Filtering: Editheader Extension (RFC5293)](https://tools.ietf.org/rfc/rfc5293.txt)
* [Sieve Email Filtering: Environment Extension (RFC5183)](https://tools.ietf.org/rfc/rfc5183.txt)
* [Sieve Email Filtering: Imap4flags Extension (RFC5232)](https://tools.ietf.org/rfc/rfc5232.txt)
* [Sieve Email Filtering: Include Extension (RFC6609)](https://tools.ietf.org/rfc/rfc6609.txt)
* [The Sieve Mail-Filtering Language -- Extensions for Checking Mailbox Status and Accessing Mailbox Metadata (RFC5490)](https://tools.ietf.org/rfc/rfc5490.txt)
* [Sieve Email Filtering: Extension for Notifications (RFC5435)](https://tools.ietf.org/rfc/rfc5435.txt)
* [Sieve Email Filtering: Regular Expression Extension (draft-ietf-sieve-regex-01)](https://tools.ietf.org/id/draft-ietf-sieve-regex-01.txt)
* [Sieve Email Filtering: Reject and Extended Reject Extensions (RFC5429)](https://tools.ietf.org/rfc/rfc5429.txt)
* [Sieve Email Filtering: Relational Extension (RFC5231)](https://tools.ietf.org/rfc/rfc5231)
* [Sieve Email Filtering: Spamtest and Virustest Extensions (RFC5235)](https://tools.ietf.org/rfc/rfc5235.txt)
* [Sieve Email Filtering: Regular Expression Extension (draft-ietf-sieve-regex-01)](https://tools.ietf.org/id/draft-ietf-sieve-regex-01.txt)
* [Sieve Email Filtering: Subaddress Extension (RFC5235)](https://tools.ietf.org/rfc/rfc5233.txt)
* [Sieve Email Filtering: Vacation Extension (RFC5230)](https://tools.ietf.org/rfc/rfc5230.txt)
* [Sieve Vacation Extension: "Seconds" Parameter (RFC6131)](https://tools.ietf.org/rfc/rfc6131.txt)
* [Sieve Email Filtering: Variables Extension (RFC5229)](https://tools.ietf.org/rfc/rfc5229.txt)
* [Sieve Email Filtering: Invoking External Programs (spec-bosch-sieve-pipe)](https://hg.rename-it.nl/pigeonhole-0.2-sieve-pipe/raw-file/tip/doc/rfc/spec-bosch-sieve-pipe.txt)

Keep in mind the server needs to support and actively advertise the extension via the capabilities before it can be used by the client.

Most servers support only a tiny subset of the extensions above.