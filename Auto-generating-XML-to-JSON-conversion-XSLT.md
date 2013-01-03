The `dtd2xml2json` command generates XSLT stylesheets that can convert XML instance documents into JSON format.  (See GitHub issue #33).  

For specific reference information on the options available, see below, under "Detailed usage", or enter the command `dtd2xml2json --help`.

The following is a block diagram illustrating how this works.  The DTD, which can contain special annotations, is used to generate an XSLT stylesheet.  That XSLT stylesheet is used to convert instance documents that conform to that DTD into JSON.

[[dtd2xml2json-diagram.png]]

Test and example files are in [test/xml2json](/NCBITools/DtdAnalyzer/tree/master/test/xml2json).

A very simple, working example is given by the DTD [sample1.dtd](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample1.dtd) and the instance document [sample1.xml](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample1.xml).  You can generate an XSLT stylesheet from the DTD with the command:

    dtd2xml2json sample1.dtd -b ../../xslt/xml2json.xsl sample1-2json.xsl

Then, use the resulting XSLT to transform the XML instance document into JSON with the command:

    xsltproc sample1-2json.xsl sample1.xml

If the instance XML document looks like this:

    <?xml version="1.0"?>
    <!DOCTYPE Result SYSTEM "sample1.dtd">
      
    <Result>
      <DbList>
        <DbName>pubmed</DbName>
        <DbName>protein</DbName>
      </DbList>
      <DbInfo>
        <DbName>pubmed</DbName>
        <MenuName>PubMed</MenuName>
        <Description>PubMed bibliographic record</Description>
      </DbInfo>
    </Result>

Then this will produce the following JSON output:

    {
        "Result": {
            "DbList": [
                "pubmed",
                "protein"
            ],
            "DbInfo": {
                "DbName": "pubmed",
                "MenuName": "PubMed",
                "Description": "PubMed bibliographic record"
            }
        }
    }

Note how the tool is smart enough to turn the &lt;DbList> element into an array
and the &lt;DbInfo> element into an object.

## Specifying the location of the base XSLT

The generated stylesheet needs to import the base stylesheet 
[xslt/xml2json.xsl](/NCBITools/DtdAnalyzer/blob/master/xslt/xml2json.xsl).
Since the generated stylesheet might be moved to some other location and run from
there, the relative path to the base stylesheet might vary.  To accommodate this,
you can use the --basexslt (-b) command-line parameter to specify the full or relative
path to the base stylesheet, and this will be the URL used in the &lt;xsl:import&gt;
statement of the generated stylesheet.  The default value is "xml2json.xsl"; so,
for example, if you know that you will
deploy the generated stylesheet and the base stylesheet into the same directory,
you can omit this parameter:

     dtd2xml2json -s sample1.dtd sample1-2json.xsl

## Annotating the DTD

This tool uses [DtdAnalyzer-style structured annotations](Overview of DTD annotations), 
in special "json" 
sections, to augment the information in the DTD.  At the top-level, you should
supply a DTD annotation to define some configuration information, and to give
parameters that will be inserted at the top level of the JSON output.  For example,
the following tells the tool to use lowercase object member names by default 
(lcnames="true"), and defines two parameters ("type" and "version") that will be
inserted into the header of the JSON output (see sample2.dtd for an example of
this):

    <!--~~ !dtd
    ~~json 
      <json type='sample2' version='0.3'>
        <config lcnames='true' />
      </json>
    ~~-->

### Root element annotations

At least one element in the DTD must have the "root" tag, and that element can 
optionally have a json annotation indicating two additional bits of information:
"resulttype" and "version".  For example:

    <!--~~ <Result>
    This is the root element for a response.
    ~~ tags root
    ~~-->
    <!ELEMENT Result      (DbList,DbInfo?)>

### Default behavior

By default (in the absence of any json annotations in the DTD), 
the tool will examine the DTD and generate XSLT templates for each 
element and attribute that it knows how to deal with.  Here is the set of 
built-in rules: 
* Attributes are converted into JSON strings.
* Simple elements that have only text content and no attributes are converted 
  into JSON strings.
* Elements that have no attributes and one-to-many instances of only one type of
  child element are converted into JSON arrays.  The DbList element in sample1 
  is an example.
* Elements that have attributes and element children that all have different 
  names, and for which no child element can occur more than once, are converted 
  into JSON objects.  The DbInfo element in sample1 is an example of this.

If an element's content model doesn't fit any of these patterns, then the
tool will write a message to stderr, and no template will be generated.  For 
those elements, and any elements or attributes for which you want to override
the default behavior, you need to include annotations in the DTD.

[sample2.dtd](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample2.dtd) 
provides many examples of DTD annotations, and they are described below.

### Overriding the name for an object member

By default, when the generated stylesheet converts an XML element into a member
of a JSON object, it uses the lowercase version of the element name as the member
name.  In sample2.dtd, we override this behavior for the &lt;ERROR&gt; element by
adding the annotation:

    <!--~~ <ERROR>
    This element (tested in sample2a.xml) becomes a key-value pair, and the key is
    specified by the name attribute here.  By default, the key would be "error", but
    we want to preserve the all-uppercase "ERROR".  Note that the value of the name 
    attribute is an XPath expression, so it is enclosed in quotes.
    ~~json <json name='"ERROR"'/>
    ~~-->
    <!ELEMENT ERROR            (#PCDATA)>	<!-- .+ -->

With that annotation, if the instance document has, for example,

    <Result>
      <ERROR>Invalid db name specified: fleegle</ERROR>
    ....

Then the resultant JSON will look as follows.  Note the all-uppercase "ERROR".

    {
        "resulttype": "sample2",
        "version": "0.3",
        "ERROR": "Invalid db name specified: fleegle",
    ....

### Overriding the json type

By default, "simple" attributes and elements are converted into JSON strings.
You can override this behavior, and specify that it should be converted into
a number or a boolean.  The following annotation causes the &lt;Count> element
to be converted into a JSON number:

    <!--~~ <Count>
    Here we override the default type, indicating that this is a JSON number.
    ~~json <number/>
    ~~-->
    <!ELEMENT Count            (#PCDATA)>	<!-- \d+ -->

The following specifies that this element should be converted into a JSON
boolean value.

    <!--~~ <ProblemFound>
    ~~json <boolean/>
    ~~-->
    <!ELEMENT ProblemFound     (#PCDATA)> <!-- (TRUE|FALSE)  -->

The next example illustrates how to specify that an element should be converted
into a JSON array.  Note that the &lt;TranslationStack> element can take any
number of two element children, in any order.  This doesn't match either of the
simple content-model patterns described above for a JSON array or object, so the
tool doesn't know what to do with it.  The DTD designer can look at the child
elements TermSet and OP, and see that they are quite different.  So the container
&lt;TranslationStack> can be converted into a JSON array without loss of information.

    <!--~~ <TranslationStack>
    This one is special because it can take any number of TermSet and/or OP
    children, in any order.  So it doesn't fit cleanly into either a JSON array or object.
    Since we know that TermSet's will get converted to objects, and OP's will get
    converted to strings, we can just turn this into an array, without any loss of
    information.
    ~~json <array/>
    ~~-->
    <!ELEMENT TranslationStack ((TermSet|OP)*)>


Next is a more complicated example.  We tell the utility what to do with 
the &lt;ErrorList&gt; element, as follows:

    <!--~~ <ErrorList>
    This one is special because it can take any number of PhraseNotFound and/or FieldNotFound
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

## Customizing with a stylesheet

Sometimes the json annotations described above will not be adequate to
specify the exact structure of the desired JSON output.  You can write custom templates 
in an XSLT in order to handle those cases.

### Importing a custom stylesheet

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

    <xsl:import href="xml2json.xsl"/>

Of course, the relative path that you use will depend on where you put the
base stylesheet in your final deployment.

[sample3.xsl](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample3.xsl) 
defines a template for the &lt;TranslationStack&gt; element.  Therefore,
we need to tell the tool that it should not generate a template for this 
element, and that is done by adding the following annotation to the DTD:

    <!--~~ <TranslationStack>
    ~~json <ignore/>
    ~~-->
    <!ELEMENT TranslationStack ((TermSet|OP)*)>

The templates in sample3.xsl convert the &lt;TranslationStack> element into
a tree structure, looking like this:

    {
        "resulttype": "sample3",
        "version": "0.2",
        "translationstack":
            [
                "AND",
                [
                    "OR",
                    [
                        "OR",
                        {
                            "term": "\"neoplasms\"[MeSH Terms]",
                            "field": "MeSH Terms"
                        },
                        {
                            "term": "\"neoplasms\"[All Fields]",
                            "field": "All Fields"
                        }
                    ],
                    {
                        "term": "\"cancer\"[All Fields]",
                        "field": "All Fields"
                    }
                ],
                [
                    "RANGE",
                    {
                        "term": "2012/09/25[EDAT]",
                        "field": "EDAT"
                    },
                    {
                        "term": "2012/11/24[EDAT]",
                        "field": "EDAT"
                    }
                ]
            ]
    }

### Writing a custom stylesheet

Take a look at the utility templates and functions at the top of the base stylesheet
[xml2json.xsl](/NCBITools/DtdAnalyzer/blob/master/xslt/xml2json.xsl).  Your custom
templates should make use of these.  See 
[sample3.xsl](/NCBITools/DtdAnalyzer/blob/master/test/xml2json/sample3.xsl)
for an example.

## Limitations

This project is not intended to be a robust and comprehensive solution to the problem
of mapping any possible XML to clean JSON.  Here are some of the current limitations.

* We assume that the root element can be translated neatly into a JSON object.  That is, 
  it has element content and none of its kids can appear more than once.
* Any root element will never appear as a child of another element.

## Implementation notes

If, in the annotations, we have this:

    <!--~~ <ErrorList>
    ~~json
      <object>
        <number name='"count"' value='count(*)'/>
        <array name='"phrasesnotfound"' select='PhraseNotFound'/>
      </object>
    ~~-->

Then, in the generated XSLT we get this:

    <xsl:template match='ErrorList'>
      <xsl:param name="context" select='"unknown"'/>

      <o>
        <xsl:if test='$context = "object"'>
          <xsl:attribute name="name">
            <xsl:value-of select='np:translate-name()'/>
          </xsl:attribute>
        </xsl:if>
        <n name='{"count"}'>
          <xsl:value-of select='count(*)'/>
        </n>
        <a name='{"phrasesnotfound"}'>
          <xsl:apply-templates select='PhraseNotFound'>
            <xsl:with-param name='context' select='"array"'/>
          </xsl:apply-templates>
        </a>
      </o>
    </xsl:template>

Which produces this output:

    <o name='errorlist'>
      <n name='count'>2</n>
      <a name='phrasesnotfound'>
        <s>not found phrase #1</s>
        <s>not found phrase #2</s>
      </a>
    </o>