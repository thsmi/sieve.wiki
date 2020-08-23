Noteworthy information and often asked Questions about the Sieve Filter Language.

## Sieve: Newline Sequence

Occasionally Linux users get confused about the line breaks in sieve script.

Sieve, like almost all other internet protocols (http, imap, ...), uses a two character newline sequence CRLF. This sequence dates back to DEC and is also used on Windows. Unix/Linux use a single LF mostly due to historic reasons.

[RFC5228 - Sieve](https://tools.ietf.org/html/rfc5228) defines:

```
2.2.  Whitespace

   Whitespace is used to separate tokens.  Whitespace is made up of
   tabs, newlines (CRLF, never just CR or LF), and the space character.
   The amount of whitespace used is not significant.

[...]

8.1.  Lexical Token

   [...]

   Blanks, horizontal tabs, CRLFs, and comments ("whitespace") are
   ignored except as they separate tokens.  Some whitespace is required
   to separate otherwise adjacent tokens and in specific places in the
   multi-line strings.  CR and LF can only appear in CRLF pairs.

```

Using single newlines is illegal syntax in sieve scripts and has to be rejected by the server. Thus exported scripts may look strange if you open them in a text editor on macOS or Linux. This is not a bug.
