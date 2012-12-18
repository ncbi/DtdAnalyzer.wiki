You can compare two dtds by entering the command, for example:

    dtdcompare test1.dtd test2.dtd report.html

This analyzes both DTDs, and generates an HTML file which gives a report of the differences.




Until the comparison function gets fully integrated (see [GitHub issue #5](https://github.com/NCBITools/DtdAnalyzer/issues/5)) it is still a bit tedious to run.  

Run it using two passes of the dtdanalyzer.  The first pass processes DTDv2, and the second pass does two things:  processes DTDv1, and then runs the comparison stylesheet.

Note that specifying the file locations is tricky.  The most sure-fire way is to specify the absolute paths, for now.  In the example below, substitute the path where you’ve put the dtdanalyzer (in the value for “-x”) and the path where you're currently working (in the value for “-P dtd2-loc”).

For Windows, this works:

    dtdanalyzer -s DTDv2.dtd DTDv2.daz.xml
    dtdanalyzer -s DTDv1.dtd ^
        -x C:\Path\To\DtdAnalyzer\xslt\compare-dtds.xsl ^
        -P dtd2-loc=file:///C:/Current/Working/DTDv2.daz.xml ^
        -P dtd1-name="DTD version 1" ^
        -P dtd2-name="DTD Version 2" > comparison-report.html

For Unix, the same thing would be:

    dtdanalyzer -s DTDv2.dtd DTDv2.daz.xml
    dtdanalyzer -s DTDv1.dtd \
        -x /path/to/DtdAnalyzer/xslt/compare-dtds.xsl \
        -P dtd2-loc=file:///current/working/DTDv2.daz.xml \
        -P dtd1-name="DTD version 1" \
        -P dtd2-name="DTD Version 2" > comparison-report.html

