To index a TREC corpus, execute the Bash script with the following options:

```
bin/trec_terrier.sh -i
		    -Dcollection.spec=[r]
		    -Dterrier.index.path=[s]
		    -Dstopwords.filename=[t]
		    -Dtermpipelines=[u]
		    -DTrecDocTags.doctag=[v]
		    -DTrecDocTags.idtag=[w]
		    -DTrecDocTags.process=[x]
		    -DTrecDocTags.skip=[y]		       
		    -DTrecDocTags.casesensitive=[z]
```

where the configuration parameters are

```
[r] - A file listing the paths to each file of the corpus. Basically,
      this file contains the output of "find -L corpus/* -type f".

[s] - Path to the directory where the index will be put.

[t] - A file containing the stop-words.

[u] - s1,s2 (Two comma-separated strings.)

      [s1] is the string 'Stopwords', to tell Terrier to do
      	     'stop-word removal' during indexing.
    
      [s2] is the Java class name of the stemmer.

      To switch off either of these two steps use the string 'NoOp' in
      place of s1 and s2; 'NoOp,NoOp' means no stopping and no
      stemming.

[v] - The tag that encloses 'one' TREC document. This is not to be
      confused with the 'files' listed in the file specified using
      parameter [u]. Many TREC documents are kept concatenated in each
      of the files in that list, since it is inefficient to store
      millions of documents in as many files on disk.

[w] - The tag that enclosed the unique identifier of a TREC
      document. Ground-truth information maps queries to documents
      using these identifier strings. Queries have unique identifiers
      too.

[x] - The mark-up tags in documents whose content is considered to be
      part of Terrier's 'view' of a document.
  
      Set it to "TEXT,TITLE,HEAD,HL" to index TREC CD 1-2.
      "TEXT,H3,DOC,TITLE,HEADLINE,TTL" to index TREC CD 4-5. To be
      able to index all the text within all the children of the 'DOC'
      tag, which is useful as a one-shot solution to index CD 1-5,
      leave x and y (mentioned next) blank. See the references below
      for sources of this information.

[y] - Comma-separated list of tags to ignore.

[z] - Set to 'false'
```
