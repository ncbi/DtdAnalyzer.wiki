This page has a detailed step-by-step instructions for a developer to follow to release a new version of the DtdAnalyzer package.

1.  Check out a fresh copy of the repository:

    ```$ git clone https://github.com/NCBITools/DtdAnalyzer.git```

2.  Build and run tests.

4.  Decide on version number, e.g., `0.8` (for something fairly major) or `0.8.12` (for mostly bug-fixes).

6.  Set the version number in `build.xml`

3.  Make sure the README.md is up-to-date with any important changes.  Under "Download the latest release ...", make sure it points to the download file URLs as they *will be*, after this release is uploaded to that area.

5.  Make sure that `ReleaseNotes.md` is complete, has the right version number and date, and contains a short summary of what's new.

6.  Build, and then add the newly created jar file to the repository.  For example:

    git add lib/DtdAnalyzer-0.2.jar

7.  Commit those changes, and then switch to the github pages branch:

    git commit -a -m "Update version number and release notes for next release"
    git push
    git checkout -b gh-pages origin/gh-pages

8.  Update the home page, index.html in the gh-pages branch.  At a minimum, update the links to the latest downloads.

9.  Copy the newly created .zip and .tar.gz files into the gh-pages download directory, and add them
    to the repository.

10.  Commit and push, and then switch back to the master branch:

    git commit -a -m "Update home page for next release"
    git push
    git checkout master

7.  Tag the repository with the new version number (“`v0.8`”):

    ```$ git tag -a v0.8 -m 'Tagging version 0.8'```

8.  Build the DtdAnalyzer-x.x.tar.gz and DtdAnalyzer-x.x.zip:

    ```$ ant zip tar```

9. Upload them to http://github.com/NCBITools/DtdAnalyzer/downloads.

10.  Push everything including the tag:

    ```$ git push --tags```

11.  Draft an announcement including:
    * Summary of changes (copied from Release notes)
    * Names of major contributors
    * Links to [downloads page](https://github.com/NCBITools/DtdAnalyzer/downloads), release notes (specific version, not "master"), [project page](https://github.com/NCBITools/DtdAnalyzer)

12.  Announce to (ideas):
    * [JATS list](http://www.mulberrytech.com/JATS/JATS-List/index.html)
    * NCBI news item
    * NCBI twitter feed
 
13. Announce on Twitter, Google Plus, etc.

14.  Update the version number in `build.xml` to the next development version: After `0.x` comes `0.x.1-dev`, after `0.x.y` comes `0.x.{y+1}-dev`

15. Start a new section in `ReleaseNotes.md` for the next version so that contributors can update it immediately as they commit changes

16. Update the index page in [the gh-pages branch](https://github.com/NCBITools/DtdAnalyzer/tree/gh-pages) with new version information, readme file, and download links (may be handled by a post-commit hook in the future).
