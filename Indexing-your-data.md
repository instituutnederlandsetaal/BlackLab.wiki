Indexing your data, if it's in one of the supported input formats, is a matter of running the IndexTool from the command line.

Here's a simple example script that shows how to run the IndexTool:

<pre>
# What to index and where to put it
INDEXDIR=/data/mycorpus/index
INPUTDIR=/data/mycorpus/input
FORMAT=tei

# Java libs and commandline options
LUCENE_LIBS=lib/lucene-core-4.2.1.jar:lib/lucene-queries-4.2.1.jar:lib/lucene-highlighter-4.2.1.jar:lib/lucene-analyzers-common-4.2.1.jar:lib/lucene-queryparser-4.2.1.jar
JAVA_LIBS=lib/BlackLab.jar:lib/commons-compress-1.5.jar:lib/log4j-1.2.15.jar:$LUCENE_LIBS
JAVACMD="java -Xmx2000M -cp .:$JAVA_LIBS"

# Run the IndexTool
$JAVACMD nl.inl.blacklab.tools.IndexTool create $INDEXDIR $INPUTDIR $FORMAT
</pre>

(TODO: write more; include link to Brown corpus)