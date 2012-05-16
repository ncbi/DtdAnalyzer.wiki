_Here's where we can collaborate on a paper proposal for presenting this project at [JATSCon 2012](http://jats.nlm.nih.gov/jats-con/) (October 16 & 17, 2012).  Deadline for the submission is Friday, May 18, and the submission form is [here](http://jats.nlm.nih.gov/jats-con/forms/Submissions.html)._

## Title

**DtdAnalyzer - a tool for analyzing DTDs**

## Brief Description

> (200-word description of your paper, mentioning the key topic(s) or findings. This will be the basis of the paper's description in the conference program.)

This paper describes an open-source Java/XSLT application that can be used to analyze DTDs, output reference documentation, and compare two DTDs to see where they are different.


## Abstract/Summary

> (Detailed description of your paper/proposal. This description must be long enough, and detailed enough, that the peer reviewers will be able to evaluate the fit of your topic in the conference as a whole and your qualifications to speak on this topic.)

The DtdAnalyzer tool has been in use within NCBI for some time, and we have recently decided to make it independent of NCBI infrastructure and to move its development onto GitHub (https://github.com/Klortho/DtdAnalyzer).
 
The heart of the tool is a Java application, written by Demian Hess, which converts a DTD into XML elements and attributes.  Once in that form, the DTD is amenable to transformations with XSLT.
 
One XSLT stylesheet, written by Kim Tryka, produces structured XHTML reference documentation describing the DTD.  The DTD can be annotated with special comments, which will then be used in the documentation.
 
Another XSLT stylesheet can be used to compare two DTDs.  This is useful to see the changes from one DTD that is an extension of JATS, or to see the changes that were made in a later version of the same DTD.

## Related Info

> (Any related information you would like to provide to the conference committee as they select papers for the conference.)