`dtddocumentor` produces HTML documentation from a DTD.  Basic usage is:

    dtddocumentor [-d *xml-file* | -s *system-id* | -p *public-id*] [*other-options*]

All options have a short and a long form.   At least one option must be given that specifies
the DTD that is to be processed.

* -s, --system *system-id* - Use the given system identifier to find the DTD.  This could
  be a relative pathname, if the DTD exists in a file on your system, or an HTTP URL.
* -d, --doc *xml-file* - Specify an XML file used to find the DTD.  This could be just a "stub"
  file, that contains nothing other than the doctype declaration and a root element.  This
  file doesn't need to be valid according to the DTD.
* -p, --public *public-id* - Use the given public identifier to find the DTD.  This would
  be used in conjunction with an OASIS catalog file.

Other options and arguments are:
* -h,--help - Print usage information and exit.
* --dir - Specify the directory to which to write the output files.
* -c, --catalog *catalog-file* - Specify a file to use as the OASIS catalog, 
  to resolve system and public identifiers
* -t, --title *dtd-title* - Specify the title of this DTD. This will be
  output within a `<title>` element under the root `<declarations>` element of 
  the output XML.
* -r,--roots *roots*  the set of possible root elements for conforming to this 
  DTD.  These elements will be tagged with a 'root=true' attribute in the output.  
  This will also cause the program to find those elements that are not reachable 
  from this set of possible root elements, and to tag those with a 
  'reachable=false' attribute.  The argument to this should be a space-delimited 
  list of element names.
* --docproc *cmd* - Command to use to process structured comments.  This command 
  should take its input on stdin, and produce valid XHTML on stdout.
* -m,--markdown - Causes structured comments to be processed as Markdown. 
  Requires pandoc to be installed on the system, and accessible to this process. 
  Same as `--docproc pandoc`.
* -P,--param *param=value* - Parameter name & value to pass to the XSLT.  You
  can use multiple instances of this option.
* --css *file*  - Specify a css file to add to each HTML.  Defaults to dtddoc.css.
* --js *file* - Specify a javascript file to add to each HTML. Defaults to expand.js.
* --include *files* - Allows you to specify any number of additional CSS and/or 
  JS files.  This should be a space-delimited list.
* --nosuffixes - If this option is given, it prevents the documentor from adding 
  suffixes to output filenames.  By default, these are added to prevent problems 
  on Windows machines when filenames differ only by case (for example, 
  "leftarrow.html" and "LeftArrow".html).
* --exclude *elems* - List of elements that should be excluded from the 
  documentation.  This should be space-delimited.
* --exclude-except *elems* - List of exceptions to the elements that should be
  excluded.
