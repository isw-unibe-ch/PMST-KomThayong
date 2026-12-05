# Person Marking in South-Central Trans-Himalayan: Thayong Kom

This PARALEX set contains person markers in Thayong Kom, including inflected verbal forms and pronouns. It constitutes part of the PMST (Person Marking in South-Central Trans-Himalayan) database. The PMST database is a collection of person forms from a broad sample of South-Central Trans-Himalayan languages collected with a common methodology and published as PARALEX sets. PMST sets can be used both for describing and analyzing language-internal distributions and for comparison of person forms.

The general design principles of PMST are described in Auderset et al. 2026. Files and columns are described here only where they deviate from the PARALEX standard. For more details about the data, please consult the data\_sheet.md in the docs folder.

* PMST diverges most from the PARALEX standard and design principles in that the verb forms are abstract and do not contain a lexical verb stem. In its place, we use Σ as a placeholder (as is common in Trans-Himalayan linguistics). This means that the data set cannot be used to study variation in verb stems or inflectional classes.
* The source\_form column in the forms file contains the data exactly as it appears in the source. This may include a lexical verb stem (listed in lexemes). In the orthgoraphic and phonological representation, the lexical verb is replaced by a Σ. This placeholder also appears in the graphemes and sounds files for validation purposes.
* The lexemes file is kept relatively minimal and only lists each lexical stem in orthographic form and its meaning. This is because we do not always have access to forms with stems. For pronouns, "no\_stem" is indicated in the lexeme column in the forms file and verb forms without a stem are labeled "abstract\_entry". These are also listed in the lexemes file (for validation purposes).
* To facilitate comparison across PMST data sets, each file has an additional column with a language identifier. This means that files can be combined from different PMST sets without losing information.
* The morphs file contains a list of all morphs that appear in the data set (apart from the stem) in tokenized IPA. For each morph there is a list of all the forms and cells it appears in.
* The docs folder contains the data sheet with more extensive description of how the data was gathered.

## Additional information specific to Thayong Kom

* Tone: Tone is unmarked, as tonal analysis is still pending.
* Mapping between database paradigm labels and Thayong descriptive labels based on Aimol 2007:
* Database label = Language-specific descriptive label

  * fut.aff = future affirmative
  * fut.neg = future negative
  * nfut.aff = simple (present) aspect
  * nfut.neg = simple (present) negative
* Transcription: What is transcribed as \[a] may obscure a phonemic vowel length distinction or a distinction between \[a] and \[ə] (schwa). Since the phonology of the language (variety) is still not yet described, for the time being, we only use \[a]. This is subject to further phonological analyses.
* Variation in this data set:

a) informal (spoken/colloquial/fast speech) vs. formal (written/formal/slow or elaborate speech): According to the language consultants, the informal forms are used in daily colloquial speech, whereas the formal forms are used in formal events like community gatherings, church service etc., and also in written form. E.g., tun vs. chui-niŋ, and tin vs. che-ning in 2>1/3 in future negative constructions:

  2PL-1PLE.FN
  ei-hmu-mak-tun (informal)
  ei-hmu-mak-chui-ning (formal)

  2SG-1PLE.FN
  ei-hmu-mak-tin (informal)
  ei-hmu-mak-che-ning (formal)

  2PL-3PL.FN
  hmu-mak-hei-tun (informal)
  hmu-mak-hei-chui-ning (formal)

  2SG-3PL.FN
  hmu-mak-hei-tin (informal)
  hmu-mak-hei-che-ning (formal)

  2SG-3SG.FN
  hmu-mak-tin (informal)
  hmu-mak-che-ning (formal)

b)  free variation between the 1SG/1PL object markers a- and ei- in 2/3>1 in future and non-future negative paradigm: 

  3PL-1PLE.FN
  ei-hmu-mak-hei-ning (unspecified)
  a-hmu-mak-hei-ning (unspecified)

  3SG-1PLE.NFN
  ei-hmu-mak-hei (unspecified)
  a-hmu-mak-hei (unspecified)

  2PL-1PLE.NFN
  a-hmu-mak-chui (unspecified)
  ei-hmu-mak-chui (unspecified)

  2SG-1PLE.NFN
  a-hmu-mak-che (unspecified)
  ei-hmu-mak-che (unspecified)

## References

Aimol, Chongom Damrengthang. 2007. A Descriptive Grammar of Kom. PhD thesis. Canchipur: Manipur University.

Auderset, Sandra, Hunter L. Brown, Jonathan Reich, Pascal Gerber, Muhammad Zakaria, and Linda Konnerth. 2026. “A Database of Person Marking in South-Central Trans-Himalayan”. *Journal of Open Humanities Data* 12 (1): 58. [https://doi.org/10.5334/johd.505](https://doi.org/10.5334/johd.505).

Kom, Karung Tarun. 2009. A Description of the Kom speech with special emphasis on variation. PhD thesis. Shillong: North-Eastern Hill University.

