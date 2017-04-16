```
bin/trec_terrier.sh -r
		    -q
		    -c i
		    -Dterrier.index.path=[j]
		    -Dtrec.topics=[k]
		    -DTrecQueryTags.doctag=[l]
		    -DTrecQueryTags.idtag=[m]
		    -DTrecQueryTags.process=[n]
		    -DTrecQueryTags.skip=[o]
		    -DTrecQueryTags.casesensitive=[p]
		    -Dstopwords.filename=[q]
		    -Dtermpipelines=[r]
		    -Dtrec.model=[s]
		    -Dquerying.postprocesses.controls=[t]
		    -Dquerying.postprocesses.order=[u]
		    -Dtrec.qe.model=[v]
		    -Dexpansion.terms=[w]
		    -Dexpansion.documents=[x]
		    -Dtrec.results=[y]
		    -Dtrec.results.file=[z]
```

```
[i] - A term-frequency normalization constant. Voodoo! The table shows
      a range of values to pick for different similarity models and
      parts of a TREC query; Title (T)and Description (D).

         BM25     PL2  LM-dirichlet  TF_IDF
	 -----------------------------------
      T  0.3-0.5  4-7  750-1000      0.3-0.5
      D  0.6-0.8  1-2  1500-2000     0.6-0.8
      	 -----------------------------------

      Scroll down to the 'Weighting Models and Parameters' section
      where this constant is mentioned:
      
      http://terrier.org/docs/v4.0/configure_retrieval.html

[j] - Path to the directory containing the index.

[k] - The file containing the queries.

[l] - The tag enclosing each query in the file containing queries.

[m] - The tag containing a query's unique identifier.

[n] - The tags to process. This is ugly. Terrier stipulates that you
      specify tags in 'l' and 'm' and once and again mention them here
      to tell the system to use its contents.

[o] - The parts of the query to skip, specified by a comma-separated
      list of the names of the tags enclosing those parts. It so
      happens that Terrier needs to be told what to 'process' and what
      to 'skip' simultaneously. 'process' this, this and this, does
      not imply 'not processing' the others. Terrier's documentation
      recommends specifying 'TOP,NUM,TITLE' for the .process tag and
      'DESC,NARR' for the .skip tag for the situation where you only
      want to use the 'TITLE' part of a query.

[p] - false

[q] - A file containing the stop-words.

[r] - s1,s2 (Two comma-separated strings.) This is identical to the
      parameter [v] used during indexing.

[s] - The name of the retrieval model (the similarity algorithm).

[t] - "qe:QueryExpansion" To switch on query expansion. Voodoo.

[u] - "QueryExpansion" Some more voodoo.

[v] - The fully qualified Java class name of the query expansion
      algorithm. For example:
      org.terrier.matching.models.queryexpansion.Bo1.

[w] - The number of terms to add to a query to expand it.

[x] - Number of top documents from the first round of search results
      to use for computing query expansion statistics.

[y] - The directory in which to place the files containing the search
      results.

[z] - The name of the files containing the ranked search result.
```