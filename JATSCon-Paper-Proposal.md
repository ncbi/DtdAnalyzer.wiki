_Here's where we can collaborate on a paper proposal for presenting this project at [JATSCon 2012]
(http://jats.nlm.nih.gov/jats-con/) (October 16 & 17, 2012).  Deadline for the submission is Friday, May 18, 
and the submission form is [here](http://jats.nlm.nih.gov/jats-con/forms/Submissions.html)._

## Title

**DtdAnalyzer - a tool for analyzing DTDs**

## Brief Description

> (200-word description of your paper, mentioning the key topic(s) or findings. This will be the basis of 
> the paper's description in the conference program.)

This paper describes an open-source Java/XSLT application that allows users to analyze and manipulate XML DTDs.  The application can be used to generate reference documentation, create reports comparing two DTDs, 
and convert DTDs into Schematron.  [DH wrote: ... and to automatically scaffold conversion scripts.  What does this mean?]

The DtdAnalyzer tool has been used at the National Center for Biotechnology Information (NCBI), a part of 
the National Library of Medicine, for a number of years, to help maintain the suite of NLM DTDs, and to develop new conversion applications. NCBI has recently decided to release it as a 
self-contained application and to move its development onto GitHub (https://github.com/Klortho/DtdAnalyzer).
 
The heart of the tool is a Java application which converts a DTD into an XML representation, including
all the element, attribute, and entity declarations contained inside the DTD.  Additionally, DTDs can be
annotated with specially-formatted comments which are recognized by this converter, and these annotations
and delivered in the XML output.

The resulting XML can be transformed to create many useful outputs.

## Abstract/Summary

> (Detailed description of your paper/proposal. This description must be long enough, 
> and detailed enough, that the peer reviewers will be able to evaluate the fit of your 
> topic in the conference as a whole and your qualifications to speak on this topic.)

NCBI has developed XSLT scripts that operate on the XML output of the DTD converter, to support three important use cases:

* Documentation - End users often lack the technical expertise to read DTDs, particularly when the schema 
has been highly modularized. NCBI uses the DtdAnalyzer to create an HTML representation of a DTD, so that 
the content model can be visualized in a web browser. Annotations entered into the DTD appear on the web 
page with the content model, thus providing usage and semantic information.  For example, see the TaxPub 
documentation, hosted on SourceForge:  http://taxpub.sourceforge.net/taxpub-doc/related-object.html.

* DTD Comparison - More recently, we have developed XSLT that will aid in the comparison of XML files 
generated from two different DTDs. For example, this could be used to produce a summary of the differences 
between two different versions of a DTD, or the differences between the original JATS files and an extension 
of JATS.
* Schematron Validation - We have also developed XSLT that will create a Schematron validation file from 
the DTD XML, which can be used to test any document for compliance with the DTD rules. The Schematron file 
provides useful pattern matching and meaningful error reporting.

These tools are extremely useful in their own right, and are just some of the potential uses for the 
DtdAnalyzer tool.

## Related Info

> (Any related information you would like to provide to the conference committee as they select 
> papers for the conference.)