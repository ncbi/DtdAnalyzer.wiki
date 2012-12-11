Here is a very preliminary page of documentation on the new (see issue #33) feature to allow you to use the DtdAnalyzer to generate XSLT stylesheets that can convert XML instance documents into JSON format.

Test and example files are in [test/xml2json](/NCBITools/DtdAnalyzer/tree/master/test/xml2json).

A very simple, working example is given by the DTD [sample1.dtd](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample1.dtd) and the instance document [sample1.xml](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample1.xml].  You can convert the DTD into an XSLT stylesheet with the command:

    dtd2xml2json -s sample1.dtd sample1-2json.xsl

Then, use the resulting XSLT to transform the instance into JSON with the command:

    xsltproc sample1-2json.xsl sample1.xml

If the instance XML document looks like this:

    <?xml version="1.0"?>
    <!DOCTYPE Result SYSTEM "sample1.dtd">
      
    <Result>
      <DbList>
        <DbName>pubmed</DbName>
        <DbName>protein</DbName>
        <DbName>nuccore</DbName>
        <DbName>nucleotide</DbName>
      </DbList>
      <DbInfo>
        <DbName>pubmed</DbName>
        <MenuName>PubMed</MenuName>
        <Description>PubMed bibliographic record</Description>
      </DbInfo>
    </Result>

Then this should produce the following output:

    {
        "resulttype": "sample1",
        "version": "0.2",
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

## Data flow

[[dtd2xml2json-diagram.png]]

## Specifying the location of the base XSLT

The generated stylesheet needs to import the base stylesheet 
[xslt/xml2json.xsl](/NCBITools/DtdAnalyzer/blob/master/xslt/xml2json.xsl).
Since the generated stylesheet might be moved to some other location and run from
there, the relative path to the base stylesheet might vary.  To accommodate this,
you can use the --basexslt command-line parameter to specify the full or relative
path to the base stylesheet, and this will be the URL used in the &lt;xsl:import&gt;
statement of the generated stylesheet.  For example, if you know that you will
deploy the generated stylesheet and the base stylesheet into the same directory,
you would use the following command to generate the XML-to-JSON stylesheet:

     dtd2xml2json -s sample1.dtd --basexslt xml2json.xsl sample1-2json.xsl

## Other sample / test files

The sample files here are progressively more interesting, and walking through them
should provide a tutorial on how to annotate the DTD to get the JSON output that you
want.

### sample2 - overriding the default translation

In [sample2.dtd](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample2.dtd), we 
override the default behavior of the tool in a couple of different ways.

By default, when the generated stylesheet converts an XML element into a member
of a JSON object, it uses the lowercase version of the element name as the member
name.  In sample2.dtd, we override this behavior for the &lt;ERROR&gt; element by
adding the annotation:

    <!--~~ <ERROR>
    This element (tested in sample2a.xml) becomes a key-value pair, and the key is
    specified by the name attribute here.  By default, the key would be "error", but
    we want to preserve the all-uppercase "ERROR".  Note that the value of the name 
    attribute is an XPath expression, so it is enclosed in quotes.
    ~~json
    <json name='"ERROR"'/>
    ~~-->
    <!ELEMENT ERROR            (#PCDATA)>	<!-- .+ -->

With that annotation, if the instance document has, for example,

    <Result>
      <ERROR>Invalid db name specified: fleegle</ERROR>
    ....

Then the resultant JSON will look like this:

    {
        "resulttype": "sample2",
        "version": "0.2",
        "ERROR": "Invalid db name specified: fleegle",
    ....



## Limitations

This project is not intended to be a robust and comprehensive solution to the problem
of mapping any possible XML to clean JSON.  Here are some of the current limitations.

* We assume that the root element can be translated neatly into a JSON object.  That is, 
  it has element content and none of its kids can appear more than once.
* Any root element will never appear as a child of another element.