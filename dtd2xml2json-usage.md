Here is a very preliminary page of documentation on the new (see issue #33) feature to allow you to use the DtdAnalyzer to generate XSLT stylesheets that can convert XML instance documents into JSON format.

Test and example files are in test/xml2json.

A very simple, working example is given by the DTD sample1.dtd and the instance document sample1.xml.  You can convert the DTD into an XSLT stylesheet with the command:

    dtd2xml2json -r Result -s sample1.dtd sample1-2json.xsl

Then, use the resulting XSLT to transform the instance into JSON with the command:

    xsltproc sample1-2json.xsl sample1.xml

This should produce the following output:

    {
        "version": "0.1",
        "resulttype": "",
        "dblist": [
            "pubmed",
            "protein",
            "nuccore",
            "nucleotide"
        ],
        "dbinfo": {
            "dbname": "pubmed",
            "menuname": "PubMed",
            "description": "PubMed bibliographic record"
        }
    }