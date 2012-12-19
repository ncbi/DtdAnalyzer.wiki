This page has a detailed step-by-step instructions for a developer to follow to release a new version of the DtdAnalyzer package.

1.  From our working repository, build and run tests, and make sure it's in sync with the
  GitHub remote.

1.  Move this working repository out of the way, and clone a fresh writable copy of the 
  repository; for example,

    ```
    $ mv DtdAnalzyer DtdAnalyzer.save
    $ git clone https://Klortho@github.com/NCBITools/DtdAnalyzer.git
    ```

4.  Decide on version number, e.g., `0.8` (for something fairly major) or `0.8.12` 
  (for mostly bug-fixes).

5.  Set the version number in `build.xml`

3.  Make sure the README.md is up-to-date with any important changes.  Under "Download 
  the latest release ...", make sure it points to the download file URLs as they 
  *will be*, after this release is uploaded to that area.

5.  Make sure that `ReleaseNotes.md` is complete, has the right version number and 
  date, and contains a short summary of what's new.

6.  Do a full build, with the command `ant`.  Make sure this builds the zip files.

7.  Commit those changes, save the newly created zip files, and then switch to the github pages branch:

    ```
    $ git commit -a -m "Update version number and release notes for next release"
    $ git push
    $ mv DtdAnalyzer-*.tar.gz DtdAnalyzer-*.zip ..
    $ git checkout -b gh-pages origin/gh-pages
    ```

8.  Update the home page, index.html in the gh-pages branch.  At a minimum, update 
  the links to the latest downloads.

9.  Copy the newly created .zip and .tar.gz files into their final destinations.
  [After trying to keep them in the gh-pages download directory, I don't think this will
  work.  It would mean the repository would grow out of control.]

10.  Commit and push, and then switch back to the master branch:

    ```
    $ git commit -a -m "Update home page for next release"
    $ git push
    $ git checkout master
    ```

11. Try it out from the zip files, downloaded from the buttons 
    in the DtdAnalyzer home pages.

12.  Tag the repository with the new version number (“`v0.8`”):

    ```
    $ git tag -a v0.8 -m 'Tagging version 0.8'
    ```

10.  Push that tag:

    ```
    $ git push --tags
    ```

12.  Announce to (ideas):
    * [JATS list](http://www.mulberrytech.com/JATS/JATS-List/index.html)
    * xml-dev list
    * Google plus
    * Twitter
 
14.  Update the version number in `build.xml` to the next development version: After `0.x` comes `0.x.1-dev`, after `0.x.y` comes `0.x.{y+1}-dev`

15. Start a new section in `ReleaseNotes.md` for the next version so that contributors can update it immediately as they commit changes
