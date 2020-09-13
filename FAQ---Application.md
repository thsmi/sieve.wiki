The application is based upon electron. It is standalone and ships with a JavaScript runtime as well as a Chrome browser. This makes it large but also removes all dependencies. It is completely independent from Thunderbird.

## App: Change Language

The app uses your operating system language by default.

You can override this via the command line argument "lang".

But keep in mind the language needs to be [supported by electron](https://www.electronjs.org/docs/api/locales)
and the [sieve application](https://crowdin.com/project/sieve).

In case the language is not supported it will fallback to english.

## App: macOS Builds

If you are a macOS user you need to (build)[https://github.com/thsmi/sieve/blob/master/BUILD.md] it on your own. Follow the prerequisites and run `gulp app:package-macos`.

Currently on the Azure Pipeline is commented as it fails in the final packaging step. It is most likely easy to fix. But you need to debug it on a macOS as the very same code works without issues on a windows and linux machine. See [Issue #312](https://github.com/thsmi/sieve/issues/313) for more details.

I don't own a mac, which means I can neither test, debug aw well as support macOS builds.

So there won't be any macOS builds unless someone steps up, fixes the build pipeline and provides tested builds for releases.

If you are using Sieve on macOS to manage your mailbox filters, consider contributing.