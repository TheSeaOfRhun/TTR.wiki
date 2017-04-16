Terrier has a variety of implementations of *document distance algorithms* to compute the similarity between a query and a document. In Terrier's code and documentation they are called *matching models*, probably because it matches query text with document text. In Information Retrieval parlance they are known as *retrieval model* or *model*, because it is a mathematical model of similarity.

The document distance algorithm implementations found in `TTR` are in the [models](https://github.com/TheSeaOfRhun/TTR) file. Here is a table where the first column are short names TTR uses to identify the actual Java classes.

```
--------------------------------------------------------------------------
Name          Java class name  Notes
--------------------------------------------------------------------------
bm25          BM25             Has two variants in polymorphic functions.
TerrierBM25A  TerrierBM25A     One of two wrong BM25 implementation.
TerrierBM25B  TerrierBM25B     One of two wrong BM25 implementation.
OKAPI_BM25    OKAPI_BM25       Correct BM25 from the OKAPI search engine.
SMART_dtb_nnn SMART_dtb_nnn    SMART's dtb.nnn variant.
tf_idf        TF_IDF           A BM25 variant.
tf            Tf               Term weight == term-frequency only.
lemurtf_idf   LemurTF_IDF      A variant from the Lemur search engine.
tmpl          TMPL             Template to implement from scratch.
xsqra_m       XSqrA_M
dfic        DFIC
dfiz        DFIZ
dfr_bm25    DFR_BM25
dfree       DFRee
dfreeklim   DFReeKLIM
dlh         DLH
dlh13       DLH13
dph         DPH
dirichletlm DirichletLM
dl          Dl
hiemstra_lm Hiemstra_LM
ifb2        IFB2
inb2        InB2
inl2        InL2
in_expb2    In_expB2
in_expc2    In_expC2
js_kls      Js_KLs
mdl2        MDL2
ml2         ML2
pl2         PL2
--------------------------------------------------------------------------
```

A full list of models available in Terrier-4.0 is on the page [org.terrier.matching.models](http://terrier.org/docs/v4.0/javadoc/org/terrier/matching/models/package-summary.html).