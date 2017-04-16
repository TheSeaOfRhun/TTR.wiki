***
### STOP-WORDS

Terrier-4.0 is packaged with a file containing 733 stop-words which is found at

[TTR/share/stopword-list.txt](https://github.com/TheSeaOfRhun/TTR/tree/master/share)

Enabling stop-word removal in Terrier-4.0 most probably makes use of this list.

***
### STEMMERS

A handful of popular stemming algorithms are listed here. There are many more in Terrier-4.0 mentioned on the page documenting [stemmers](http://terrier.org/docs/v4.0/javadoc/org/terrier/terms/Stemmer.html).

```
PorterStemmer
WeakPorterStemmer
EnglishSnowballStemmer
SStemmer
```
The `SStemmer` is an implementation of the S-Stemmer algorithm described in:

```
Harman, Donna. "How effective is suffixing?." Journal of the American
Society for Information Science 42.1 (1991): 7.
```

The code is a useful guide to modifying stemming algorithms in Terrier-4.0.

#### CODE

[SStemmer.java](https://github.com/TheSeaOfRhun/TTR/blob/master/src/core/org/terrier/terms/SStemmer.java)

```java
package org.terrier.terms;
import java.io.*;

public class SStemmer extends StemmerTermPipeline
{  
    protected char[] b;
    protected int i;
    protected static final int SIZE = 50;

    public SStemmer()
    {  
	b = new char[SIZE];
	i = 0;
    }

    public SStemmer(TermPipeline next)
    {
	super(next);
	b = new char[SIZE];
	i = 0;
    }

    public String toString() { return new String(b, 0, i); }
    public int getResultLength() { return i; }

    public void stem()
    {
	i = b.length;

	if(i <= 3)
	    return;

	if(b[i-3] == 'i' && b[i-2] == 'e' && b[i-1] == 's' &&
	   b[i-4] != 'e' && b[i-4] != 'a'){
	    b[i-3] = 'y';
	    i = i - 2;
	    return;
	}
	
	if(b[i-2] == 'e' && b[i-1] == 's' && 
	   b[i-3] != 'a' && b[i-3] != 'e' && b[i-3] != 'o'){
	    b[i-2] = 'e';
	    i = i - 1;
	    return;
	}

	if(b[i-1] == 's' &&
	   b[i-2] != 'u' && b[i-2] != 's'){
	    i = i - 1;
	    return;
	}
    }
	
    public static void main(String[] args)
    {
	String w = new String(args[0]);
	SStemmer s = new SStemmer();
	s.b = w.toCharArray();
	s.stem();
	System.out.println(s.toString());
    }

    /* Stemmer implementation */
    /** {@inheritDoc} */
    public String stem(String w) {
	if(w.length() > SIZE){
	    char[] new_b = new char[w.length() + SIZE];
	    this.b = new_b;
	}
	this.b = w.toCharArray();
	this.stem();
	return this.toString();
    }
}
```