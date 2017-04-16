***
NOTE: This is my interpretation of Terrier's scoring, having pieced together the computation steps of a term's weight from the code and documentation. If you have a better and correct explanation please let me know.

***
Some familiarity with [document distance algorithms](http://kak.tx0.org/IR/TFxIDF) will help place this exposition in context. However, this chapter should be fairly self-explanatory. There are two  *types* of these algorithms, originating several decades ago in experiments done by researchers using two search engines, named *SMART* and *OKAPI*.  SMART's algorithm evolved into what is known as *pivoted document length normalization (dtb.nnn, in short)* and OKAPI's algorithms culminated in the *BM25* algorithm. Both of these use some variant of a *tf-idf* term-weighting equations. 

The weight of a term, `w`, or the tf-idf equation, then takes this form

```
w = tf(f) * df(n) * len(dl)
```

where,

```
w       - Weight of the term in the document.
f       - Term-frequency, or, frequency of the term in the document.
n       - Document-frequency, or, the number of documents the term is in.
dl      - Document length (number of terms).
tf(f)   - Function to modulate the term's local importance.
df(n)   - Function to modulate the term's global importance.
len(dl) - Function to modulate the document's length.
```

It is odd that *tf-idf* does not mention *l*, but that is how things are. To put it simply, the three functions are usually of the form:

```
tf(f)   = tf / (K + tf)
df(n)   = log(N / n)
len(dl) = 1 - s + s * (dl / adl)
```

where,

```
K   - Positive constant that attenuates tf, confining it to the range [0, 1].
log - Logarithmic function.
s   - Another positive constant.
adl - Average document length (in the corpus).
```
Without going any deeper into theory, the description to follow explains a stripped-down *similarity* class and how to add code that implements a computation of the form `f(tf(), df(), len())`, assuming a simplistic form as in

```
        tf           N     1
w =  -------- * log --- * ---
      K + tf         n     l
```

Because df(n) is of the form log(N / n), proportional to the inverse of the document-frequency, it is popularly known as *Inverse Document Frequency (IDF)*.

In the sections that follow, the computation of the above expression for `w` is pointed out in code.

***
### FILL IN A TEMPLATE

`TMPL.java` was derived from [BM25.java](https://github.com/TheSeaOfRhun/TTR/blob/master/src/core/org/terrier/matching/models/BM25.java) by stripping it of most of its bell-n-whistles,

***
#### CODE

[TMPL.java](https://github.com/TheSeaOfRhun/TTR/blob/master/src/core/org/terrier/matching/models/TMPL.java)

```java
public class TMPL extends WeightingModel {

    private static final long serialVersionUID = 1L;
    private static final String name = "TMPL";

    public TMPL() {super();}
    public final String getInfo() {return name;}

    public final double log(double n){
	return Math.log(n)/Math.log(2.0);
    }

    public final double score(double tf, double dl) {
	double N    = numberOfDocuments;
	double n    = documentFrequency;
	double adl  = averageDocumentLength;
	double w;
	w = 1.0;
	return w;
    }

    @Deprecated
    @Override
    public final double score(double tf, double docLength,
    			      double documentFrequency,	double termFrequency,
    			      double keyFrequency) 
    {return 0;}
}
```

***
#### PARTS TO MODIFY

`TMPL` is modified in two places, the constructor where the constants have to be initialized and in the method `score()` where the weight of a term `w` is computed.

```java
    public TMPL()
    {
	super();
	K = 1.2;
    }
```

```java
    public final double score(double tf, double dl)
    {
	double N    = numberOfDocuments;
	double n    = documentFrequency;
	double adl  = averageDocumentLength;
	double tfq  = keyFrequency;
	double w    = (tf / (K + tf)) * log(N / n)  * (1 / dl);
	return w;
    }
```

Extra parentheses is used in the expression for `w` in `score()` so that it visually resembles the expression for `w` shown in the previous section.

NOTE: A new class implementing a document distance algorithm should be placed in  [TTR/src/core/org/terrier/matching/models/](https://github.com/TheSeaOfRhun/TTR/tree/master/src/core/org/terrier/matching/models) and compiled by running `ant` from the the top level directory [TTR](https://github.com/TheSeaOfRhun/TTR).

***
### COMPUTATION OF THE dtb.nnn ALGORITHM

Here is a more complex computation for `w`; the `dtb.nnn` algorithm from the SMART search engine. SMART's algorithms had a naming scheme called the [SMART term-weighting triple notation](http://kak.tx0.org/IR/TFxIDF).

Here is a more complex computation for `w`.

``` 
       1+log(1+log(tf)))            N + 1      
w = ------------------------ * log(-------) * qtf
      1 - s + s * dl / adl            n       
```

where,

```
s   - Positive constant.
qtf - Query-term-frequency (frequency of the term in a query).
```

***
#### CODE

[SMART_dtb_nnn.java](https://github.com/TheSeaOfRhun/TTR/blob/master/src/core/org/terrier/matching/models/SMART_dtb_nnn.java)

A reduced version of the computations is plugged into `score()` in one line.

```java
public class SMART_dtb_nnn extends WeightingModel
{
    private static final long serialVersionUID = 1L;
    private static final String name = "SMART_dtb_nnn";

    public SMART_dtb_nnn()
    {
	super();
    }

    public final String getInfo() {return name;}

    public final double score(double tf, double dl)
    {
	// SMART dtb.nnn
	// s    = 0.2
	// tf_  = (1 + log(1 + log(tf))) / ((1 - s) * avg(dl) + s * dl)
	// df_  = log((n + 1) / df)
	// qtf_ = qtf
	
	double n    = numberOfDocuments;
	double df   = documentFrequency;
	double adl  = averageDocumentLength;
	double qtf  = keyFrequency;
	double w    = (1.0 + Math.log(1.0 + Math.log(tf))) / (0.8 * adl + 0.2 * dl) * Math.log((n + 1.0) / df) * qtf;
	return w;
    }

    @Deprecated
    @Override
    public final double score(double tf, double docLength,
    			      double documentFrequency,	double termFrequency,
    			      double keyFrequency) 
    {return 0;}
}
```