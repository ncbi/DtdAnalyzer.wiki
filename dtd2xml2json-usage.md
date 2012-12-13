`dtd2xml2json` generates an XSLT stylesheet from a DTD.  The stylesheet transforms instance XML documents into JSON format.

This utility is documented in the page [[Auto generating xml to json conversion xslt]].

Usage:

    dtd2xml2json [-d <xml-file> | -s <system-id> | -p <public-id>] [other options] [<out>]

All options have a short and a long form.   At least one option must be given that specifies
the DTD that is to be processed.

* -d,--doc *xml-file* - Specify an XML document used to find the DTD.  This could be just a "stub" file, that contains nothing other than the doctype declaration and a root element. This file doesn't need to be valid according to the DTD.
* -s,--system *system-id* - Use the given system identifier to find the DTD. This could be a relative pathname, if the DTD exists in a file on your system, or an HTTP URL.
* -p,--public *public-id* - Use the given public identifier to find the DTD.
  This would be used in conjunction with an OASIS catalog file.

Other possible options and arguments are:
* -h,--help - Print usage information and exit.
* -v,--version - Print version number and exit.
* -b,--basexslt *basexslt* - Path to the XSLT which will be imported by the
  output XSLT. Defaults to "../../xslt/xml2json.xsl".
* -c,--catalog *catalog-file* - Specify a file to use as the OASIS catalog, to
  resolve public identifiers.
* -t,--title *dtd-title* - Specify the title of this DTD. This will be
  output within a <title> element under the root &lt;declarations> element 
  of the output XML.
* -r,--roots *roots* - Specify the set of possible root elements for
  documents conforming to this DTD.  These elements will be tagged with a 
  'root=true' attribute in the output.  This will also cause the program to
  find those elements that are not reachable from
  this set of possible root elements, and to tag
  those with a 'reachable=false' attribute.  The
  argument to this should be a space-delimited list
  of element names.
* --docproc *cmd* - Command to use to process structured comments.
  This command should take its input on stdin, and
  produce valid XHTML on stdout.
* -m,--markdown - Causes structured comments to be processed as
  Markdown. Requires pandoc to be installed on the
  system, and accessible to this process. Same as
  "--docproc 'pandoc'".
* -P,--param *param=value* - Parameter name & value to pass to the XSLT.  You
  can use multiple instances of this option.