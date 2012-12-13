The `dtd2xml2json` command generates XSLT stylesheets that can convert XML instance documents into JSON format.  (See GitHub issue #33).  

See the [[dtd2xml2json usage]] page for detailed usage information (or enter the command `dtd2xml2json --help`).

The following is a block diagram illustrating how this works.  The DTD, which can contain special annotations, is used to generate an XSLT stylesheet.  That XSLT stylesheet is used to convert instance documents that conform to that DTD into JSON.

[[dtd2xml2json-diagram.png]]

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

Also in [sample2.dtd](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample2.dtd), we
tell the utility what to do with the &lt;ErrorList&gt; element, as follows:

    <!--~~ <ErrorList>
    This one is special because it can take any number of TermSet and/or OP
    children.  So it doesn't fit cleanly into either a JSON array or object.
    ~~json
    <object>
      <array name='"phrasesnotfound"' content='PhraseNotFound'/>
      <array name='"fieldsnotfound"' content='FieldNotFound'/>
    </object>
    ~~-->
    <!ELEMENT ErrorList (PhraseNotFound*, FieldNotFound*)>

This tells the tool that when it encounters an &lt;ErrorList&gt; element, it 
should convert it into a JSON object with two array children.  The first child
will have a member name "phrasesnotfound", and the content of that array will
be derived from the XML objects that match the XPath expression PhrasesNotFound.

With this definition, the following XML,

  <ErrorList>
    <PhraseNotFound>not found phrase #1</PhraseNotFound>
    <PhraseNotFound>not found phrase #2</PhraseNotFound>
    <FieldNotFound>not found field #1</FieldNotFound>
    <FieldNotFound>not found field #2</FieldNotFound>
  </ErrorList>

is converted into this JSON:

    "errorlist": {
        "phrasesnotfound": [
            "not found phrase #1",
            "not found phrase #2"
        ],
        "fieldsnotfound": [
            "not found field #1",
            "not found field #2"
        ]
    }

### sample3 - importing a custom stylesheet

[sample3.dtd](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample3.dtd)
illustrates how to add custom templates to handle situations that are more
complicated than can be handled by the DTD annotations.

Normally, as mentioned above, you would invoke the tool with the "--basexslt" 
command-line argument in order to tell it where the base stylesheet resides.
If you want to augment the auto-generated stylesheet with your own custom 
templates, then you can do this by setting the value of the "--basexslt"
argument to your custom stylesheet, and then, in that stylesheet, importing
the base.

So, for this example, you would run the tool with this command:

    dtd2xml2json -s sample3.dtd --basexslt sample3.xsl sample3-2json.xsl

Then, at the top of 
[sample3.xsl](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample3.xsl),
add:

    <xsl:import href="../../xslt/xml2json.xsl"/>

Of course, the relative path that you use will depend on where you put the
base stylesheet in your final deployment.

[sample3.xsl](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample3.xsl) 
defines a template for the &lt;TranslationStack&gt; element.  Therefore,
we need to tell the tool that it should not generate a template for this 
element, and that is done by adding the following annotation to the DTD:

    <!--~~ <TranslationStack>

    ~~json
    <ignore/>
    ~~-->
    <!ELEMENT TranslationStack ((TermSet|OP)*)>
        




## Limitations

This project is not intended to be a robust and comprehensive solution to the problem
of mapping any possible XML to clean JSON.  Here are some of the current limitations.

* We assume that the root element can be translated neatly into a JSON object.  That is, 
  it has element content and none of its kids can appear more than once.
* Any root element will never appear as a child of another element.