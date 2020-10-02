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

|Langs |     |     |     |     |     |     |
|------|-----|-----|-----|-----|-----|-----|
|rus|coe|deu|kal|zho|ycn|vut|
|eng|daa|big|mpp|ksf|zae|mos|
|ces|che|byr|msm|ncl|gym|ind|
|enm|cub|tzo|nob|luo|fra|mjw|
|aca|kia|deu|mwp|kbq|pol|eri|
|qvs|ted|nya|deu|deu|lbk|cak|
|dgr|bdd|ibo|lav|yim|uvl|mhy|
|wob|awx|nab|mam|bus|aon|tqb|
|ken|abt|slk|sml|sba|rus|avt|
|gub|nds|ghe|plt|kwd|cym|swk|
|xtd|qxr|aui|tke|pol|zpm|chz|
|ziw|ctu|mxb|hub|grc|mee|dis|
|cax|ese|lid|enb|kqw|bkv|var|
|tnk|ell|dug|krj|deu|kyz|njm|
|mzl|cha|mua|acr|o|cni|lai|
|sue|eng|nnp|ita|tik|gkn|kto|
|ach|cuk|kpr|fil|grt|agu|ton|
|mxt|kmu|nhu|fin|tha|zia|upv|
|ayo|adh|nep|dah|xsr|hus|sig|
|nde|tui|ghs|mbs|vie|ake|nou|
|eus|mic|opm|nld|mzz|pao|afr|
|zho|cwe|car|mqj|tam|nak|pse|
|emi|sus|est|ium|nsa|gam|pes|
|lbb|ood|fue|kck|mop|nif|whk|
|hbo|syc|pib|tem|amh|qvz|mrw|
|tsz|zty|quh|cut|alz|seh|pls|
|maq|mwf|hrv|xtm|bea|lit|pon|
|crt|tca|mbl|kaz|ndz|guk|hun|
|isd|i|zas|sme|waj|ksp|mfq|
|prs|bba|xsm|deu|ben|ian|hmo|
|kek|gbo|lww|zom|ljp|shk|bzh|
|wrs|aji|tte|muh|vie|tha|pwg|
|eng|nso|slv|viv|krc|myx|niy|
|txu|apn|lmp|qve|ter|bre|izz|
|cfm|heb|apt|myb|sda|soq|twi|
|hae|gah|bdh|yal|npy|box|quh|
|ell|kkc|ewe|zul|mur|bch|lh|
|leg|gyr|sll|ikw|qub|nan|hto|
|ann|pot|rwo|bel|mta|guq|thk|
|fra|mif|nop|zai|eng|glk|wap|
|mfk|lif|arz|eng|ckt|ind|r|
|bjv|wbm|kpw|gya|mxq|mnf|bwq|
|heb|ktj|mak|gvl|gaw|nma|ory|
|cak|esi|mvp|kaa|heg|taj|gej|
|sri|cbu|wuv|xla|tew|nbl|wca|
|bcw|nld|udu|lex|urb|naq|bhg|
|ceb|fra|ben|jic|ces|iou|giz|
|blz|swe|zav|bts|dar|vie|are|
|deu|yuj|crq|wer|maa|fil|mbi|
|rkb|miy|gun|gag|cya|sqi|fin|
|eng|mwc|ktu|plt|bss|eus|tzo|
|swg|ifk|ces|nho|kmo|wib|yom|
|chv|fra|urt|fon|por|gil|ajz|
|las|kkj|kup|swh|enx|hbo|nmw|
|eng|cbc|myk|nij|eng|ium|qxh|
|acd|run|nep|yva|lhm|eng|pcm|
|jra|tob|nhy|bao|mam|dad|bbr|
|tuo|tgo|ksc|way|kir|bib|ket|
|huu|deu|lom|eza|bfo|mio|hbo|
|gux|nyn|tue|ndi|cak|hye|bzd|
|csk|pon|tsn|cnl|aau|awb|mqy|
|tpt|deu|caa|urk|qvi|tur|nbe|
|ntr|ame|abt|apb|moc|tnn|tac|
|npo|nld|bon|gjn|fuv|lia|hwc|
|ppk|gwi|cop|cco|cux|ifb|cak|
|ahk|bem|sbd|grc|gug|fra|crx|
|ino|fao|ckb|vun|arl|snp|djk|
|tgp|kbh|ong|ifa|kix|ncu|snw|
|xon|bwd|nhe|hui|loq|sot|mmn|
|py|xsb|mbc|fal|poh|ell|prf|
|stp|kje|gud|for|quw|acc|urd|
|cab|lao|rus|awa|tur|tim|mcp|
|maa|pan|cap|khk|bom|npl|ilb|
|ubu|cpu|pbb|hil|fra|ptu|niv|
|klv|myw|eng|amf|kgf|mrg|pir|
|msk|ncj|alj|deu|tyv|mwv|snp|
|zpt|ipi|zho|gvf|beq|tuf|ndj|
|qul|deu|eus|mil|kew|gla|huv|
|zac|enm|yle|arp|kng|kir|aai|
|tir|kki|mco|kvn|nsn|mux|kor|
|enm|jiv|pww|lem|amn|gmv|kyc|
|crn|por|ebk|nob|nii|eng|okv|
|grc|bru|gur|kus|ctu|miz|gum|
|mbj|xho|kek|deu|wal|nob|chu|
|yon|npi|cce|deu|srn|ojs|grc|
|mej|bsp|sot|ell|sas|plu|ita|
|maw|som|cbv|cta|zul|qvc|mdy|
|hay|pmf|por|kue|nfr|bod|pma|
|mam|jam|ttc|mhi|gbi|cat|emp|
|ikk|njb|hub|aeb|mlt|kyu|ura|
|mmx|bto|ary|mfh|hch|fij|kjs|
|des|bpr|mie|fra|swe|crm|ndc|
|bmu|hye|bex|auy|tku|acn|fra|
|lav|eng|mah|toh|ssw|kms|gde|
|jav|sna|tzo|meu|msb|esu|cpc|
|uig|tav|aim|ceb|cbi|amp|kgp|
|hun|apw|vie|etu|ukr|tpa|gfk|
|mya|tbk|mcf|dop|grc|fra|szb|
|ron|fry|mkd|kog|fin|lsi|swe|
|aaz|mhl|jbu|aoj|lac|cpy|boa|
|tgl|hin|hrv|ctd|cbs|cym|tna|
|smo|auc|lcm|kbd|mar|nhi|aly|
|deu|kxc|pol|uzb|bbb|urd|arb|
|kss|guh|cak|spa|swh|sin|bul|
|ozm|nya|bul|bgs|irk|caq|kdh|
|deu|aso|grc|xrb|deu|ivv|sgz|
|quc|slv|zca|srp|amu|apr|dur|
|vag|eng|srp|fuf|mkn|ilo|hnn|
|abx|spa|sxn|ind|ibo|pes|oji|
|snd|fra|eng|kff|bjp|oss|nya|
|ava|crh|mtg|knk|dak|ots|yli|
|zao|lob|bim|wwa|ptp|nno|bvr|
|bku|qvo|nbc|hau|fij|knv|swe|
|fra|heh|npi|aln|laj|zyp|nxd|
|tih|nst|mcu|swe|lew|yml|njn|
|ind|hix|nwi|kri|mgh|cag|mbf|
|ndp|kap|ixl|fai|pdt|nob|aom|
|smo|iws|ote|rop|tlf|azg|gof|
|kpg|dip|alp|yre|eko|bav|wim|
|kbm|lus|urd|deu|hat|pfe|ces|
|gag|hat|ven|nfa|yor|aia|ign|
|sot|hrv|msa|ceb|dnj|ayr|dan|
|ben|hnj|leh|hig|kyf|ceb|tpm|
|amh|kkl|bgz|eng|tbg|plt|djr|
|mps|hun|ell|usa|ceb|roo|vie|
|kmh|kao|ndo|yuz|sim|cof|tha|
|khm|deu|kbr|est|mlt|mad|ilo|
|zpq|tzj|pap|por|qxn|bsc|gvc|
|hot|tdt|kpx|trc|hvn|est|chf|
|tod|lug|dgi|hye|khm|nso|cak|
|byx|tab|twu|myu|klt|geb|rmy|
|tso|kin|qvh|kqs|mzh|cjp|hmo|
|ben|sua|lam|wed|nss|rai|tur|
|pes|eng|ita|kxm|adz|miq|nso|
|nog|pol|sbe|hin|zpi|ron|nld|
|tzh|uzb|yss|ilo|nzm|wmw|czt|
|yrb|sxb|ceb|hbo|nhg|dtp|kmg|
|agg|deu|eng|swh|tnp|icr|pio|
|soy|ben|qvw|tsw|eng|ata|cmo|
|fuh|yad|bqj|aak|uvh|fra|vmy|
|yby|mzw|pab|dan|cjo|vid|gur|
|sld|ita|bhp|naf|mti|tcs|akh|
|wnu|nyo|min|lol|yor|kor|zaa|
|rro|mpt|ade|btd|kne|dwr|spp|
|nch|toc|agx|hbo|ban|wiu|nhx|
|gdn|bul|iba|itv|spa|zpv|fra|
|ngu|ktb|ace|sag|swp|ykg|lat|
|pis|tif|ium|spa|sgb|mza|amm|
|dhm|deu|cbt|lzh|pbi|grc|rim|
|eka|zho|ukr|agn|mnx|eng|yrk|
|ngc|sna|kbc|mau|sja|plw|deu|
|tha|sbl|wnc|nld|guo|nyy|bmh|
|por|mbh|kwi|nri|snn|msa|usp|
|gqr|tlh|eng|xsi|xnn|quc|biu|
|mya|loz|zaw|nhd|nwx|cav|lef|
|bci|tsn|tmd|mcd|nse|gid|shp|
|gmv|tiy|tam|bqc|aoj|nnb|tat|
|mvn|yam|cpa|deu|gnd|bkd|kqe|
|amr|cbk|lmk|rmo|apu|ifu|clu|
|ruf|maj|bnj|tuc|ons|guw|ssd|
|gdg|mxp|toj|noa|nca|kpv|cak|
|snc|ton|sag|kin|adl|mig|nyf|
|tcz|kaa|tum|yut|cak|omw|cko|
|otn|lin|mpg|dan|zar|cor|uyg|
|guj|cax|inb|tha|jvn|quc|gkp|
|bnp|tuk|chr|kmk|uig|top|sny|
|kub|oym|cac|pma|kat|afr|mks|
|hns|mri|amh|xon|pbl|srm|duo|
|myy|tnc|fin|quy|nwb|mgc|swh|
|yua|bud|bzi|enm|kan|zho|not|
|xbi|mib|grc|bmr|ita|pag|otq|
|pol|xed|bth|adi|mpx|wat|zam|
|lgm|bwu|mnb|agt|too|ald|nus|
|rmy|mse|bjr|qwh|gor|tkr|quc|
|slk|nhd|zpz|mda|tel|afr|syb|
|yss|lav|taq|por|khz|nmz|dgz|
|mkl|mca|dow|tbl|shu|epo|csy|
|kan|iri|zos|sur|nng|quf|kdj|
|kor|cas|etr|pan|hil|bcl|njz|
|ztq|kaz|med|aze|kin|ssw|pua|
|kin|zsm|zpl|kor|xbr|ukr|nob|
|mbd|avu|kjb|mit|nyu|guc|hlt|
|isl|mfy|tgl|nnq|bqp|cnh|cso|
|blw|tbz|bum|mzm|leu|ivb|eng|
|iku|nno|kmh|tpp|qup|kzf|mog|
|niq|tso|haw|gnw|qvm|kac|hat|
|jac|ppo|ven|k|izr|boj|lhi|
|maf|ngp|mwq|kbp|ify|cly|grc|
|sab|cuc|azz|grc|kpz|bak|mnk|
|chd|zad|tgk|dww|kxw|obo|tur|
|poy|kik|lug|aze|kos|pag|ind|
|mqb|kdc|mhx|cnw|ceg|blh|dyi|
|hne|atd|khs|lbj|deu|spa|yaa|
|gyr|nin|apy|mox|gso|eng|ctp|
|tee|tzo|por|ttq|kvj|mck|war|
|cnt|por|quc|kyg|run|hif|asg|
|pad|zho|ewe|hak|apz|nim|cha|
|tdt|mva|atg|pps|tgl|tuc|mnh|
|nuy|aln|qxo|nlc|mos|plg|bxr|
|eng|afr|mih|tzc|sil|jav|mto|
|kan|acr|mfe|ksd|gle|caf|njo|
|cjv|jav|dob|nsu|tby|tzj|neb|
|dyu|tuo|pol|fuq|crn|nph|deu|
|nmo|rus|qvn|fra|due|ape|ces|
|lat|kze|quh|efi|cle|zpo|lhu|
|maz|mwm|kma|fra|cop|uzb|gog|
|alq|kpf|bbj|dnj|tpi|mpm|tuk|
|mfz|xal|deu|zsr|poe|nrf|wsk|
|kwf|mtp|kaq|gaa|iqw|eng|aby|
|noa|khy|aii|tar|lip|spy|hye|
|srq|jpn|mor|gnb|kqc|ind|teo|
|ron|pam|spa|bco|aey|kdi|zsm|
|tfr|vie|tzo|tvk|mhr|bgr|gbr|
|mcb|tbo|kez|aoz|nvm|kor|aze|
|pes|knj|adj|fra|dng|bmq|swe|
|pnc|con|hla|ktm|mal|cgc|sah|
|spa|ixl|dig|meq|sun|mam|cui|
|nhw|mna|agw|srn|bvz|eng|bel|
|amk|hun|kgk|tsg|cbr|cym|nmf|
|kua|afr|ilo|lit|fra|bzj|old|
|shi|zho|kyq|bug|mlp|ons|anv|
|quz|tpz|nav|lzh|cao|tcc|faa|
|omw|hva|prk|xho|nno|kjh|gui|
|khm|dje|ksr|bis|otm|ind|btt|
|bbc|ara|men|msy|eng|chq|tos|
|rus|xho|vie|acu|mjc|msc|got|
|trn|cul|pon|ssg|chk|agr|eng|
|toi|nhr|kmr|mai|eng|tir|on|
|bsn|gvn|kab|kor|akb|mbt|tuk|
|yuw|cok|bfd|bps|mfi|war|fra|
|nko|kno|xsu|lwo|kik|wol|ell|
|wrk|pne|ium|sqi|cap|lee|pah|
|maa|slk|mya|kdl|jmc|nia|kqf|
|hag|nbq|gng|cme|prs|ind|hnj|
|taw|deu|xbi|pmx|yan|cpb|fub|
|mav|rus|hra|zpc|afr|hun|bef|
|qul|trq|wbp|mek|kpj|eve|tzh|
|ssx|kmm|agm|glv|biv|ksw|bcc|
|zat|kac|ldi|kwj|ces|bmk|poi|
|crs|cac|fad|fij|aym|cot|gul|
|lsm|cha|ell|nas|eng|suk|awi|
|wos|ukr|ita|eng|dgc|att|ita|
|kud|byr|gug|yaq|esk|moh|amn|
|kqy|mkd|knf|eng|sps|zab|pkb|
|guz|xav|urd|gyr|stn|alt|mtj|
|hop|acf|ubr|imo|zpu|plt|mww|
|bam|sey|ces|dik|twi|poh|atb|
|ign|xuo|v|gnn|amx|kqo|bul|
|enm|oss|kde|tpi|bcc|aeu|sgw|
|tbc|cat|mcn|muy|tso|dyo|cop|
|nnh|quc|sxn|ded|mir|ubu|rus|
|hun|yua|zho|kat|hin|bmb|mbb|
|mmo|btx|tlb|ady|arn|spl|msa|
|ell|smk|aoi|mph|agd|gdr|bar|
|dts|ffm|yue|alt|fij|dan|nct|
|wmt|snn|npl|nhx|bxh|pis|eng|
|dhg|kqp|ntp|bkq|nob|lif|myv|
|tzo|pbc|wed|kum|por|rwo|jae|
|hin|mcq|kaa|nnw|iry|cwt|bhl|
|tha|buk|deu|mzk|sun|cjs|uri|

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