This page has a detailed step-by-step instructions for a developer to follow to release a new version of the DtdAnalyzer package.

1.  Check out a fresh copy of the repository:

    ```$ git clone https://github.com/NCBITools/DtdAnalyzer.git```

2.  Build and run tests.

3.  Decide on version number, e.g., `0.8` (for something fairly major) or `0.8.12` (for mostly bug-fixes).

4.  Make sure that `RELEASE_NOTES.md` is complete, has the right version number and date, and contains a short summary of what's new.

5.  Set the version number in `build.xml`

6.  After committing the changes above, tag the repository with the new version number (“`v0.8`”):

    ```$ git tag -a v0.8 -m 'tagging version 0.8'```

7.  Build the DtdAnalyzer-x.x.tar.gz and DtdAnalyzer-x.x.zip:

    ```$ ant zip tar```

8. Upload them to http://github.com/NCBITools/DtdAnalyzer/downloads.

9.  Push everything including the tag:

    ```$ git push --tags```

10.  Draft an announcement including:
    * Summary of changes (copied from Release notes)
    * Names of major contributors
    * Links to [downloads page](https://github.com/NCBITools/DtdAnalyzer/downloads), release notes (specific version, not "master"), [project page](https://github.com/NCBITools/DtdAnalyzer)

11.  Announce to (ideas):
    * [JATS list](http://www.mulberrytech.com/JATS/JATS-List/index.html)
    * NCBI news item
    * NCBI twitter feed
 
12. Announce on Twitter, Google Plus, etc.

13.  Update the version number in `build.xml` to the next development version: After `0.x` comes `0.x.1-dev`, after `0.x.y` comes `0.x.{y+1}-dev`

14. Start a new section in `RELEASE_NOTES.md` for the next version so that contributors can update it immediately as they commit changes

