This page has a detailed step-by-step instructions for a developer to follow to release a new version of the DtdAnalyzer package.

1.  Make sure the README.md is up-to-date with any important changes.  (Don't worry about
  the version numbers.)

2.  Make sure that `ReleaseNotes.md` has all the new features, enhancements, etc.

3.  Decide on version number, e.g., `0.8` (for something fairly major) or `0.8.12` 
  (for mostly bug-fixes) and then run 

    ```
    script/fixversion.pl <version>
    ```

5.  Commit and push.

6.  [Optional, if you think there might be a lot of cruft in your working directory.]
  Move your working repository out of the way, and clone a fresh writable copy of the 
  repository; for example,

    ```
    $ mv DtdAnalzyer DtdAnalyzer.save
    $ git clone https://Klortho@github.com/NCBITools/DtdAnalyzer.git
    ```

7.  Do a full build, with the command `ant`.  Make sure this builds the zip files.  Check the size of the zip files to make sure they are sane (~5 Meg).

8.  Run `script/push-website.pl`

9. Try it out from the zip files, downloaded from the buttons 
  in the DtdAnalyzer home pages.

10.  If that works, then push the website to production.

11.  Tag the repository with the new version number (“`v0.8`”), and push that tag:

    ```
    $ git tag -a v0.8 -m 'Tagging version 0.8'
    $ git push --tags
    ```

12.  Run `script/fixversion.pl dev` to set append "-dev" to the version number.

13.  Commit and push that, one last time.

14.  Announce to (ideas):
    * [JATS list](http://www.mulberrytech.com/JATS/JATS-List/index.html)
    * xml-dev list
    * Google plus
    * Twitter
 
