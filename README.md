# Bilingual dictionaries

Learner's dictionaries in SQLite: every inflected form leads to its dictionary word, with a
translation, the main forms and example sentences. They are built from open, human-curated
sources, listed below with their authors and licenses.

| File | Words | Translated into | Size |
|---|---|---|---|
| [`swedish-russian.sqlite`](swedish-russian.sqlite) | Swedish, 119,192 words (32,998 translated), 878,904 forms | Russian | 44 MB |
| [`spanish-english.sqlite`](spanish-english.sqlite) | Spanish, 110,136 words, 1,148,889 forms | English | 48 MB |
| [`english-spanish.sqlite`](english-spanish.sqlite) | English, 62,428 words, 101,579 forms | Spanish | 13 MB |
| [`finnish-russian.sqlite`](finnish-russian.sqlite) | Finnish, 44,191 words (22,447 translated), 1,268,221 forms | Russian | 38 MB |

## License

Each file is an adaptation of the sources below and is licensed under
[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).
You may copy, change and use them for any purpose, including commercially, as long as you
credit the sources (this README does) and share your changes under the same license.

The sources' own licenses and credits travel with the data: each file's `meta` table holds them
under the key `sources`, and every example sentence from Tatoeba names its authors (see
[Examples](#examples)).

The files come as they are, without warranty of any kind.

## Sources

### `swedish-russian.sqlite`

| Source | Authors | Used for | License |
|---|---|---|---|
| [SALDO's morphology](https://doi.org/10.23695/agcm-ny22) | Språkbanken Text, University of Gothenburg | words, every inflected form | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Lexin Swedish–Russian](https://sprakresurser.isof.se/lexin/ryska/) | Institute for Language and Folklore (Isof) – Language Council of Sweden; Valery Alexandrov | translations, expressions, example sentences | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [WikDict](https://www.wikdict.com) | Karl Bartel; Wiktionary contributors via [DBnary](http://kaiko.getalp.org/about-dbnary/) (Gilles Sérasset) | translations of words Lexin lacks | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Swedish Kelly list](https://doi.org/10.23695/6act-rs25) | Elena Volodina, Sofie Johansson Kokkinakis; Språkbanken Text | CEFR levels A1–C2 of 7,865 words | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)* |
| [Tatoeba](https://tatoeba.org) | Tatoeba contributors | which of several words a spelling usually is (Swedish sentences with Russian translations; no sentence is included) | [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/) |

\* The Kelly page names two licenses (CC BY-SA 3.0 and LGPL 3.0 in its description, CC BY 4.0
in its download table); the stricter CC BY-SA 3.0 is given here. Kelly's authors ask to cite
Volodina & Johansson Kokkinakis (2012), *Introducing Swedish Kelly-list, a new free e-resource
for Swedish*, LREC 2012, and Kilgarriff et al. (2014), *Corpus-based vocabulary
lists for language learners for nine languages*, Language Resources and Evaluation 48:121–163.

### `spanish-english.sqlite`

| Source | Authors | Used for | License |
|---|---|---|---|
| [English Wiktionary](https://en.wiktionary.org), extracted by [kaikki.org](https://kaikki.org/dictionary/Spanish/) | Wiktionary contributors; extraction by wiktextract (Tatu Ylönen) | Spanish words, forms, English translations, expressions | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Tatoeba](https://tatoeba.org) | Tatoeba contributors, named with each example | example sentences with translations; word frequencies | [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/) |
| [CEFR-J Wordlist 1.5](https://github.com/openlanguageprofiles/olp-en-cefrj) | Yukio Tono, Tokyo University of Foreign Studies | CEFR levels A1–B2 of 6,644 words, carried over from the English words they translate | free for research and commercial use with acknowledgement** |

### `english-spanish.sqlite`

| Source | Authors | Used for | License |
|---|---|---|---|
| [English Wiktionary](https://en.wiktionary.org), extracted by [kaikki.org](https://kaikki.org/dictionary/English/) | Wiktionary contributors; extraction by wiktextract (Tatu Ylönen) | English words, forms, phrasal verbs, translation tables | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Spanish Wiktionary](https://es.wiktionary.org), extracted by [kaikki.org](https://kaikki.org/eswiktionary/) | Wikcionario contributors; extraction by wiktextract (Tatu Ylönen) | Spanish translations | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Tatoeba](https://tatoeba.org) | Tatoeba contributors, named with each example | example sentences with translations; word frequencies | [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/) |
| [CEFR-J Wordlist 1.5](https://github.com/openlanguageprofiles/olp-en-cefrj) | Yukio Tono, Tokyo University of Foreign Studies | CEFR levels A1–B2 of 7,474 words | free for research and commercial use with acknowledgement** |

\*\* The CEFR-J Wordlist: "The copyright of this wordlist belongs to Tono Laboratory at TUFS, but
the list can be used for both research and commercial purposes with a proper acknowledgement of
the source" ([cefr-j.org](https://www.cefr-j.org/download.html)). Cite as: The CEFR-J Wordlist
Version 1.5. Compiled by Yukio Tono, Tokyo University of Foreign Studies. Retrieved from
https://github.com/openlanguageprofiles/olp-en-cefrj (Open Language Profiles) on 4/12/2026.

### `finnish-russian.sqlite`

| Source | Authors | Used for | License |
|---|---|---|---|
| [English Wiktionary](https://en.wiktionary.org), extracted by [kaikki.org](https://kaikki.org/dictionary/Finnish/) | Wiktionary contributors; extraction by wiktextract (Tatu Ylönen) | Finnish words, declension and conjugation tables, expressions | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Russian Wiktionary](https://ru.wiktionary.org), extracted by [kaikki.org](https://kaikki.org/ruwiktionary/) | Викисловарь contributors; extraction by wiktextract (Tatu Ylönen) | Russian translations | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [WikDict](https://www.wikdict.com) | Karl Bartel; Wiktionary contributors via [DBnary](http://kaiko.getalp.org/about-dbnary/) (Gilles Sérasset) | Russian translations of words Russian Wiktionary lacks | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| [Nykysuomen sanalista](https://kotus.fi/sanakirjat/kielitoimiston-sanakirja/nykysuomen-sana-aineistot/nykysuomen-sanalista/) | Kotimaisten kielten keskus (Institute for the Languages of Finland) | which untranslated words are standard Finnish | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Psycholinguistic Descriptives](http://urn.fi/urn:nbn:fi:lb-2018081601) | Tatu Huovilainen; University of Helsinki, the Language Bank of Finland | word frequencies | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Tatoeba](https://tatoeba.org) | Tatoeba contributors, named with each example | example sentences with translations | [CC BY 2.0 FR](https://creativecommons.org/licenses/by/2.0/fr/) |

Kotus asks to cite the word list as: Nykysuomen sanalista. Kotimaisten kielten keskus.
https://kaino.kotus.fi/lataa/nykysuomensanalista2024.txt

Wiktionary text is dual-licensed under CC BY-SA 4.0 and GFDL; it is used here under CC BY-SA 4.0.
Tatoeba sentences are CC BY 2.0 FR or CC0; sentences with unresolved licensing are not part of
Tatoeba's exports and so not used here.

## Changes made

The sources were not copied as they are. For each dictionary they were matched, filtered and
reorganized as follows. No machine translation was used. Four Swedish function words and two
Spanish contractions, which the sources only point to, have translations written by hand (listed
below).

**Swedish–Russian**

- Every SALDO word with all its inflected forms; participles, genitives and subjunctives are
  marked as weaker readings of a form.
- Lexin's entries are matched to SALDO words by spelling and word class (Lexin's ordinal
  numerals to SALDO's adjectives: *andra*, второй); Lexin's translation comes first. A word
  Lexin, Kelly or WikDict files under another class than SALDO's takes it when SALDO knows the
  word in one class only and it is no verb (*anhörig*, *samtlig*); a one-word spelling takes
  Lexin's two-word one (*ikväll*: i kväll). Lexin's notes ("в идиомах", "см. …") are not used
  as translations. WikDict's Wiktionary links are resolved to their shown text
  ("[[трубка|трубку]]" → трубку). Where Lexin lists two words under one spelling and translates
  both (*andra*: второй, and другие as annan's plural), the entry gives both meanings. Places Lexin translates are kept (*Sverige*, Швеция). Words Lexin lacks get WikDict's translations, ranked by WikDict's importance score.
- Each Lexin translation is one sense; a word gives up to three, separated by `; ` (*bok*:
  книга; бук; книжка). Lexin's order is kept, except that the sense the Russian translations of
  Tatoeba's sentences with the word clearly use most comes first (content words only). Words
  repeated in a later sense are dropped; a grammar note ("вспомогательный глагол") comes after
  the translations, and where it is all Lexin gives, WikDict's translation comes first.
- Words Lexin explains in Swedish but doesn't translate keep that explanation in `definition`
  (a verb may take its participle's, prefixed by the participle: "sjukskriven — sjukanmäld (av
  läkare)"). Where no source translates such a word, `translation` gives a word of the same
  family that Lexin translates, marked "ср." ("ср. en sjukskrivning — заявление о временной
  нетрудоспособности").
- SALDO's letter names (*ett a*, *ett ö*) are left out.
- Written by hand, because the sources lack them as words: *en* (один; неопределённый артикль),
  *man* ((безличное) люди, кто-то), *om* (о, об; через (о времени)), *att* (что; частица инфинитива).
- Lexin's expressions and idioms are kept as entries of their own, keyed by their first word;
  reflexive pronouns are stored as *sig* (*känner mig* finds *känna sig*).
- Lexin's example sentences with their Russian translations (up to three) are attached to their words.
- Kelly levels are attached to the matching words.
- Where a spelling belongs to several words (*bad*: a bath, or *be*'s past "asked"), the word
  the Russian translations of Tatoeba's Swedish sentences with it point to is read first, when
  clearly so; a Kelly word never gives way to one off the list. A noun's second spelling of a
  form that is another word (*bit* beside *biet* for *bi*) is marked weak.
- Forms that start compounds are listed for splitting compounds (`parts`).

**Spanish–English**

- Spanish lemmas with their inflected forms, including verb forms with attached pronouns
  (*dámelo*, *siéntate*); archaic, rare and misspelled forms are left out or marked weak.
- English translations are taken from Wiktionary's sense glosses, shortened to the gloss's
  translation part (not a clarifying note such as "As a temporary state"); slang, vulgar,
  obsolete and dated senses are skipped. A word with no other sense may take a sense marked
  nonstandard, rare or colloquial for Latin America or Spain as a whole (*regresar*), never
  slang or one country's usage, and never when the word is a form of another or a name.
- Translations of verbs begin with *to* once per sense (*nevar*: to snow; *ver*: to see, spot;
  to watch), except where the English isn't a verb or is a note (*hay*: there is; *deber*:
  should; must).
- A noun whose meaning changes with its gender has an entry per gender (*el corte*, cut;
  *la corte*, court). Where both translate alike, the sense's note is added (*la capital*:
  capital (city); *el capital*: capital). Nouns of several words have their article too (*el fin
  de semana*); a noun Wiktionary gives two genders, one of them qualified, takes the first
  (*el calor*).
- A sense Wiktionary writes as a pointer with a meaning takes that meaning (*el cuarto*:
  "synonym of sala (“room”)" → room; *te*: "dative of tú and vos: to you"). A bare pointer
  to a word or expression in the dictionary takes its meaning (*merecer la pena*: "alternative
  form of valer la pena" → to be worth the effort; *el acabo*: "synonym of acabamiento").
- A shortened word takes the meaning of what it shortens (*goma*, from *goma de borrar*:
  eraser; *el cumple*: birthday), unless that is a slur or a curse. The definition Wiktionary
  adds after a female equivalent's translation is left out (*tía*: aunt), and so is a later
  part of a gloss that explains how (*hablar*: to talk, speak — not "communicate using words").
- A form with a meaning of its own beside its word's gets an entry: *hay* (there is, there
  are), *los hijos* (sons, children), *les* (to them), *peor* (worse).
- Places whose English name is written otherwise are kept (*España*, Spain; *Londres*, London),
  not given names (*Sofía*), and so are names of several words translated otherwise (*Semana
  Santa*, Holy Week). Places of several words written the same in English are listed in `names`
  (*Costa Rica*, *La Paz*).
- *ir a* counts as a construction before an infinitive only in the present, imperfect and
  subjunctive.
- Where a form belongs to
  several words (*vino*: wine, or "came"), the reading Tatoeba's translations point to is preferred.
  A spelling that is a rare noun and a common verb's form is read as the verb when Tatoeba's
  Spanish hardly ever puts it after an article, a determiner or a preposition (*empiezo*,
  *cierro*, *alquilo*; but *el paro*, *la bata*).
- Where Tatoeba's translations of a word's sentences clearly point to a later sense than
  Wiktionary's first, that sense is used (*carne*: meat). Function words don't count as evidence,
  common words only beyond chance, phrasal verbs as a pair (*put on*). A verb's reflexive senses
  belong to the reflexive verb (*acordar*: agree; *acordarse*: remember), which picks its sense
  from sentences with the pronoun written apart (*se puso*: put on) and takes no slang sense.
- Within a sense, the synonyms the English translations of the word's Tatoeba sentences use go
  first, the most used first (*ropa*: clothes, clothing, garment; *llamar*: to call;
  *avión*: plane); the others follow, and a word the sentences never use and English uses a
  hundred times less than the leading one is left out (*robes*, *nigh*). A phrasal verb counts
  as a pair (*give back*), a sentence with a longer synonym doesn't count for a shorter one
  inside it (*wash*, *washing machine*), and a curse never leads.
- Besides the main sense, up to two later senses that the English translations of the word's
  Tatoeba sentences use beyond chance, counted only in sentences that don't already show the main
  sense (*tiempo*: time; weather; *banco*: bank; bench); content words only, and never a
  regional, vulgar or offensive sense. A noun whose spellings mostly belong to another word
  (*partido*, also *partir*'s participle; *llama*, also *llamar*'s) is judged by every sentence
  with them (*partido*: game, match; party; *entrada*: ticket; entrance).
- Written by hand: *al* (to the), *del* (of the), which Wiktionary only describes as contractions.
- Reflexive verbs and expressions with a reflexive pronoun (*darse cuenta*) are listed with every
  pronoun they take (`reflexives`); multiword expressions are keyed by their first word, and
  constructions followed by an infinitive (*ir a* + infinitive) are marked `+inf`.
- Feminine nouns get their own entries where Wiktionary lists them as female forms, translated
  like the masculine noun (*profesora*: teacher; *científica*: scientist, not the adjective's
  "scientific"); where the form is also an adjective's feminine, the adjective is read first
  unless the sentences show the noun (*famosa*: famous). Names Spanish also writes small are
  words (*la Navidad*: Christmas).
- Up to two short Tatoeba sentence pairs per word as examples.
- An importance score from how often Tatoeba's sentences use the word and its forms.
- CEFR levels A1–B2 carried over from the CEFR-J Wordlist, which lists English words: a word takes
  the level of the English word it is the first translation of (*house* A1 → *casa*), or, when it
  is common, of the English words of its first sense (*coche*: car). Numbers are A1; pronouns,
  prepositions, conjunctions and interjections without a level, and the commonest words' main
  readings, go by the importance score; a reflexive verb takes its base verb's level when the two
  share a meaning (*lavarse*, not *recibirse*). An English level isn't always the Spanish one.

**English–Spanish**

- English lemmas with their inflected forms; phrasal verbs with all their forms (*gave up*,
  *given up*).
- Spanish translations chosen among the words every source gives: Spanish Wiktionary's
  meanings, English Wiktionary's translation table, and the Spanish–English dictionary read
  backwards (*mortal*: mortal; deadly). Each is scored by how much more often than chance the
  Spanish translations of Tatoeba's sentences with the word use it, how common it is, and how
  many sources give it (*deadly*: mortal, not the archaic *exicial*; *teacher*: profesor).
  A word English Wiktionary marks as archaic, slang or vulgar in that meaning can't come
  first, and the Latin American word comes before Spain's (*computer*: computadora; *juice*:
  jugo). Synonyms follow only when the sentences use them as well. Grammar words keep Spanish
  Wiktionary's meanings that the table confirms.
- Lowercase nouns that in running text are nearly always a person's name are left out
  (*tom*: Tom).
- Where Wiktionary has several entries of different origin for a word (*date*: the day, or the
  fruit), the one the Spanish translations of Tatoeba's sentences point to comes first (*date*:
  fecha; *tear*: lágrima).
- Phrasal verbs get up to three meanings, in the order of how often the Spanish translations of
  Tatoeba's sentences show them (*give up*: rendirse; abandonar).
- Constructions followed by an infinitive (*be going to*, *have to*, *used to*) are marked
  `+inf`; an expression with *be* has every form of it (*I am used to*).
- Participles that Tatoeba's sentences use mostly as adjectives (after *very*, *be*, *feel*,
  seldom before an object) are read as the adjective first (*surprised*: sorprendido;
  *tired*: cansado), the others as the verb (*said*, *used*). Numbers come before the nouns
  spelled the same (*four*), and a few forms are words of their own (*worse*: peor; *those*:
  esos). Phrasal verbs Wiktionary marks only as taking no object are listed in
  `intransitive_phrases`.
- Up to two Tatoeba sentence pairs per word, chosen so their Spanish shows the translation, one
  per meaning first.
- An importance score from how often Tatoeba's sentences use the word and its forms.
- CEFR-J levels (A1–B2) are attached to the words under the part of speech CEFR-J gives; a word
  it files under one the dictionary doesn't have (*yes* an adverb, *several* a determiner) gives
  its level to the word's commonest entry. Determiners are matched to pronouns and articles,
  modal and auxiliary verbs to verbs; each spelling counts (*color/colour*).

**Reviewed common words (both dictionaries)**

- The translations of the 5,000 commonest words of each dictionary (by wordfreq) were reviewed:
  a model chose and ordered among the candidates the sources above give, and its choices were
  checked against them and cross-checked by independent reviewers. About 900 translations per
  dictionary changed (*su*: his, her, its, your, their; *deber*: must, should; to owe; *to know*:
  saber, conocer). A few dozen words no source translates well were translated by hand and
  checked the same way (*to quote*: citar; *distinto*: different), a handful of grammar words
  carry a short note instead (*will*: futuro: -é, -ás, -á), and entries that are no words to
  learn were removed (names filed as nouns, stray letters).
- The 724 commonest Spanish expressions (in textbooks and in Tatoeba) were reviewed the same
  way, with example sentences: those texts use literally were removed (*ser de*, *ir de*,
  *de la casa*), some count only opening a sentence or as the whole of one (*es más*, *qué va*;
  see `phrase_starts`), and some show another entry or translation first (*más que*: more than).
  Sixteen no source translates well were translated by hand (*tener cuidado*: to be careful;
  *hoy día*: nowadays).
- 677 English expressions (in an American textbook, common in Tatoeba, and every one starting
  with *to*) were reviewed the same way: 36 that texts use literally were removed (*to go*:
  para llevar, found in every *want to go*; *to order*), 31 count only opening a sentence or as
  the whole of one (*so long*, *I see*), and 53 translations changed (*to turn down*: rechazar;
  disminuir). Seventeen no source translates well were translated by hand (*to ask out*: invitar
  a salir; *little bit*: un poco, un poquito).

**Finnish–Russian**

- Finnish lemmas with every form of their declension or conjugation tables; a negative verb
  form gives its main verb (*en tiedä* → *tiedä*). Possessive forms (*talossani*) are not
  listed: cut the suffix off and look up the rest. Only the possessive stem that differs from
  every listed form is kept, as a weak form (*käsi*: *käte-ni* → `käte`).
- Russian translations from Russian Wiktionary's meanings, up to three words: two from the first
  sense, then the first word of the following senses (*väärä*: кривой, согнутый; неверный).
  Labels, Latin names, stress marks and glosses that describe a form of another word are
  removed. Words Russian Wiktionary lacks take WikDict's checked translations, without the few
  obscene ones; its unchecked ones are not used. A source that files a word under a part of
  speech the word has nowhere else is used too (*moni*: a pronoun in one Wiktionary, an
  adjective in the other).
- Spoken Finnish as textbooks print it: forms English Wiktionary marks as alternative or
  colloquial lead to the standard word (*ku* → *kun*, *sit* → *sitten*), the spoken pronouns'
  forms to the standard pronouns (*sä*, *sun*, *sulla* → *sinä*), and a few spoken forms no
  source lists are added (*oo* → *olla*, *meiän* → *me*). These are weaker readings (`weak` 1–2).
- Forms of a form follow the chain (*niistä* → *ne* → *se*); a form that is also a word of its
  own about as common, or a rare case (instructive, comitative), is a weaker reading (*yli*,
  *hyvin*, *noin* are words first).
- Names only with a translation (*Suomi* → Финляндия).
- Every translated word is kept; untranslated ones only when they are on the Kotus list and
  common (at least 1,000 uses in Psycholinguistic Descriptives' corpora), one entry per word.
- Forms that start compounds (the nominative and the genitive singular) are listed in `parts`.
- Up to two Tatoeba sentence pairs per word, chosen so their Russian shows the translation; a
  word spelled like a commoner one (*voi*, butter, beside *voi*, can) takes only sentences that
  show it.
- An importance score from Psycholinguistic Descriptives' lemma frequencies.

## Format

All files share one schema (`reflexives` and `names` only in Spanish).

| Table | Columns | What it holds |
|---|---|---|
| `entries` | `id`, `lemma`, `pos`, `display`, `forms`, `translation`, `importance`, `examples`, `level` | One row per word or expression. `display` is the dictionary form as learners see it (*att tala*, *to go*). `forms` is a JSON list of `[label, form]` pairs. `translation` is comma-separated, meanings separated by `; `. `level` is a CEFR level 1 (A1) – 6 (C2), 0 when unknown (Swedish: the Kelly list; English: CEFR-J, A1–B2; Spanish: CEFR-J through the translations, A1–B2). Swedish only: `definition`, Lexin's Swedish explanation of a word it doesn't translate. |
| `forms` | `form`, `entry_id`, `weak` | Every lowercased inflected form → its word. `weak = 1` marks a rare or secondary reading. Spanish also: `label`, the form's id in `labels`, 0 when none. |
| `labels` | `id`, `label` | Spanish: what a form is, in Spanish grammar terms: *hablamos* → `Presente / Pretérito (nosotros)`, *casas* → `Plural`, *buena* → `Femenino`. |
| `previous` | `display`, `pos`, `translation`, `entry_id` | Spanish and English: translations (and card forms) earlier versions of the file gave → the entry as it is now, so cards made with them can be updated (*la tía*, "aunt, the sister" → "aunt"). |
| `parts` | `form`, `entry_id` | Forms a word takes as the first part of a compound (Swedish). |
| `phrases` | `head`, `rest`, `entry_id` | Multiword expressions by their first word, in any of its forms: `gave` + `up` → *give up*. A trailing `+inf` means the expression only counts before an infinitive. |
| `reflexives` | `form`, `pronoun`, `entry_id` | Spanish: a verb form and the reflexive pronoun before it → the reflexive verb (`levanto` + `me` → *levantarse*). |
| `names` | `head`, `name` | Spanish: places of several words, as written, keyed by their lowercased first word (`costa` → *Costa Rica*). |
| `proper_names` | `form` | Spanish: one-word names spelled like a word, lowercased (`rosa`: *Rosa*; `quito`: *Quito*); capitalized in the middle of a sentence such a word is the name. |
| `intransitive_phrases` | `entry_id` | English: phrasal verbs that take no object (*go on*, *grow up*); before a noun their particle is a preposition (*go on vacation*). |
| `phrase_starts` | `entry_id`, `alone` | Spanish and English: expressions that count only where they open a sentence (`alone` 0: *Es más, …*) or as the whole of one (`alone` 1: *¡Qué va!*, not *¿Qué va a hacer?*; *I see.*). |
| `meta` | `key`, `value` | `translation_languages`, `language` (ISO 639-1) and `sources` (JSON: name, authors, license, links). |

### Examples

`examples` is a JSON list of `[sentence, translation]` pairs, with a third element for Tatoeba
sentences: `tatoeba:<sentence id>:<author>:<translation id>:<author>`. Tatoeba's license asks to
name each sentence's author: the sentence is at `https://tatoeba.org/en/sentences/show/<sentence id>`.
An empty author means Tatoeba records none.

```sql
SELECT e.display, e.translation, e.examples
FROM forms f JOIN entries e ON e.id = f.entry_id
WHERE f.form = 'gave' ORDER BY f.weak, e.importance DESC;
```
