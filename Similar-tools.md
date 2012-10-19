## [DTDInst](http://www.thaiopensource.com/relaxng/dtdinst/)
Part of trang.

## [DTDDoc](http://dtddoc.sourceforge.net/)

This is a very nice Java tool, in many ways similar to what we're trying to do here.  The biggest difference that I can see is that he doesn't do any intermediate format, so it's impossible to use the tool for anything other than documentation.  Nevertheless, the syntax of the annotations, and the resultant documentation, are very pretty!  Also nice is that he's made it into both an Ant task and a Maven plugin.  But, ironically, no shell scripts that I can see -- so it's not very friendly to those outside the Java community.

See also the [Sourceforge project page](http://sourceforge.net/projects/dtddoc/).

## [DTD to XML Schema tool](http://www.w3.org/2000/04/schema_hack/)

## [LiveDTD](http://www.sagehill.net/livedtd/)
Converts a DTD into a "live" version, which looks pretty much the same, but it is indexed, and all of the names are hyperlinks to the places in the DTD where those names are defined.  This kind of "syntax highlighting / view source" view might be a really nice addition.  Here's a [sample](http://www.sagehill.net/livedtd/html40loose/).

## [NekoDTD](http://people.apache.org/~andyc/neko/doc/dtd/index.html)

## [ODD](http://wiki.tei-c.org/index.php/ODD) 

ODD stands for "One Document Does it all", and is a TEI specification.  In particular, the ODD language lets you:

* Document constraints for a schema in an XML vocabulary that is mostly independent of any particular schema language (except that it uses RELAX NG to describe content models).
* Keep constraints, comments, and prose documentation together.
* Generate DTD, XSD, RELAX NG (compact and full) schemas
* Generate documentation in HTML, Word, PDF, and EPUB formats using the Roma tool.

## [perlSGML](http://savannah.nongnu.org/projects/perlsgml/)
By Earl Hood.  Not sure what the differences are between this and SGML::DTDParse.  I *think* this was an earlier incarnation, that got supplanted by the latter.

## [Perl SGML::DTDParse](http://search.cpan.org/~ehood/SGML-DTDParse-2.00/bin/dtdparse)
Also by Earl Hood.  On CPAN.  Here are some other links related to this:

* [Norm Walsh's page](http://nwalsh.com/perl/dtdparse/), which I believe has old, out-of-date info, prior to Earl Hood's involvement
* [Sourceforge project page](http://sourceforge.net/projects/dtdparse/)
* [Home page on sourceforge](http://dtdparse.sourceforge.net/) - last updated 2005