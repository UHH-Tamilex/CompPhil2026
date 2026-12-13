# Computational Philology

## University of Hamburg, Winter semester 2026/27

### Mondays 

* **10:15–11:45 CET (Germany, France, etc.)**
* **09:15–10:45 GMT (UK)**
* **13:45–15:15 IST (India; 14:45–16:15 from week 3)**
* **15:15–16:45 ICT (Thailand; 16:15–17:45 from week 3)**
* **17:15–18:45 JST (Japan; 18:15–19:45 from week 3)**

How can technology aid us in philological work — understanding, contextualizing, and critically editing texts? This seminar will explore a number of tools and techniques, and discuss approaches to working with a single manuscript, multiple witnesses texts, or a whole corpus in multiple languages. Examples will be drawn variously from Pali, Sanskrit, Tamil, & Tibetan, depending on interest, but the course material should be general enough for participants working in other languages as well.

The central idea for this seminar is to approach philology through the lens of computation, both practically and theoretically. Since many people in the department work on critical editions, one main thread of the seminar will be the process of creating a digital edition. But along the way, we will also touch upon manuscript studies and corpus linguistics, and draw insights from biology, computer science, folklore studies, graphic design, and philosophy.

## Week 1 | 12 October | Introductions & warm-ups

We will begin by introducing ourselves, what we're working on, and what we hope to get out of all this. We can consider fine-tuning the material that we will cover in the following sessions, so that it's tailored to everyone's interests (e.g., how much math can a philologist reasonably handle? What about philosophy?)

As a warm-up exercise, we will practice searching through a text corpus using regular expressions. Having a corpus — and knowing how to search it — should be a basic tool in everyone's toolbelt, but it's also something that's never usually formally taught or explained. I will prepare corpora for Sanskrit, Pali, Tamil, and Tibetan, in case someone doesn't yet have one. We will return to regular expressions in week 5.

For the course, everyone should have installed some software designed to edit code. If you don't have one, download VSCodium: [vscodium.com](https://vscodium.com/)

**Keywords**: regex, search pattern, string, wildcard

**Skills unlocked**: searching a corpus with regular expressions

### Bibliography

Friedl, Jeffrey E. F. 2006. *Mastering Regular Expressions.* Third edition. Sebastopol, CA: O'Reilly.


## Week 2 | 19 October | Transcription as interpretation

We work primarily with texts, but where do these texts come from? Many of us will answer that we work from manuscripts, but reading a manuscript is not always so straightforward. Keeping in mind the fundamental philosophical issues inherent in language, cognition, and knowledge production, we will introduce TEI XML and explore the different degrees of diplomacy that can be employed when transcribing a manuscript.

For the next couple of weeks, we will practice transcribing manuscripts using the TST editor: [tst-project.github.io/editor](https://tst-project.github.io/editor/)

**Keywords**: folio, recto, verso, IIIF

**Skills unlocked**: Unicode homograph attack

### Bibliography

Borges, Jorge Luis. 1946. "Del rigor en la ciencia." *Los Anales de Buenos Aires* 3: 53.

Borges, Jorge Luis. 1966. "Del rigor en la ciencia." In *Historia universal de la infamia*. Sexta impresión. Buenos Aires: Emecé editores. 131–132.

Borges, Jorge Luis. 1972. "Of Exactitude in Science." In *A Universal History of Infamy*. Translated by Norman Thomas di Giovanni. New York: E. P. Dutton & Co. 141.

Brandt, Carmen & Pushkar Sohoni. 2018. "Script and identity ― the politics of writing in South Asia: an introduction." _South Asian History and Culture_ 9(1): 1–15.

Technical Committee ISO/TC 46 Subcommittee SC 2. 2001. _ISO 15919: Transliteration of Devanagari and related Indic scripts into Latin characters._ First edition. International Organization for Standardization: Switzterland.

Meletis, Dimitrios &amp; Christa Dürscheid. 2022. _Writing Systems and Their Use: An Overview of Grapholinguistics._ Berlin: De Gruyter Mouton. [doi:10.1515/978311075783](https://library.oapen.org/handle/20.500.12657/57214)

Schmalz, X., E. Marinus, M. Coltheart, et al. 2015. "Getting to the bottom of orthographic depth." _Psychonomic Bulletin & Review_ 22:1614–1629. [doi:10.3758/s13423-015-0835-2](https://doi.org/10.3758/s13423-015-0835-2)

Suzuki, Hiroaki et al. 2019. "ShamFinder: An Automated Framework for Detecting IDN Homographs." _IMC '19: Proceedings of the Internet Measurement Conference._ 449–462. [doi:10.1145/3355369.3355587](https://doi.org/10.1145/3355369.3355587)


## Week 3 | 26 October | Seeing what we want to see

We will continue to discuss the limits of transcription by looking at various examples across manuscript cultures. Every transcription practice has advantages and trade-offs, but is there a practical compromise that we can settle upon that doesn't lose too much information, yet still captures enough of the manuscript for our research purposes? In week 6, we will explore this question further, and link it up with broader philosophical debates on the nature of cognition.

**Keywords**: diplomatic edition, grapheme

**Skills unlocked**: transcription using TEI XML

### Bibliography

Bucher, Konrad. 2023. "Towards an ultra-diplomatic transcription of Wittgenstein's Nachlass." *Nordic Wittgenstein Review* 11. [doi:10.15845/nwr.v11.3655](https://doi.org/10.15845/nwr.v11.3655)

Formigatti, Camillo. 2025. "&lt;title type='main'&gt;From the Shelves to the Web: Cataloguing Sanskrit Manuscripts in the Digital Era&lt;/title&gt;." In _South-Indian Manuscripts in Hamburg and Paris: Paratexts & Provenance._ Edited by Emmanuel Francis & Eva Wilden. Hamburg: Department of Indian & Tibetan Studies, Universität Hamburg. [doi:10.25592/uhhfdm.18222](https://www.fdr.uni-hamburg.de/record/18223)

Fowler, Robert L. 2024. "The Herculaneum Papyri." _Manuscript Text and Cultures_ 3(1): 84–105. [doi:10.56004/v3.1rlf](https://doi.org/10.56004/v3.1rlf)

Gough, Archibald Edward. 1878. _Papers relating to the collection and preservation of the reords of ancient Sanskrit literature in India._ Calcutta: Office of Superintendent of Government Printing. [urn:oclc:record:1050259780](https://archive.org/details/papersrelatingto00gougrich/)

Hiralal, Rai Bahadur. 1926. _Catalogue of Sanskrit & Prakrit Manuscripts in the Central Provinces and Berar._ Nagpur: Government Press. [ark:/13960/t51g6351j](https://archive.org/details/in.ernet.dli.2015.107162/)

Kierkegaard, Søren. 1920. *Samlede Værker: Enten ― Eller. Andet Bind.* Edited by Anders Bjørn Drachmann et al. Kjøbenhavn: Gyldendal. [332](https://archive.org/details/enteneller02kier/page/332/mode/1up)–[335](https://archive.org/details/enteneller02kier/page/335/mode/1up).

Kierkegaard, Søren. 1978. "The Wife of the Orientalist." In *Parables of Kierkegaard.* Edited by Thomas C. Oden. Princeton: Princeton University Press. 126–127.

Korzybski, Alfred. 1958. "On Structure." In *Science and Sanity: An Introduction to Non-Aristotelian Systems and General Semantics*. Fourth edition. New York: Institute of General Semantics. 55–65.

Kriesel, D. 2015. "Lies, damned lies, and scans." Paper presented at FroSCon, University of Applied Science, Sankt Augustin, August. [www.dkriesel.com/en/blog/2013/0802_xerox-workcentres_are_switching_written_numbers_when_scanning](https://www.dkriesel.com/en/blog/2013/0802_xerox-workcentres_are_switching_written_numbers_when_scanning)

TEI Consortium. 2026. "TEI: Guidelines for Electronic Text Encoding and Interchange." *Text Encoding Initiative*. Last updated 28 July. [www.tei-c.org/release/doc/tei-p5-doc/en/html](https://www.tei-c.org/release/doc/tei-p5-doc/en/html/index.html)

## Week 4 | 2 November | Reading outside the box

Until now, we have focused on transcribing the main text of the manuscript, but there is a lot of information outside of that text that might be interesting for our research. Paratexts, in particular, give us a window into the life of the scribe and the context in which the text was copied. Marginal notes might contain snippets from lost texts. And non-textual information, such as leaf material, folio size, stringhole distance, and margin proportions, open up possibilities to study how written culture and technology spread across time and space.

**Keywords**: blessing, colophon, completion statement, marginalia

**Skills unlocked**: paratext sleuthery

### Bibliography

Epishkina, Anna, et al. 2024. "Historical notes on Russian cryptography." _Journal of Computer Virology and Hacking Techniques_ 20: 277–293. [researchgate.net/publication/370774696_Historical_notes_on_Russian_cryptography](https://www.researchgate.net/publication/370774696_Historical_notes_on_Russian_cryptography)

Formigatti, Camillo. 2022. "Colophons in Fourteenth-Century Nepalese Manuscripts: Materials for the Study of the Nepalese Renaissance (I)." In *The Syntax of Colophons: A Comparative Study across Pothi Manuscripts.* Edited by Nalini Balbir & Giovanni Ciotti. Berlin: De Gruyter. [doi:10.1515/9783110795271-003](https://www.degruyterbrill.com/document/doi/10.1515/9783110795271-003/html)

Franceschini, Marco. 2025. "On the Wrong Dates in the Colophons of Tamil Nadu Manuscripts: Data, Observations, Interpretative Hypotheses." In *Praśasti: Studies in Indology Presented to Nalini Balbir by Colleagues, Students, and Friends.* Edited by Jérôme Petit & Georges-Jean Pinault. Halle an der Saale: Universitätsverlag Halle-Wittenberg. [fid4sa-repository.ub.uni-heidelberg.de/4643/13/Franceschini Praśasti.pdf](https://fid4sa-repository.ub.uni-heidelberg.de/4643/13/Franceschini%20Pras%CC%81asti.pdf)

Heron-Allen, Edward. 1931. _The gods of the fourth world: being prolegomena towards a discourse upon the Buddhist religion and its acquired pantheon._  Pelican Press: London.

Li, Charles. 2025. "Scribes, editors, & librarians between tradition and modernity in late colonial India." In *South-Indian Manuscripts in Hamburg and Paris: Paratexts and Provenance.* Edited by Emmanuel Francis & Eva Wilden. Hamburg: Department of Indian & Tibetan Studies. [tst-project.github.io/cordier](https://tst-project.github.io/cordier/)

Muroya Yasutaka. 2010.  "A Study on the Marginalia in Some Nyāyamañjarī Manuscripts: The Reconstruction of a Lost Portion of the Nyāyamañjarīgranthibhaṅga." *Wiener Zeitschrift für die Kunde Südasiens* LII-LIII: 213–267. [austriaca.at/0xc1aa5572%200x002452ac.pdf](https://austriaca.at/0xc1aa5572%200x002452ac.pdf)

Nosnitsin, Denis. 2015. "Deconstructing a manuscript collection: the case of Araʿro Täklä Haymanot (Gulo Mäḵäda, East Tǝgray)." In _Essays in Ethiopian Manuscript Studies,_ ed. A Bausi et al. Harrassowitz Verlag. 23–58. [https://academia.edu/38102816/Denis_Nosnitsin_Deconstructing_a_manuscript_collection_the_case_of_Araʿro_Täklä_Haymanot_Gulo_Mäḵäda_East_Tǝgray_](https://www.academia.edu/38102816/Denis_Nosnitsin_Deconstructing_a_manuscript_collection_the_case_of_Ara%CA%BFro_T%C3%A4kl%C3%A4_Haymanot_Gulo_M%C3%A4%E1%B8%B5%C3%A4da_East_T%C7%9Dgray_) 

Prakash, Pranav. 2024. “Paratexting Persian Purāṇas: Probing Religious and Communal Boundaries in South Asian History.” *Textual Cultures: Texts, Contexts, Interpretation* 17(2): 157–193. [doi:10.14434/tc.v17i2.40322](https://doi.org/10.14434/tc.v17i2.40322)

Oberliesen, Rolf. 1982. _Information, Daten, und Signale: Geschichte technischer Informationsverarbeitung._ Hamburg: Rowohlt Taschenbuch Verlag.

victornpb. 2024. "Photo Measurement Tool." _GitHub._ [github.com/victornpb/measure](https://github.com/victornpb/measure)

Yano M. & Fushimi M. 2004. "Pancanga (version 3.14)." _Kyoto Sangyo University._ [www.cc.kyoto-su.ac.jp/~yanom/pancanga](https://www.cc.kyoto-su.ac.jp/~yanom/pancanga/index.html)

## Week 5 | 9 November | Tokenization I: Meaning(full|less) parts

In order to compare two texts, we first need to split the text up into tokens. These tokens might be words, syllables, characters, or other units of comparison — even motifs, depending on the research question. We will explore these options as they apply to different languages and manuscript practices, and reflect on how tokenization embodies our assumptions about textual transmission.

**Keywords**: akṣara, character, eḻuttu, token

**Skills unlocked**: double articulation

### Bibliography

de Boer, Bart, Wendy Sandler, & Simon Kirby, eds. 2012. "New perspectives on duality of patterning." _Language and Cognition_ 4(4): 251–259.

Centre for Sign Linguistics and Deaf Studies. 2026. "Module 5 ― Sign Phonetics and Phonology: Duality fo patterning." _The Asia-Pacific University Consortium for Sign Linguistics._ [cslds.org/apsl-consortium/sign-linguistics/5-sign-phonetics-and-phonology-duality-of-patterning](http://www.cslds.org/apsl-consortium/sign-linguistics/5-sign-phonetics-and-phonology-duality-of-patterning/)

Konrad, Reiner et al. 2020. "dgskorpus_ber_09: Sylvester and Tweety." _DGS-Korpus, 3rd release._ [doi:10.25592/dgs.corpus-3.0-text-1419126](https://www.sign-lang.uni-hamburg.de/meinedgs/html/1419126_en.html)

Ladd, D Robert. 2012. "What is duality of patterning, anyway?" _Language and Cognition_ 4(4): 261–273.

Li, Charles. 2020–2026. "Quick palaeographer." _GitHub._ [github.com/chchch/quick-palaeographer](https://github.com/chchch/quick-palaeographer/)

Eltschinger, Vincent. 2023. "What Comes First, Word or Sentence Meaning? Dharmakīrti as a Contextualist." In *To the Heart of Truth: felicitation volume for Eli Franco on the occasion of his seventieth birthday.* Edited by Hiroko Matsuoka et al. Wien: Universität Wien. [www.academia.edu/108838314/What_Comes_First_Word_or_Sentence_Meaning_Dharmak%C4%ABrti_as_a_Contextualist](https://www.academia.edu/108838314/What_Comes_First_Word_or_Sentence_Meaning_Dharmak%C4%ABrti_as_a_Contextualist)

Share, David L. &amp; Peter T. Daniels. "Aksharas, alphasyllabaries, abugidas, alphabets and orthographic depth: Reflections on Rimzhim, Katz and Fowler (2014)." _Writing Systems Research_ 8(1): 17–31.

Subramania Iyer, K. A., trans. 1977. _The Vākyapadīya of Bhartṛhari: Kāṇḍa II._ Delhi: Motilal Banarsidass.

Tehrani, Jamshid J. 2013. "The Phylogeny of Little Red Riding Hood." *PLoS ONE* 8(11): e78871. [doi:10.1371/journal.pone.0078871](https://doi.org/10.1371/journal.pone.0078871)

Volterra, Virginia. 2014. "Chi ha paura della lingua dei segni?" _Psicologia clinica dello Sviluppo_ XVIII(3): 425–477. [lissubito.com/wp-content/uploads/2015/10/Volterra-chi-ha-paura-dei-segni.pdf](https://www.lissubito.com/wp-content/uploads/2015/10/Volterra-chi-ha-paura-dei-segni.pdf) 


## Week 6 | 16 November (via Zoom) | Tokenization II: Do we even need grammar?

In recent years, more complex methods of tokenization have been employed for doing work such as large-scale comparison of documents, and notably, training large language models. We will look at some of these methods, such as ngrams (originally termed "shingles") and byte-pair encoding, which was initially developed for data compression. Along the way, we will reflect on how well compression represents how we understand and cognize the world. We will return to ngrams and compression, in a more practical sense, in week 10.

**Keywords**: byte-pair encoding, ngram, normalization, resemblance

**Skills unlocked**: human cognition

### Bibliography

Arazi, Benjamin. 1988. _A Commonsense Approach to the Theory of Error Correcting Codes._  Cambridge, Mass: Massachusetts Institute of Technology.

Broder, Andrei Z. et al. 1997. "Syntactic clustering of the Web." *Computer Networks and ISDN Systems* 29: 1157–1166.

Castles, Anne et al. 2018. "Ending the Reading Wars: Reading Acquisition From Novice to Expert." _Psychological Science in the Public Interest_ 19(1): 5–51. [doi:10.1177/1529100618772271](https://www.psychologicalscience.org/publications/ending-the-reading-wars-reading-acquisition-from-novice-to-expert.html)

Delétang, Grégoire et al. 2024. "Language Modeling is Compression." ICLR 2024. [arxiv:2309.10668](https://arxiv.org/abs/2309.10668)

Filliozat, Pierre-Sylvain. 2004. "Ancient Sanskrit Mathematics: An Oral Tradition and a Written Literature." In *History of Science, History of Text.* Edited by Karine Chemla. 137–157.

Jelinek, Frederick. 2005. "Some of my Best Friends are Linguists." _Language Resources and Evaluation_ 39: 25–34. [doi:10.1007/s10579-005-2693-4](https://link.springer.com/article/10.1007/s10579-005-2693-4)

Karpathy, Andrej. 2024. "minbpe: Minimal, clean code for the Byte Pair Encoding (BPE) algorithm commonly used in LLM tokenization." *GitHub*. [github.com/karpathy/minbpe](https://github.com/karpathy/minbpe)

Liu Ting-Chun & Leon-Etienne Kühr. 2025. "51 Ways to Spell the Image Giraffe: The Hidden Politics of Token Languages in Generative AI." Paper presented at 39C3, Congress Center Hamburg, 28 December. [media.ccc.de/v/39c3-51-ways-to-spell-the-image-giraffe-the-hidden-politics-of-token-languages-in-generative-ai](https://media.ccc.de/v/39c3-51-ways-to-spell-the-image-giraffe-the-hidden-politics-of-token-languages-in-generative-ai)

Sennrich, Rico et al. 2016. "Neural Machine Translation of Rare Words with Subword Units." _arXiv._ [arXiv:1508.07909](https://arxiv.org/abs/1508.07909)

Wilkenfeld, Daniel A. 2018. "Understanding as compression." *Philosophical Studies* 176: 2807–2831.


## Week 7 | 23 November | Alignment I: From DNA to akṣaras

The problem of comparing two texts is known as the pairwise alignment problem. In this session, we will introduce the algorithm and consider the different parameters that can be used to fine-tune it. This session can contain as little or as much math as is bearable; it is usually enough to press a button and get results without understanding the underlying process. But a little understanding will enable you to adjust the software to better suit your needs.

**Keywords**: Needleman-Wunsch, affine/linear gap penalty

### Bibliography

Flouri, Tomáš, et al. 2015. "Are all global alignment algorithms correct?" bioRxiv. [doi:10.1101/031500](https://doi.org/10.1101/031500)

Gotoh Osamu. 1982. "An Improved Algorithm for Matching Biological Sequences." *Journal of Molecular Biology* 162: 705–708.

Groot Koerkamp, Ragnar. 2025. "Optimal Throughput Bioinformatics." PhD Thesis, ETH Zurich. [doi:10.3929/ethz-c-000783091](https://doi.org/10.3929/ethz-c-000783091)

Needleman, S. B. & C. D. Wunsch. 1970. "A General Method Applicable to the Search for Similarities in the Amino Acid Sequence of Two Proteins." *Journal of Molecular Biology* 48: 443–453.

Sung Wing-Kin. 2009. *Algorithms in Bioinformatics: A Practical Introduction*. London: CRC Press.


## Week 8 | 30 November | Alignment II: The Holy Grail

Most texts that we work on are present in more than two manuscripts, so we will need to solve the multisequence alignment problem in order to collate them. However, it has been shown that this problem has a computational complexity such that it is practically unsolvable as the number of texts, and their length, grow large. This session will introduce a practical algorithm that will produce a fairly accurate collation of a multiwitness text in a reasonable amount of time. As with last week, if you are not interested in the math, it is enough to know how to press a button.

**Keywords**: distance matrix, heuristic

**Skills unlocked**: automatic text collation

### Bibliography

Aaronson, Scott. 2012. "Why Philosophers Should Care about Computational Complexity." In Copeland, B. Jack et al., eds., _Computability: Turing, Gödel, Church, and Beyond._ Cambridge, Mass: MIT Press. [arxiv:1108.1791](https://arxiv.org/abs/1108.1791)

Becker, Felix, & Mario Stanke. 2024. "learnMSA2: deep protein multiple alignments with large language and hidden Markov models." _Bioinformatics_ 40: ii79-ii86. [doi:10.1093/bioinformatics/btae381](https://doi.org/10.1093/bioinformatics/btae381)

Bonizzoni, Paola, & Gianluca Della Vedova. 2001. "The complexity of multiple sequence alignment with SP-score that is a metric." _Theoretical Computer Science_ 259: 63–79. [doi:10.1016/S0304-3975(99)00324-2](https://doi.org/10.1016/S0304-3975(99)00324-2)

Edgar, Robert C. 2004. "MUSCLE: multiple sequence alignment with high accuracy and high throughput." _Nucleic Acids Research_ 32(5): 1792–1797. [doi:10.1093/nar/gkh340](https://doi.org/10.1093/nar/gkh340)

Gusfield, Dan. 1997. "Multiple String Comparison — The Holy Grail." In *Algorithms on Strings, Trees, and Sequences.* Cambridge: Cambridge University Press. 332–369.

Henikoff, Steven & Jorja G. Henikoff. 1992. "Amino acid substitution matrices from protein blocks." _Proceedings of the National Academy of Sciences of the United States of America_ 89(22): 10915–10919. [doi:10.1073/pnas.89.22.10915](https://doi.org/10.1073/pnas.89.22.10915)

Impagliazzo, Russell. 1995. "A personal view of average-case complexity." _Proceedings of Structure in Complexity Theory. Tenth Annual IEEE Conference,_ 134–147. 

Thompson, Julie D. et al. 1994. "CLUSTAL W: improving the sensitivity of progressive multiple sequence alignment through sequence weighting, position-specific gap penalties and weight matrix choice." _Nucleic Acids Research_ 22(22): 4573–4680. [doi:10.1093/nar/22.22.4673](https://doi.org/10.1093/nar/22.22.4673)

Wang Lusheng & Jiang Tao. 1994. "On the complexity of multiple sequence alignment." *Journal of Computational Biology* 1(4): 337–348. 

## Week 9 | 7 December | The critical apparatus

Once our witnesses are collated, we can finally create a critical apparatus for our text edition. This session will introduce Saktumiva, a tool for creating digital editions, based on diplomatic manuscript transcriptions and using the algorithms discussed in the previous sessions. In the course of the previous weeks, if you have prepared manuscript transcriptions, this week, you can set up a Saktumiva project and collate them to produce a critical apparatus. We will also briefly touch on version control using git and putting your edition online using GitHub.

**Keywords**: variant reading, apparatus registers, sources, parallels, testimonia, reproducibility

**Skills unlocked**: creating an online digital edition

### Bibliography

Fanelli, Daniele. 2017. "Is science really facing a reproducibility crisis, and do we need to?" _Proceedings of the National Academy of Sciences_ 115(11): 2628–2631. [doi:10.1073/pnas.1708272114](https://doi.org/10.1073/pnas.1708272114https://doi.org/10.1073/pnas.1708272114)

Gengler, Olivier. 2020. "Michael Fourmont and His Forgeries." In Michel, Cécile, ed., _Fakes and Forgeries of Written Artefacts from Ancient Mesopotamia to Modern China._ Berlin: De Gruyter. [doi:10.1515/9783110714333](https://doi.org/10.1515/9783110714333)

Giannouli, Antonia. 2015. "Critical editions and the complementary apparatuses to a critial apparatus." *COMSt Bulletin* 1(1): 21–28. [www.aai.uni-hamburg.de/en/comst/pdf/bulletin1/pp21-28.pdf](https://www.aai.uni-hamburg.de/en/comst/pdf/bulletin1/pp21-28.pdf)

Ioannidis, John P. A. 2005. "Why Most Published Research Findings Are False." _PLOS Medicine_ 19(8P: e1004085. Corrected 2022. [doi:10.1371/journal.pmed.1004085](https://doi.org/10.1371/journal.pmed.1004085)

Li, Charles. 2022. "'Akālaka': A lexical phantom in Buddhist Hybrid Sanskrit." Shidnij svit 4: 203–210. [doi:10.15407/orientw2022.04.203](https://doi.org/10.15407/orientw2022.04.203)

Miyakawa, Tsuyoshi. 2020. "No raw data, no science: another possible source of the reproducibility crisis." _Molecular Brain_ 13(24). [doi:10.1186/s13041-020-0552-2](https://doi.org/10.1186/s13041-020-0552-2)

Ponuthorai, Prem Kumar & Jon Loeliger. 2022. *Version Control with Git.* Third edition. Sebastopol, CA: O'Reilly.

Rocher, Ludo. 1984. _Ezourvedam: A French Veda of the Eighteenth Century._ Amsterdam: John Benjamins.

Sandve, Geir Kjetil et al. 2013. "Ten Simple Rules for Reproducible Computational Research." *PLoS Computational Biology* 9(10): e1003285.  [doi:10.1371/journal.pcbi.1003285](https://doi.org/10.1371/journal.pcbi.1003285)

Serra-Garcia, Marta & Uri Gneezy. 2021. "Nonreplicable publications are cited more than replicable ones." _Science Advances_ 7(21): eabd1705. [doi:10.1126/sciadv.abd1705](https://doi.org/10.1126/sciadv.abd1705)

## Week 10 | 14 December | Visual design

Visual diagrams, like a critical apparatus, represent the end result of a long process of abstraction. This week, we will take a break from the technical and theoretical material and delve into the practice of presenting your research results visually. We will take a tour through different charts, graphs, and schematics, and think about which of them are appropriate for what types of data. We will also touch on issues of accessibility.

**Keywords**: chartjunk, cognitive load, data-ink ratio, visual hierarchy

**Skills unlocked**: minimalist aesthetic sensibility

### Bibliography

Bateman, Scott, et al. "Useful Junk? The Effect of Visual Embellishment on Comprehension and Memorability of Charts." _CHI 2010,_ April 10–15, Atlanta, Georgia. [sites.stat.columbia.edu/gelman/communication/Bateman2010.pdf](https://sites.stat.columbia.edu/gelman/communication/Bateman2010.pdf)

Beattie, Vivien & Michael John Jones. 1992. "The Use and Abuse of Graphs in Annual Reports: Theoretical Framework and Empirical Study." _Accounting and Business Research_ 22(88): 291–303. [doi:10.1080/00014788.1992.9729446](https://doi.org/10.1080/00014788.1992.9729446)

Bernhard, Jenny & Nathaniel Vaughn Kelso. 2007. "Color Design for the Color Vision Impaired." _Cartographic Perspectives_ 58: 61–67. [doi:10.14714/CP58.270](https://doi.org/10.14714/CP58.270)

Brewer, Cynthia. 2016. *Designing Better Maps.* Second edition. Redlands, CA: Esri Press.

European Union. 2023. "Data Visualization Guide."  *European Data.* [data.europa.eu/apps/data-visualisation-guide](https://data.europa.eu/apps/data-visualisation-guide/)

Galiano, Anna Rita, et al. 2023. "Luciole, a new font for people with low vision." _Acta Psychologica_ 236: 103926. [doi:10.1016/j.actpsy.2023.103926](https://doi.org/10.1016/j.actpsy.2023.103926)

Inoue, Yuta et al. 2026. "Four-Coloring Planar Graphs in Linear Time." _arXiv._ [arXiv:2610.39753](https://arxiv.org/abs/2610.39753)

Kangas, Brian D. 2012. "Not Waving but Drowning: A Review of Tufte's *The Cognitive Style of Powerpoint.*" *International Journal of Teaching and Learning in Higher Education* 24(3): 412–423. [files.eric.ed.gov/fulltext/EJ1000695.pdf](https://files.eric.ed.gov/fulltext/EJ1000695.pdf)

Koponen, Kuuso & Jonatan Hildén. 2019. "Visual variables sheet." In _Data visualization handbook._ Espoo: Aalto University. [www.datavizhandbook.info](https://www.datavizhandbook.info/)

Lonsdale, Maria dos Santos. 2016. "Typographic features of text and their contribution to the legibility of academic reading materials: An empirical study." _Visible Language_ 50(1): 79–111. [journals.uc.edu/index.php/vl/article/view/5914](https://journals.uc.edu/index.php/vl/article/view/5914)

Morris, Errol. 2012. "Hear, All Ye People; Hearken, O Earth (Part 1)." _The New York Times._ August 8. [archive.nytimes.com/opinionator.blogs.nytimes.com/2012/08/08/hear-all-ye-people-hearken-o-earth/](https://archive.nytimes.com/opinionator.blogs.nytimes.com/2012/08/08/hear-all-ye-people-hearken-o-earth/)

Tufte, Edward R. 1997. *Visual Explanations: Images and Quantities, Evidence and Narrative.* Cheshire, CT: Graphics Press.

Tufte, Edward R. 2007. *The Visual Display of Quantitative Information.* Second edition. Cheshire, CT: Graphics Press.

## Week 11 | 4 January | Text transmission & evolution

Philologists call it a stemma codicum, and biologists call it a phylogenetic tree, but its function is the same — to hypothesize how a text has changed over time, or its evolutionary history. As with all models, there are many caveats to be aware of. In this session, we will look at different methods for inferring a tree and then discuss what that tree represents. We will also touch on networks, an alternative representation of textual variation.

**Keywords**: contamination, network, stemma, tree, recension

### Bibliography

Baldauf, Sandra L. 2003. "Phylogeny for the faint of heart: a tutorial." *Trends in Genetics* 19(6): 345–351. [researchgate.net/publication/10712132_Phylogeny_for_the_faint_of_heart_A_tutorial](https://researchgate.net/publication/10712132_Phylogeny_for_the_faint_of_heart_A_tutorial)

Cilibrasi, Rudi & Paul M. B. Vitányi. 2005. "Clustering by Compression." *IEEE Transactions on Information Theory* 51(4): 1523–1545. [arxiv:cs/0312044](https://arxiv.org/abs/cs/0312044)

Huson, Daniel H. & Bryant, David. 2006. "Application of Phylogenetic Networks in Evolutionary Studies." Molecular Biology and Evolution 23(2): 254–267. [academic.oup.com/mbe/article/23/2/254/1118872](https://academic.oup.com/mbe/article/23/2/254/1118872)

de Pinna, Mário et al. 2016. "Unrooted trees discovered independently in philology and phylogenetics: a remarkable case of methodological convergence." *Systematics and Biodiversity* 14(4): 317–326.

Roelli, Philipp, ed. 2020. *Handbook of Stemmatology: History, Methodology, Digital Approaches.* Berlin: De Gruyter. [doi:10.1515/9783110684384](https://doi.org/10.1515/9783110684384)

## Week 12 | 11 January | Text transmission & evolution

Both biologists and philologists have come up with methods for reconstructing a text based on a tree. In this session, we will compare two approaches — one biological, and the other philological — and see how the results might differ.

**Keywords**: ancestral reconstruction, "majority" reading

**Skills unlocked**: reconstructing a text based on a tree

### Bibliography

Fitch, Walter M. 1971. "Defining the course of Evolution: Minimum change for a specific tree topology." *Systematic Zoology* 20: 406–416. [jstor.org/stable/2412116](https://jstor.org/stable/2412116)

Maas, Paul. 1957. *Textkritik.* Leipzig: B. G. Teubner.

Maas, Paul. 1958. *Textual Criticism*. Translated by B. Flower. Oxford: Clarendon Press.

Trovato, Paolo. 2014. *Everything You Always Wanted to Know about Lachmann’s Method*. Translated by F. Poole. Padova: liberiauniversitaria.it.


## Week 13 | 18 January | Text transmission & evolution

The stemmatic method has sometimes been derided as overly "mechanical," and some editors have turned to other methods of editing. But, especially when working with many manuscript witnesses, a stemmatic hypothesis can be a very useful tool to check your own intuitions as an editor. We will consider some different attitudes to "Lachmann's method" and look at textual examples where a stemma and an editor's judgment differ.

**Keywords**: emendation, vulgate

**Skills unlocked**: critical judgment

### Bibliography

Bakker, Hans T. 2019. "Some Methodological Considerations with Respect to the Critical Edition of Puranic Literature." In *Holy Ground: Where Art and Text Meet.* Leiden: Brill. 175–184. <https://doi.org/10.1163/9789004412071_010>

Biardeau, Madeleine. 1968. "Some More Considerations About Textual Criticism." *Purāṇa* X(2): 115–123.

Katre, S. M. & P. K. Gode. 1941. *Introduction to Indian Textual Criticism.* Bombay: Karnatak Publishing House. [archive.org/details/IntroductionToIndianTextualCriticismS.M.Kartre](https://archive.org/details/IntroductionToIndianTextualCriticismS.M.Kartre)


## Week 14 | 25 January | And beyond

Although much of this course has been focused on creating a critical edition from multiple manuscript witnesses, the concepts and techniques that we have learned can be used for other kinds of research as well. We have briefly touched on these in the previous sessions, and in this final session, we will look a bit more in depth at some possible studies that you, a computational philologist, can now go forth and explore.

**Achievement**: you are a computational philologist

### Bibliography

The Endings Project Team. 2025. "The Endings Project." Last modified 3 January. [endings.uvic.ca](https://endings.uvic.ca)

Tumadóttir, Anna. 2026. "A Principled Approach as the Sands Shift." Creative Commons. 21 September. [creativecommons.org/2026/09/21/a-principled-approach-as-the-sands-shift/](https://creativecommons.org/2026/09/21/a-principled-approach-as-the-sands-shift/)


