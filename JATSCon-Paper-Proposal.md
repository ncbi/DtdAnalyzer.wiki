_Here's where we can collaborate on a paper proposal for presenting this project at [JATSCon 2012]
(http://jats.nlm.nih.gov/jats-con/) (October 16 & 17, 2012).  Deadline for the submission is Friday, May 18, 
and the submission form is [here](http://jats.nlm.nih.gov/jats-con/forms/Submissions.html)._

_Submitted [this version](https://github.com/Klortho/DtdAnalyzer/wiki/JATSCon-Paper-Proposal/abdc95c47a88c25c913fbe5be33f96ba39ccb314) on Friday, May 18._

## Title

**DtdAnalyzer - a tool for analyzing and manipulating XML DTDs**

## Brief Description

> (200-word description of your paper, mentioning the key topic(s) or findings. This will be the basis of 
> the paper's description in the conference program.)

This paper describes an open-source Java/XSLT application that allows users to analyze and manipulate XML DTDs.  The application can be used to generate reference documentation, create reports comparing two DTDs, 
convert DTDs into Schematron, and to automatically scaffold conversion scripts.

The DtdAnalyzer tool has been used at the National Center for Biotechnology Information (NCBI), a part of 
the National Library of Medicine, for a number of years, to help maintain the suite of NLM DTDs, and to develop new conversion applications. NCBI has recently decided to release it as a 
self-contained application and to move its development onto GitHub (https://github.com/Klortho/DtdAnalyzer).
 
The heart of the tool is a Java application which converts a DTD into an XML representation, including
all the element, attribute, and entity declarations contained inside the DTD.  Additionally, DTDs can be
annotated with specially-formatted comments which are recognized by this converter, and these annotations
are delivered in the XML output.

The resulting XML can be transformed to create many useful outputs, and a basic set of those transformation stylesheets, as described above, are included with this tool.

## Abstract/Summary

> (Detailed description of your paper/proposal. This description must be long enough, 
> and detailed enough, that the peer reviewers will be able to evaluate the fit of your 
> topic in the conference as a whole and your qualifications to speak on this topic.)

NCBI has developed XSLT stylesheets that operate on the XML output of the DTD converter, to support 
four important use cases:

* Documentation. End users often lack the technical expertise to read DTDs, particularly when the schema 
has been highly modularized. NCBI uses the DtdAnalyzer to create an HTML representation of a DTD, so that 
the content model can be visualized in a web browser. Annotations entered into the DTD appear on the web 
page with the content model, thus providing usage and semantic information.  For example, see the TaxPub 
documentation, hosted on SourceForge:  http://taxpub.sourceforge.net/taxpub-doc/related-object.html.

* Comparison and Analysis. The DTDAnalyzer can produce human-readable reports that pinpoint differences 
between two closely-related schemas.  These reports are useful when extending or subsetting XML 
vocabularies, maintaining multiple versions of a complex DTD, or when performing content analysis for a 
large scale data conversion project.

* Automated scaffolding and scripting. Scaffolding is the automated creation of code in order to minimize human effort, reduce errors, and enforce coding conventions. Output from the DTDAnalyzer can be used to scaffold XSLT scripts, thus allowing programmers to rapidly create XML conversion applications. 

* Conversion to Schematron. The DtdAnalyzer can convert DTDs into Schematron.  Schematron is a rule-based
validation language.  In this conversion, the DTD content model is transformed into sets of assertions
against the content of a document.  Although Schematron and DTDs both address similar use-cases 
(document validation), there are a variety of scenarios where Schematron is preferable.

Despite the rise of alternate schema technologies, XML DTDs have proven to be resilient and remain widely used in the publishing field. One drawback to DTDs, however, has been the lack of tools that enable them to be read and manipulated programmatically. 

By transforming DTDs into a simple, easy-to-manipulate XML structure, the DTDAnalyzer makes it possible for XML practitioners to develop a wide range of applications in order to more efficiently manage content, document schemas, and improve the quality of conversion processes.

## Related Info

> (Any related information you would like to provide to the conference committee as they select 
> papers for the conference.)