Included in the library is a simple application that demonstrates indexing and searching all in one. Note that you would normally have two separate applications doing these two tasks.

The example application can be found in the nl.inl.blacklab.example package. The main class is Example. The application is fairly well-commented, but we'll give a quick overview here as well.

The main function consists of an indexing and a searching part. Indexing is done by creating a temporary directory, instantiating the Indexer class with the DocIndexerXmlExample class as a parameter (see below), then looping over an array and indexing its values. Normally you would use one of the Indexer.index() functions to index a file or a whole directory tree, but indexing from an in-memory array simplifies the example.

The DocIndexerXmlExample class that we passed to the Indexer constructor defines how to parse and index a specific input format. There are also DocIndexer classes for PageXML, Alto, and so on. The example uses a very simple made-up XML structure. The DocIndexerXmlExample constructor sets up the index structure, containing a complex field called "contents". Complex fields are like Lucene fields, but with multiple "properties" per token position, so we can store headword, part of speech, or any other word properties along with the word itself. Added to the complex field are several properties ("pos" for part of speech, "hw" for headword). Also added are two "alternatives": alternate ways of indexing the word form or one of the properties. In this case, we add a case-sensitive indexing option to both the word form (addAlternative("s")) and to the headword property (addPropertyAlternative("hw", "s")).

You should be able to figure out the rest of the DocIndexerXmlExample class reading the included comments. However, it is very important to note that you must call addValue, addPropertyValue, addStartChar and addEndChar for each token you encounter. If you don't call all these methods exactly once for each token, the token positions start getting out of synch and searching will produce the wrong results.

(Note that the DocIndexer classes, and adding new file formats in general, is an area where we still have major improvements in developer-friendlyness planned. In the end, it should only be a matter of writing a configuration file)

If you view the resulting Lucene index in the Luke index viewer, you can see how properties and alternatives work: they are stored as separate fields in the Lucene index, and combined when searching.

