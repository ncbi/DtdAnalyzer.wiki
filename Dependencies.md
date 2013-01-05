## Runtime dependencies

The following jar files are required, and are already included in the `lib` directory 
of the project.  The script `getlibs.sh` is being maintained to download and
unpack these from scratch.

* [Apache Commons CLI](http://commons.apache.org/cli/), version 1.2:
commons-cli-1.2.jar 
* [Apache Commons IO](http://commons.apache.org/io/), version 2.4:
commons-io-2.4.jar
* [Apache xml-commons](http://xerces.apache.org/xml-commons/) resolver, 
version 1.2:  resolver.jar  
* [Saxon Home Edition](http://www.saxonica.com), version 9.4.0.6:
saxon9he.jar
* [Apache Xerces2 Java parser](http://xerces.apache.org/#xerces2-j), 
version 2.11.0:  xercesImpl.jar  and xml-apis.jar

For structured comments in Markdown format:

* [Pandoc](http://johnmacfarlane.net/pandoc/) is highly recommended.  The "-m" command-line 
  switch uses this.  You'll need to download and install it on your system following the 
  [installation instructions](http://johnmacfarlane.net/pandoc/installing.html).  You could 
  also substitute any other comment-processor that you want (even other formats), and use 
  the "--docproc" option to pass the command into `dtdanalyzer` or `dtddocumentor`.

## Development dependencies

In addition to the dependencies for running the tools, there may be others required for
development and testing.