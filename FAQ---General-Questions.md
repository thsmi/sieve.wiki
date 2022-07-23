## Nightly Build Artifacts

You can find the nightly builds here:
https://dev.azure.com/thsmi/sieve/_build

The build artifacts are a bit hard to discover. You can manually navigate through azure's web UI, by first select the build pipeline windows, linux, webextensions or macOS and then the build.

But instead you can also use the green check mark behind a commit.

For the latest build from he head, you find the check mark directly on landing page in the header:
![image](https://user-images.githubusercontent.com/2531380/180604555-1fd54645-a189-4799-9ec8-535270766471.png)

In case you want a specific commit e.g. from a a pull request you find it right there:

![image](https://user-images.githubusercontent.com/2531380/180604606-bcf9e98e-6896-474b-86e4-12b50d74ac34.png)

Clicking on this check mark will open the following dialog:

![image](https://user-images.githubusercontent.com/2531380/180604870-94f76173-b38c-4fea-97ec-22b49682c3d5.png)

Locate there the desired build variant and click on `Details`, this will open a new tab.

In this tab click on `View more details on Azure Pipelines`, which can be easily overseen:
![image](https://user-images.githubusercontent.com/2531380/180604949-edb3a502-132e-4601-ba4a-62617e3cf7ce.png)

It leads you directly to the build on azure pipelines. In the builds summary there is a field named `published` as illustrated below. A click on it will bring you to the downloads.

![image](https://user-images.githubusercontent.com/2531380/82618408-49fddc80-9bd3-11ea-9d37-30bf0461f344.png)

On the Published page move the mouse over the name, click on the three dots and chose `Download artifacts`.

![image](https://raw.githubusercontent.com/readonly24/images/main/2021-09-29_100628.png)


## Indentation Settings

The plain text editor is based on [CodeMirror](https://codemirror.net/) and thus the indentation settings a bit an non-intuitive.

* The "indentation width" describes how many indentation characters should be used.
* The "indentation policy" which character should be used for indentation
* The "tab width" describes how many "spaces" should be used to display a tab.

A common mistake is using the "indentation policy tabs" and setting both the "tab width" and the "indentation width" to the same value. 

Example: Both widths are set to four and the policy to tabs. Then each indentation will be 4 tabs characters and each of them is be rendered with an equivalent width of 4 spaces. Thus you end-up with the equivalent width of 16 spaces. Which is most likely not your intention. Instead you wanted the "indentation width" to be 1 tab character with an "tab width" of 4 spaces. So that you endup with an equivalent width of 4 spaces.

In case you use spaces as indentation policy everything is straight forward.
Example: Both widths are set to four and the policy to spaces. Then each indentation will be made of four space characters, at the same time tabs are rendered with an equivalent with of four spaces.

## Webhoster Supporting Sieve

If you are looking for a reliable webhoster which supports Sieve, then I can suggest for Europe [netcup](https://www.netcup.eu/).

With the following coupons you'll get 30% off
  * Webhosting 8000 (30% off) : 1929nc16332901730 
  * Webhosting 4000 (30% off) : 1928nc16332901690 
  * Webhosting 2000 (30% off) : 1927nc16332901490 
