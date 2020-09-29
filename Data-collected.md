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

**Source:** [http://opus.nlpl.eu/JW300.php](http://opus.nlpl.eu/JW300.php "JW300")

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

### Myanmar - English Parallel Data from ALT for WAT 2020

**Description:**

This corpus features data featured for use in WAT2020 from the ALT parallel corpus of Asian languages, specifically parallel data for Burmese and English. It is not tagged. 

**Languages:**

Myanmar (Burmese) and English parallel data, the full Asian Language Treebank (ALT) contains parallel data for 13 languages. 

**Quantity:**

6 Files - 3 Myanmar, 3 English, parallel
Sentences - 20,000 total

**Source:**

http://lotus.kuee.kyoto-u.ac.jp/WAT/my-en-data/

**Paper and Link:**

Thu, Y. K., Pa, W. P., Utiyama, M., Finch, A., & Sumita, E. (2016, May). Introducing the asian language treebank (alt). In Proceedings of the Tenth International Conference on Language Resources and Evaluation (LREC'16) (pp. 1574-1578).

https://www.aclweb.org/anthology/L16-1249.pdf#:~:text=Overview%20of%20the%20Asian%20Language%20Treebank%20%28ALT%29%20ASTREC%2C,languages%20by%20the%20end%20of%20this%20time%20span.


## Monolingual data, including IGT and other resources from language documentation projects - initial focus on Tibeto-Burman and Mayan languages

### Annotated Corpora of Classical Tibetan (ACTib)

**Description:**

This corpus is a very large set of pos tagged tibetan data. It is a compilation of texts from the Buddhist Digital Resource Center. The pos tags were generated by training a model with the data from the SOAS corpus, which was compiled and tagged by Hill and Edward.

**Languages:**

Classical Tibetan in Tibetan script, tagged with roman alphabet tags

**Quantity:**

Number of Files: 11 Collections of Texts. Each collection varies in how many texts it has, ranging from around 100 to several hundred texts per collection. Each collection contains tagged and segmented versions of the data in the 'pos' folder and only segmented versions of the data in the 'seg' folder. 
Number of Tokens: >185 million tokens across all collections

**Source:**

https://zenodo.org/record/3951503#.X20_u4tOlEZ

**Paper and Link:**

Meelen, Marieke, & Roux, Élie. (2020). The Annotated Corpus of Classical Tibetan (ACTib) - Version 2.0 (Segmented & POS-tagged) [Data set]. Zenodo. http://doi.org/10.5281/zenodo.3951503

### SAOS Corpus of Classical Tibetan

**Description:**

This corpus is tibetan data with pos tags and morphological / case information. It was the manually training data used to create the tags for the acTiB corpus. In this zip file are two copies of the data: one seemingly plain data folder and one folder for MacOS compatible data. Within the data folder, there are 4 texts, each with two versions. The versions differ in the amount of tags used, as the txt files with "lex" in their name use extremely specific tags.
 

**Languages:**

Classical Tibetan with roman alphabet tags

**Quantity:**

Number of files = 8
Number of texts = 4
Number of sentences = not sure

**Source:**

Hill, Nathan W., & Garrett, Edward. (2017). A part-of-speech (POS) tagged corpus of Classical Tibetan [Data set]. Zenodo. http://doi.org/10.5281/zenodo.574878

**Paper and Link:**

I couldn't find a paper directly describing this dataset, so I have linked the author's paper most closely related to the data. 

Hill, Nathan & Meelen, Marieke. (2017). Segmenting and POS tagging Classical Tibetan using a Memory-Based Tagger. Himalayan Linguistics. 16. 10.5070/H916234501. 

https://www.researchgate.net/publication/322631224_Segmenting_and_POS_tagging_Classical_Tibetan_using_a_Memory-Based_Tagger

### UCSY myPOS Burmese Data

**Description:**

This small set of POS tagged burmese data was created by the researchers at UCSY.
This is data is contained within a single txt file, and is approximately 11000 sentences long according to the github page. It contains POS tags generated by manual annotation.


**Languages:**

Burmese, tags use roman alphabet

**Quantity:**

1 File
~11,000 sentences
~240,000 words

**Source:**

https://github.com/ye-kyaw-thu/myPOS

**Paper and Link:**

https://github.com/ye-kyaw-thu/myPOS/blob/master/CICLING2017/myPOS-CICLing2017-paper.pdf

***

## Typological/linguistic resources