The `dtdanalzyer` and `dtddocumentor` tools recognize specially-formatted comments in the DTDs.  The main use-case for this is to allow DTD designers to embed documentation into the DTD itself, much like the conventions for Javadoc or the `<annotation>` element inside XML Schema Documents (XSD).  It can also be used for other purposes, like applying tags that have specific meaning to the downstream processes, or adding schematron rules to supplement the DTD.

## Example

The following example illustrates many of the features supported.  Note that the annotation text is in Markdown format.

    <!--~~ <split>
    Specifies the main ingredients of a banana split.
    Remember the following:
    * One banana,
    * Two banana,
    * Three banana,
    * Four.

    ~~ model
    Four bananas make a bunch and so do many more.

    ~~ tags
    root rock-group mess-of-fun

    ~~ examples
        <split>
          <banana instrument='guitar'>Fleegle</banana>
          <banana instrument='drums'>Bingo</banana>
          <banana instrument='bass'>Drooper</banana>
          <banana instrument='keyboard'>Snorky</banana>
        </split>
    ~~-->

    <!ELEMENT split (banana)*>

The comment documents the `<split>` element that is defined by the DTD.

## Comment structure and sections

In order to create an annotation that will be recognized by the tool, the comment must start with two tilde characters (i.e., the opening comment tag should be `<!--~~`). Everything following that opening tag, and up to the last double-tilde seen within the comment, is considered to be significant annotation.

Following the opening comment tag and on the same line, the user must insert an identifier that specifies the DTD object to which the annotation applies. In the example above, the annotation applies to the `<split>` element. Annotations can also be applied to the DTD as a whole, a single module (usually a file), an element, an attribute, a general entity, or a parameter entity.

Each annotation block is divided into separate sections. A section is introduced by a 
newline followed by two tildes and then a keyword that "names" the section. By default, 
the first section is implicitly defined to be of type "notes".

In the example for the `<split>` element, the "notes" section includes all the 
text up to and including the fourth bullet item in the list. Following that, 
the line `~~ model` introduces a new "model" section that contains a single 
line of text.

The current set of recognized annotation sections consists of:

notes: General notes about the element

model: Notes related to the content model of an element. In general, this is used to provide usage information.

tags: A list of tag keywords that are assigned to that object. These tags can then be used for grouping or filtering. For example, the tag "root" is used by default by the document generator to identify elements that can act as the root element of a document instance.

schematron: A list of assert and report Schematron rules. These are discussed in more detail below.

examples: A section allowing DTD authors to give examples showing proper usage of the item.

## Annotation processing

The DtdAnalyzer interprets the contents of each annotation section according to its type, and then inserts those contents into an <annotation> element in the output.

The notes, model, and examples sections are parsed as Markdown and converted into XHTML. The tags section, in contrast, is interpreted merely as a list of keywords. If an annotation section type is not recognized, then it is considered to be a section of documentation in either XHTML or Markdown format, and it will be either copied (if it is already XHTML) or converted into XHTML (if it is Markdown) and inserted into the output.

The default format for these annotations is XHTML, however, Markdown is preferred because
it is much more readable when looking at the source.  To use Markdown, you must first install
the excellent [pandoc](http://johnmacfarlane.net/pandoc/) tool, and put it in the *PATH* that
is available to the `dtdanalyzer` process.  Using the `-m` switch activates Markdown processing.

Markdown was designed to be easy to write and easy to read in its plain text format, while 
being convertible into valid XHTML.  Markdown is widely used, and among the lightweight 
markup languages, it is considered to look the most like plain text.

## Autolinking

Here is how you make links to other documentation pages:

* Element tags must be preceded with a backtick:  \`\<split> → <a href='el-split.html'>&lt;split></a>.
* Attribute:  @instrument → <a href='att-instrument.html'>@instrument</a>
* Parameter entity:  %banana.ent; → <a href='pe-banana.html'>%banana.ent;</a>
* General entity:  &fleegle-pic; → <a href='ge-fleegle-pic.html'>&fleegle-pic;</a>

To disable any of these, just precede them with a backslash. E.g. \\`&lt;split>, \\@Instrument, \\%banana.ent;, or \\&fleegle-pic;