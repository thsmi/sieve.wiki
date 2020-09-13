The application is based upon electron. It is standalone and ships with a JavaScript runtime as well as a Chrome browser. This makes it large but also removes all dependencies. It is completely independent from Thunderbird.

## App: Change Language

The app uses your operating system language by default.

You can override this via the command line argument "lang".

But keep in mind the language needs to be [supported by electron](https://www.electronjs.org/docs/api/locales)
and the [sieve application](https://crowdin.com/project/sieve).

In case the language is not supported it will fallback to english.

## App: macOS Builds

For the full story why you won't find any official macOS releases refer to [Issue #313](https://github.com/thsmi/sieve/issues/313).

The short story: Unless someone standup and contribute tested releases you have two choices. Either use an untested and unsupported nightly build artifact published in the azure cloud. Or Build it on your own.

### Nightly Build Artifacts

You can find the nightly builds here:
https://dev.azure.com/thsmi/sieve/_build

The build artifacts are a bit hard to discover. First select the build pipeline macOS. Then the build you want to download. In the builds summary tab there is a field named "published" as illustrated in the following screenshot. Clicking on this will lead you to the artifacts download page.

![image](https://user-images.githubusercontent.com/2531380/82618408-49fddc80-9bd3-11ea-9d37-30bf0461f344.png)

### Building Artifact

Follow the (build instructions)[https://github.com/thsmi/sieve/blob/master/BUILD.md]. Ensure the prerequisites are satisfied and run `gulp app:package-macos`.