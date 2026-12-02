Doc4TF pages for UBSGNT5 (converted from Emdros) (version 0.0.15)
# Overview features by feature type
Overview by [name](featuresbyname.md), [node type](featuresbynodetype.md), or [data type](featuresbydatatype.md).
## Node

Feature|Datatype|Available on nodes|Description|Examples
---|---|---|---|---
[`adjectivetype`](adjectivetype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |semantic categories for adjectives (e.g, adjectives describing space ['the upper house']) {realized in limited fashion}|`NA` `Interrogative` `Common` `Proper`
[`adjuncttype`](adjuncttype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |semantic features of the phrase functions on word level (e.g., 'generations from Abraham to David': PP 'to David' as indirect object becomes 'GOAL')|`` `Relation` `Source` `Goal`
[`adverbtype`](adverbtype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |semantic features for adverbs|`NA` `Negative` `Emphatic` `Place`
[`after`](after.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |material after a word|` ` `, ` `. ` `· `
[`before`](before.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |material before a word|`[`
[`book`](book.md#readme)|[`String`](featuresbydatatype.md#string)|[`book`](featuresbynodetype.md#book) [`chapter`](featuresbynodetype.md#chapter) [`verse`](featuresbynodetype.md#verse) [`word`](featuresbynodetype.md#word) |book name (full name)|`Acts` `Colossians` `Ephesians` `Galatians`
[`book_short`](book_short.md#readme)|[`String`](featuresbydatatype.md#string)|[`book`](featuresbynodetype.md#book) [`word`](featuresbynodetype.md#word) |book name (abbreviated) from Emdros dataset|`1CO` `1JN` `1PE` `1TH`
[`case`](case.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |grammatical case|`nominative` `accusative` `genitive` `dative`
[`chapter`](chapter.md#readme)|[`Integer`](featuresbydatatype.md#integer)|[`chapter`](featuresbynodetype.md#chapter) [`verse`](featuresbynodetype.md#verse) [`word`](featuresbynodetype.md#word) |chapter number|`1` `2` `3` `4`
[`cltype_n1904`](cltype_n1904.md#readme)|[`String`](featuresbydatatype.md#string)|[`clause`](featuresbynodetype.md#clause) |classification for different types of clauses (imported from N1904)|`VerbElided` `Verbless` `Minor`
[`conjunctiontype`](conjunctiontype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |No feature description|`NA` `Adverbial` `Logical`
[`criticalsign`](criticalsign.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |critical signs|`[]` `[` `]`
[`crule_n1904`](crule_n1904.md#readme)|[`String`](featuresbydatatype.md#string)|[`clause`](featuresbynodetype.md#clause) |clause rule (from xml attribute Rule) (imported from N1904)|`ClCl` `ClCl2`
[`degree`](degree.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |grammatical degree|`comparative` `superlative`
[`discontinuous_n1904`](discontinuous_n1904.md#readme)|[`Integer`](featuresbydatatype.md#integer)|[`phrase`](featuresbynodetype.md#phrase) [`subphrase`](featuresbynodetype.md#subphrase) |1 if the word is out of sequence in the xml (imported from N1904)|`1`
[`frame_translation_english`](frame_translation_english.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |English translation of verbal frame|`A0:Unspecified` `A0:Jesus` `A0:Paul` `A0:disciples`
[`framespec`](framespec.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |id word number of verbal frame|`A0:00000000000` `A1:00000000000` `A0:46003022002` `A0:47010001004`
[`function_n1904`](function_n1904.md#readme)|[`String`](featuresbydatatype.md#string)|[`clause`](featuresbynodetype.md#clause) [`phrase`](featuresbynodetype.md#phrase) [`subphrase`](featuresbynodetype.md#subphrase) |syntactic function (imported from N1904)|`Pred-Obj` `Pred-Cmpl` `Cmpl-Pred` `Obj-Pred`
[`functionalmorph`](functionalmorph.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |functional morphological tag according to Sandborg-Petersen morphology|`CONJ` `PREP` `ADV` `N-NSM`
[`gender`](gender.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |grammatical gender|`masculine` `feminine` `neuter`
[`id`](id.md#readme)|[`Integer`](featuresbydatatype.md#integer)|[`word`](featuresbynodetype.md#word) |unique identifier for each word|`40001001001` `40001001002` `40001001003` `40001001004`
[`junction_n1904`](junction_n1904.md#readme)|[`String`](featuresbydatatype.md#string)|[`clause`](featuresbynodetype.md#clause) [`phrase`](featuresbynodetype.md#phrase) [`subphrase`](featuresbynodetype.md#subphrase) |type of junction (imported from N1904)|`coordinate` `subordinate`
[`label`](label.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |label values that appear 'inconsistenly' and sporadically|`` `OC` `COMP` `IO`
[`lemma`](lemma.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |lexical lemma according to the Bible Dictionary of Ancient Greek (BDAG)|`ὁ` `καί` `αὐτός` `σύ`
[`lemma_BarclayNewman`](lemma_BarclayNewman.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |lexical lemma according to A Concise Greek-English Dictionary of the New Testament by Barclay M. Newman, Jr.|`ὁ` `καί` `αὐτός` `σύ`
[`lexdomain_LouwNida`](lexdomain_LouwNida.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |main section of Louw-Nida lexical semantic domain|`Discourse Referentials` `Relations` `Communication` `Names of Persons and Places`
[`lexdomain_LouwNida_num`](lexdomain_LouwNida_num.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |number of main section of Louw-Nida lexical semantic domain|`92` `89` `33` `93`
[`loanword`](loanword.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |word from Hebrew or Aramaic|`hebr` `aram`
[`monad_num`](monad_num.md#readme)|[`Integer`](featuresbydatatype.md#integer)|[`word`](featuresbynodetype.md#word) |assigned number for each word in accordance with the canonical order|`1` `2` `3` `4`
[`mood`](mood.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |verbal mood|`indicative` `participle` `infinitive` `imperative`
[`morph`](morph.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |formal morphological tag according to Sandborg-Petersen morphology|`CONJ` `PREP` `ADV` `N-NSM`
[`morphology_ubs`](morphology_ubs.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |UBS morphological tag|`prep-i---------------` `conj-i-----------cbcp` `conj-i-----------cpc-` `advb-i---------------`
[`normalized`](normalized.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |normalized text|`καί` `ὁ` `δέ` `ἐν`
[`notes`](notes.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |text notes|`Event (at own clause level)` `State (at own clause level)` `Direction (at own phrase level)` `Modal (at own clause level)`
[`nountype`](nountype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |noun categories|`NA` `Common` `Proper` `Place`
[`number`](number.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |grammatical number|`singular` `plural`
[`otype`](otype.md#readme)|[`String`](featuresbydatatype.md#string)||No feature description|No values
[`particletype`](particletype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |types of particles|`NA` `Conditional` `Negative` `Emphatic`
[`person`](person.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |grammatical person|`p3` `p2` `p1`
[`prepositiontype`](prepositiontype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |types of preposition according to their semantic functions|`` `Located inside` `Directed into` `Directed out of`
[`pronountype`](pronountype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |types of pronouns|`NA` `Personal` `Demonstrative` `Relative`
[`punctuation`](punctuation.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |punctuation found after a word|`,` `.` `·` `;`
[`range`](range.md#readme)|[`String`](featuresbydatatype.md#string)|[`section`](featuresbynodetype.md#section) |range of verses in the section|`Acts 10:1-33` `Acts 10:34-43` `Acts 10:44-48` `Acts 11:1-18`
[`referent_index`](referent_index.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |index number for textual participant a word is referring to (excluding subject)|`1` `2` `3` `4`
[`referent_lemma`](referent_lemma.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |lexical lemma of textual participant a word is referring to (excluding subject)|`Ἰησοῦς` `ἀδελφός` `Παῦλος` `μαθητής`
[`referent_strong`](referent_strong.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |Strong's number of textual participant a word is referring to (excluding subject)|`2424` `80` `3972` `3101`
[`referent_translation_english`](referent_translation_english.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |English translation of textual participant a word is referring to (excluding subject)|`Jesus` `brothers` `Paul` `disciples`
[`referentspec`](referentspec.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |id word number of textual participant a word is referring to (excluding subject)|`40005001015` `46003022002` `43014023002` `45001001001`
[`refid`](refid.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |reference to the structure of a range of words in the dataset (e.g., phrase, subphrase) of the textual participant a word is referring to (excluding subject)|`04000100100002` `04000100100004` `04000100100006` `04000100100008`
[`rela_n1904`](rela_n1904.md#readme)|[`String`](featuresbydatatype.md#string)|[`subphrase`](featuresbynodetype.md#subphrase) |apposition details of a node (imported from N1904)|`Appo`
[`role_n1904`](role_n1904.md#readme)|[`String`](featuresbydatatype.md#string)|[`clause`](featuresbynodetype.md#clause) [`group`](featuresbynodetype.md#group) |syntactic role (imported from N1904)|`adv` `o` `apposition` `s`
[`rule_n1904`](rule_n1904.md#readme)|[`String`](featuresbydatatype.md#string)|[`clause`](featuresbynodetype.md#clause) [`group`](featuresbynodetype.md#group) |syntactic rule (imported from N1904)|`CLaCL` `sub-CL` `V2CL` `V-O`
[`section`](section.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |UBS5 title of textual section|`Stephen’s Speech` `The Crucifixion of Jesus` `Jesus Sentenced to Die` `The Feeding of the Five Thousand`
[`semantic_role_LouwNida`](semantic_role_LouwNida.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |semantic role by Louw-Nida lexical classification|`event` `goal` `state` `source`
[`semantic_role_embedded_LouwNida`](semantic_role_embedded_LouwNida.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |embedded semantic role by Louw-Nida lexical classification|`event` `state` `direction` `modal`
[`sp`](sp.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |part of speech|`subs` `verb` `art` `conj`
[`sp_ubs`](sp_ubs.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |part of speech (UBS5 version)|`verb` `subs` `art` `conj`
[`strong`](strong.md#readme)|[`Integer`](featuresbydatatype.md#integer)|[`word`](featuresbynodetype.md#word) |Strong number|`3588` `2532` `846` `1161`
[`subjref_lemma`](subjref_lemma.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |lexical lemma of subject referent|`Ἰησοῦς` `Παῦλος` `ἀδελφός` `μαθητής`
[`subjref_strong`](subjref_strong.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |Strong's number of subject referent|`2424` `3972` `80` `3101`
[`subjref_translation_english`](subjref_translation_english.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |English translation of subject referent|`Jesus` `Paul` `disciples` `brothers`
[`subjrefspec`](subjrefspec.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |id word of textual subject a word is referring to|`46003022002` `66001009002` `45001001001` `47010001004`
[`substantive`](substantive.md#readme)|[`Integer`](featuresbydatatype.md#integer)|[`word`](featuresbynodetype.md#word) |1 if word is substantive|`1`
[`tense`](tense.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |verbal tense|`aorist` `present` `imperfect` `future`
[`text`](text.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |word text|`καὶ` `ὁ` `ἐν` `δὲ`
[`title`](title.md#readme)|[`String`](featuresbydatatype.md#string)|[`section`](featuresbynodetype.md#section) |title of section according to the UBS5 online version (https://www.die-bibel.de/en/bible/UBS5/)|`Salutation` `Final Greetings` `The Burial of Jesus` `The Plot to Kill Jesus`
[`trailer`](trailer.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |material after a word (excluding critical signs)|` ` `, ` `. ` `· `
[`translation_chinese`](translation_chinese.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |Chinese translation of the word surface text|`他` `在` `和` `而`
[`translation_english`](translation_english.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |English translation of the word surface text|`the` `and` `-` ``
[`typ_n1904`](typ_n1904.md#readme)|[`String`](featuresbydatatype.md#string)|[`clause`](featuresbynodetype.md#clause) [`group`](featuresbynodetype.md#group) [`phrase`](featuresbynodetype.md#phrase) [`subphrase`](featuresbynodetype.md#subphrase) |syntactical type (on sentence, group, clause or phrase) (imported from N1904)|`Voct`
[`typems_n1904`](typems_n1904.md#readme)|[`String`](featuresbydatatype.md#string)|[`clause`](featuresbynodetype.md#clause) [`group`](featuresbynodetype.md#group) [`subphrase`](featuresbynodetype.md#subphrase) |morphological type (on word), syntactical type (on sentence, group, clause or phrase) (imported from N1904)|`wrapper-clause-scope` `group` `apposition-group`
[`ubsprontype`](ubsprontype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |types of pronouns (UBS5 version)|`prs` `dem` `rel` `irg`
[`unicode`](unicode.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |surface text with Unicode presentation|`καὶ` `ὁ` `ἐν` `δὲ`
[`variant`](variant.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |lexical lemma variant|`2` `1`
[`verbtype`](verbtype.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |verb type 'Place' applied only to 'δεῦρο' and 'δεῦτε'|`NA` `Place`
[`verse`](verse.md#readme)|[`Integer`](featuresbydatatype.md#integer)|[`verse`](featuresbynodetype.md#verse) [`word`](featuresbynodetype.md#word) |verse number|`1` `2` `3` `5`
[`voice`](voice.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |verbal voice|`active` `passive` `middle` `middlepassive`
## Edge

Feature|Datatype|Available on nodes|Description|Examples
---|---|---|---|---
[`frame`](frame.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |verbal frame|`A0` `A1` `A2` `AA2`
[`oslots`](oslots.md#readme)|[`String`](featuresbydatatype.md#string)||No feature description|No values
[`referent`](referent.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |textual participant a word is referring to (excluding subject)|`Link`
[`subjref`](subjref.md#readme)|[`String`](featuresbydatatype.md#string)|[`word`](featuresbynodetype.md#word) |textual subject a word is referring to|`Link`


Created on Dec. 01, 2026 using [Doc4TF version 0.5.2 (July 10, 2024)](https://github.com/tonyjurg/Doc4TF/blob/main/CreateFeatureDoc.ipynb)