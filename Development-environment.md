To build the code and do development, you'll need:

* [git](http://git-scm.com/), for forking the source code repository from GitHub. Run `git` on the command line to see if it's there.
* [Java JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html) v5 or later, for compiling Java sources. Run `java -version` and `javac` on the command line to see if it's there.
* [Apache Ant](http://ant.apache.org/), for building D2RQ. Run `ant` on the command line to see if it's there.

If you don't have ant, you can also build with make -- see below.

##Getting the source

Get the code by forking the GitHub repository and cloning your fork, or directly clone the 
main repository.  For example,

```git clone git@github.com:NCBITools/DtdAnalyzer.git```

##Building with ant

DtdAnalyzer uses Apache Ant as its build system. You can run `ant -p` from the project's 
main directory to get an overview of available targets:

To run the DtdAnalyzer tools, you need to do at least `ant jar`.

<table>
<tr><td>ant all</td><td>Generate distribution files in zip and tar.gz formats</td></tr>
<tr><td>ant clean</td><td>Deletes all generated artefacts</td></tr>
<tr><td>ant compile</td><td>Compile project classes</td></tr>
<tr><td>ant compile.tests</td><td>Compile test classes</td></tr>
<tr><td>ant jar</td><td>Generate project jar file</td></tr>
<tr><td>ant javadoc</td><td>Generate Javadoc API documentation</td></tr>
<tr><td>ant tar</td><td>Generate distribution file in tar.gz format</td></tr>
<tr><td>ant zip</td><td>Generate distribution file in zip format</td></tr>
</table>

