|[Home](https://github.com/foltaProject/folta/wiki/Home)|[Data](https://github.com/foltaProject/folta/wiki/Data-collected)|[Readings](https://github.com/foltaProject/folta/wiki/Readings)|
| --- | --- | --- |

For each new data resource added to awakateko, please add an entry below that includes:
* Name of corpus/resource
* Language or languages
* Amount of data (# words, # segments, etc. - the unit depends on the corpus)
* Link to website/source of data (i.e. where did you find the data?)
* Link to relevant paper(s)

***

## UniMorph resources

## Parallel multilingual corpora

### JW300 Corpus

**Description:**

A multilingual corpus of teachings of the Jehovah's Witnesses, available using an open-source api, in the form of bi-texts between pairs of languages. Since there are different amounts of text in each language, the api creates a custom txt document for each query, based on the two languages requested, and the texts the languages share in common.

This corpus is available on Awakateko through the opus api in the FOLTA virtual environment. For directions on accessing individual queries, see [here](https://github.com/foltaProject/folta/blob/master/data/opus_readme.md).

**Languages:**

There are 380 languages in the corpus. There is a matrix available [here](http://opus.nlpl.eu/JW300.php "JW300") that shows the intersections of all of the languages, as well as allows for the viewing of sample texts and sentence alignments.

**Quantity:**

* 380 languages, 46,219 bitexts
* total number of files: 1,285,939
* total number of tokens: 1.95G
* total number of sentence fragments: 105.11M

**Source:**

A description of the corpus can be found [here](http://opus.nlpl.eu/JW300.php "JW300").

**Paper & Link:**

Agić, Ž., & Vulić, I. (2019). JW300: A Wide-Coverage Parallel Corpus for Low-Resource Languages. Proceedings of the 57th Annual Meeting of the Association for Computational Linguistics, 3204–3210. https://www.aclweb.org/anthology/P19-1310(https://www.aclweb.org/anthology/P19-1310)

### XML Bible Corpus

**Description:**

"This [is] an effort to create a parallel corpus containing as many languages as possible that could be used for a number of NLP tasks. Using the Book, Chapter and Verse indices the corpus is aligned (almost) at a sentence level." - Documentation

This corpus can be accessed on Awakateko, in the form of .xml files in the /corpora/xml_bible-corpus-v.1.13.1 directory.
Directions for accessing and working with the corpus can be found here.

**Languages:** 

There are 108 bibles in 102 languages in this corpus, including 20 languages of a non-latin script, 39 languages with less than 1 million speakers and 67 Non-Indo-European languages. 45 of the bibles are only partial texts, not containing the entire bible. The list of languages can be [found here](http://christos-c.com/bible/ "Multilingual Bible Project"). 

**Quantity:**

Again, I still need to calculate this. -jk

**Source:**

This corpus is courtesy of Christos Christodoulopoulos and Mark Steedman @ christos-c.com/bible(http://christos-c.com/bible/).

**Paper & Link:**

Christodouloupoulos, C., & Steedman, M. (2015). A massively parallel corpus: The Bible in 100 languages. Language Resources and Evaluation, 49(2), 375–395. https://doi.org/10.1007/s10579-014-9287-y(https://doi.org/10.1007/s10579-014-9287-y)

### TXT Bible Corpus

**Description:** 

This corpus was provided to us by Dr. Taraka Kasicheyanula, to help fill language gaps in the XML corpus. 

This corpus can be accessed on Awakateko, in the form of .txt files in the /corpora/txt_bible-corpus directory.

**Languages:** 

I need to write a script to generate this really quickly for all of the corpora available. -jk

**Quantity:**

Again, I still need to calculate this. -jk

**Source:**

Unknown

**Paper & Link:**

Unknown

## Monolingual data, including IGT and other resources from language documentation projects - initial focus on Tibeto-Burman and Mayan languages

***

## Typological/linguistic resources