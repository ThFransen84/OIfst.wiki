For the code accompanying my Ph.D. thesis, click [here](https://github.com/ThFransen84/OIfst).

# Download
An electronic copy of the thesis is available [here](http://www.tara.tcd.ie/handle/2262/89498). There are character encoding problems on this portal—please find the abstract in pdf format [here](https://github.com/ThFransen84/OIfst/blob/master/thesis_abstract.pdf). Chapter 4 (pp. 55–104) in the thesis describes the FST implementation in great detail.

# Errata 
(including clarifications) 

| Section/page      | Erratum           | 
| ------------- |:-------------| 
| 1.2, p. 5 | <strike>consonant (clusters)</strike> consonantal digraphs |  
| p. 62 | I do not **systematically** include |   
| p. 63 | read ~~read~~ |  
| 4.3.4, p. 64  | creating new mappings as part of a subsequent transducer **by means of an operation known as composition**. |
| 4.3.4, p. 64  | unlenited *m* and *n* as ˆM and ˆN, **respectively**. |
| footnote 12, p. 64 | <strike>în</strike> ^ in  |  
| p. 65  | <strike>by</strike> be by-passed |  
| p. 65 | <strike>LEXICON A)</strike> (LEXICON X) |  
| 4.4.3, p. 70 (clarification)    | There is an apparent contradiction between the statement that my implementation choices have "pre-empted what would be covered in the tokenization/pre-processing stage", and the open question in 4.4.2 (p. 69) "whether morphological analysis should be preceded by tokenization, or whether both activities should be integrated as part of one model". It should be borne in mind that my morphological FST can currently only successfully deal with typographic variation (hyphens, mid-high dots or no spacing) relative to combinations of those proclitics and (monolithic) stems that have been encoded in the lexicon. | 
| p. 74 | One <strike>(</strike>or more<strike>)</strike> monolithic stems |   |
| p. 97 | <strike>mut.script</strike> mutation.script  |
| p. 97 | ~~an~~ the initial consonant<b>s</b> *l*, *n* and *r*, |
| p. 97 | single *l/n/r* for these **initial** sounds |
| 6.4.3, p. 131 |  can be linked **to** its lemma.  |
| 6.5, p. 134 |  'illumines'**)**.  | 
| 6.5, p. 134 |  Old and Modern **Irish**  |
| 6.5, p. 135 |  <strike>the tools for modern language</strike> tools for the modern language  | 
| p. 136 |  dealing with non-standard ~~language~~ texts,  | 
| Bibliography, p. 141|  Kyle P. Johnson, et al. 2014–2017 appears under 'K' but should appear under 'J', after Johnson, Charles Douglas. 1972.  | 
| Bibliography, p. 142|  McCone, Kim. 2005. *A first Old Irish grammar and reader: Including an introduction to <strike>m</strike><b>M</b>iddle <strike>i</strike><b>I</b>rish* (Maynooth Medieval Irish Texts 3). Maynooth: <b>Department of Old and Middle Irish</b>. | 
| Appendix A, A.1.1.6, p. 151 |   ~~,~~ <b>(</b>cf. section A.1.1.1) |
| Appendix C, C.3.1.3, p. 219 | under code line 3: <strike>mut.script</strike> mutation.script |

# Cite
### APA
Fransen, Theodorus (2019). _Past, present and future: Computational approaches to mapping historical Irish cognate verb forms_ (Doctoral dissertation, Trinity College Dublin, The University of Dublin).

### BibTeX
||
|:-------------|
@phdthesis{fransen2019,
  Author = {Theodorus Fransen},  
  Title  = {Past, present and future: Computational approaches to mapping historical {Irish} cognate verb forms},
  Year   = {2019},
 School  = {Trinity College Dublin, The University of Dublin},
}