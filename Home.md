# Resume YouTube Subs extension wiki

For general details on the extension see [`README.md`](../../blob/main/README.md).

## Release instructions

Step by step instructions how to release the [Resume YouTube Subs](https://github.com/michael-schaller/resume-youtube-subs) Chrome extension.

1) The release instructions assume that the [`git`](https://git-scm.com/) tool is already installed and that you already have a local clone of the [`resume-youtube-subs` Chrome extension source code](https://github.com/michael-schaller/resume-youtube-subs).

1) Install the [`jq`](https://jqlang.github.io/jq/) tool. This only needs to be done once.  
   Under [Ubuntu](https://ubuntu.com)/[Debian](https://www.debian.org)/[Mint](https://linuxmint.com) Linux you can install it by running:

   ```shell
   sudo apt install jq
   ```

1) Change the working directory of your shell to the main directory of the extension code (the directory with `manifest.json`).

   Note: All commands are intended for the Bash shell under Linux.

1) Double check that there are no newer upstream commits.

   ```shell
   git pull origin
   ```

1) Double check files for remaining TODOs that should be resolved as part of this release.

   ```shell
   grep -rInH --exclude-dir=.git TODO .
   ```

1) Test the extension multiple times over the course of several days for each supported configuration.  

   Note #1: Don't forget to reload the locally unpacked extension (the one with the `Dev` badge).
   
   Note #2: Don't forget to check the console logs for warnings and errors for both the service worker and content script. The service worker console logs can be accessed from the extension page under `Inspect views`. The content script console logs can be accessed by opening Chrome's DevTools on the YouTube subscriptions page opened by the extension (usually by pressing `F12` on page load). The console messages can then be filtered on the left side to only show the `content_script.js` messages.

   The supported configurations are:

   1) Chrome stable + The YouTube subscriptions page in grid view.
   1) Chrome stable + The YouTube subscriptions page in list view.

1) Make sure the documentation is up to date. Double check the following files:

   1) `README.md`
   1) [Wiki](https://github.com/michael-schaller/resume-youtube-subs/wiki)

1) Increase the extension version in `manifest.json`. The version number adheres to the [semantic versioning rules](https://semver.org/).

1) Review and commit the changes after double checking that all new files (if there are any) are actually included in the commit(s).

   ```shell
   git status
   ```

   ```shell
   git diff --cached
   ```

   ```shell
   git commit
   ```

1) Tag `HEAD` commit with the new version from `manifest.json`.

   ```shell
   version=$(jq -r '.version' manifest.json) && git tag -a -m "${version} release" "v${version}" HEAD
   ```

1) Push commit(s) and new version tag upstream.

   ```shell
   git push origin && git push origin --tags
   ```

1) Create a zip archive of the extension for the upload to the Chrome Web Store.

   Note: The zip archive will be created in the parent directory.

   ```shell
   version=$(jq -r '.version' manifest.json) && git archive -o "../resume-youtube-subs-${version}.zip" -9 "v${version}"
   ```

1) Publish update

   1) Go to the [Chrome Web Store Developer Dashboard](https://chrome.google.com/webstore/devconsole).
   1) Click on `Items` (left side panel).
   1) Click on the existing `Resume YouTube Subs` extension item.
   1) Click on `Package` (left side bar).
   1) Click on `Upload new package` and upload the new zip archive.
   1) Review `Store listing` (left side bar) and use use the `Preview` (overflow menu next to `Submit for review`).
   1) `Save draft` and `Submit for review`.

1) Once the update of the extension is approved double check that the update actually is published.
