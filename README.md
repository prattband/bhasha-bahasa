# Bhasha-Bahasa

**Do open AI models group people's words by meaning, or by language?**
A reproducible test of four open AI models across Indian and Indonesian languages.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prattband/bhasha-bahasa/blob/main/bhasha_bahasa.ipynb)

Hindi *bhāṣā*, Bengali *bhasha* and Indonesian *bahasa* all descend from the Sanskrit *bhāṣā*, "language". The name marks one shared question asked in two countries.

**New to AI and language technology?** Start with the [visual guide](#visual-guide), which explains vectors, TF-IDF, the AI models and both tests without code.

---

## Key findings

1. **The script wall.** Methods that compare spelling cannot see across alphabets: character overlap matched Bengali, Gujarati, Tamil and Urdu sentences to their Hindi translations only 10 to 15 per cent of the time. Multilingual AI models such as LaBSE matched every Indian language tested at 0.99 or above.
2. **Good matching can hide a language wall.** A model can find each sentence's translation almost every time and still sort smaller languages into separate groups. LaBSE matched Balinese translations 99 per cent of the time but grouped them with Indonesian only 37 per cent of the time; multilingual-e5-large, without its prefix, matched them 99 per cent of the time and grouped them with Indonesian only 14 per cent of the time.
3. **Which model is chosen matters most.** On the same sentences, Buginese was grouped with its Indonesian translation 2 per cent of the time with multilingual-e5-large, 21 per cent with LaBSE and 54 per cent with BGE-M3. BGE-M3 largely removed the wall in India and lowered it sharply in Indonesia, but even this model left Buginese, the least-resourced language tested, grouped correctly only about half the time.
4. **A simple correction helps only where the wall is high.** Subtracting each language's average position raised Buginese from 21 to 50 per cent with LaBSE and from 2 to 27 per cent with multilingual-e5-large in the harshest realistic test, but mostly lowered scores for BGE-M3. Testing should come before correcting.
5. **Hidden settings matter.** One prefix word, the one recommended in multilingual-e5-large's documentation, lowered its matching of Buginese from 91 to 43 per cent.
6. **Real text, same story.** Through the MediaWiki API, the software BASAibu Wiki also runs on, the audit was repeated on Wikipedia articles written separately in each language. Near-perfect matching again hid walls: multilingual-e5-large matched Tamil articles to their Hindi counterparts 97 per cent of the time but grouped them together only 11 per cent of the time. No model was safe in every setting, and the correction, computed as a real platform would compute it, lifted high walls without harming low ones. The Buginese articles available were mostly short stubs (median 88 characters), and 88 per cent of the sample were about French communes or France, largely bot-created: authentic Buginese writing online is too scarce to test models fairly.

![Figure 3: grouping with the main language for three models](figures/3_model_choice.png)

---

## Visual guide

![A visual guide to Bhasha-Bahasa. It explains why AI sorting can wall off smaller languages, the FLORES-200 test sentences, spelling-based matching (TF-IDF) and why it fails across alphabets, what a vector and an embedding are, the LaBSE and MiniLM models, the matching and grouping tests with results by language, why each language carries a shared offset or "hat", the centring fix and its results, how much the choice of model matters, results on real wiki text, four takeaways, limits and a glossary.](figures/bhasha_bahasa_guide.png)

---

## 1. Purpose

Governments and civic platforms increasingly use AI to read large volumes of public input: policy proposals, grievances, consultation responses, survey answers. In multilingual countries, that input arrives in many languages. A common shortcut translates everything into one dominant language, or analyses only the text written in it.

This project tests a quieter risk. Even when every language is included, an AI tool may group text **by the language it is written in rather than by what it says**. If that happens, a proposal written in Bhojpuri or Buginese ends up beside other proposals in the same language instead of beside proposals that make the same point in Hindi or Indonesian. The tool then reports shared priorities that are really shared languages, and voices in smaller languages are separated from the conversation without anyone deciding to separate them.

The project asks one measurable question: **when open models group sentences that mean the same thing in different languages, do they put them together?**

## 2. Why India and Indonesia

Both countries are deeply multilingual, and in both a dominant language sits above many others.

* **India.** Hindi is widely used in administration, and many languages of the Hindi belt, including Bhojpuri, Magahi, Awadhi and Chhattisgarhi, are often labelled its "dialects". The 2011 Census grouped many such mother tongues, including Bhojpuri, under Hindi. Maithili, by contrast, gained constitutional recognition in the Eighth Schedule in 2003. Other major languages, such as Bengali, Marathi, Gujarati, Tamil and Urdu, use different scripts entirely.
* **Indonesia.** Indonesian is the national language, while several hundred local languages remain in daily use. Civic platforms such as BASAibu Wiki invite young people to write policy proposals in local languages, including Balinese, Buginese, Banjarese and Javanese, and route the strongest proposals to policymakers.

Testing the same method in both countries shows whether a pattern belongs to one language system or to the technology itself.

## 3. Data

The project uses the devtest split of **FLORES-200**: 1,012 sentences from Wikinews, Wikibooks (Wikijunior) and Wikivoyage, translated by professional translators into about 200 languages. Because every language contains the same sentences, it is possible to check exactly whether a model treats two translations of one sentence as the same idea.

| Country | Pivot language | Languages tested |
|---|---|---|
| India | Hindi | Bhojpuri, Maithili, Magahi, Awadhi, Chhattisgarhi, Bengali, Marathi, Gujarati, Tamil, Urdu |
| Indonesia | Indonesian | Balinese, Buginese, Banjarese, Javanese, Sundanese, Minangkabau, Acehnese |

The grouping tests use four languages per country besides the pivot: Bhojpuri, Maithili, Bengali and Tamil for India; Balinese, Buginese, Banjarese and Javanese for Indonesia.

## 4. Method

The notebook runs in eight steps.

1. **Load the sentences.** One row per sentence, one column per language. Row 12 in Bhojpuri means the same as row 12 in Hindi.
2. **Spelling baseline.** Character n-gram TF-IDF (pieces of three to five characters) compares how sentences look, not what they mean. For each sentence in a local language, the method finds the closest sentence in the pivot language. **Matching accuracy** is the share of cases where the closest one is the true translation.
3. **Multilingual models.** Two open sentence-embedding models place each sentence on a "map of meaning", where translations should land close together whatever the language or script: **LaBSE** (trained to align sentences across 109 languages) and **paraphrase-multilingual-MiniLM-L12-v2** (a smaller model trained on about 50 languages). The same matching test is repeated.
4. **Grouping test.** Matching only asks whether a translation can be found when it is known to exist. A civic tool must instead sort a mixed pile of text into groups on its own. Sentences are sorted into 20 groups with k-means clustering, and three measures are computed:
   * **Language mixing** (0 to 1): each sentence is shown in one randomly chosen language, as real proposals would be. A score near 1 means every group mixes languages evenly; near 0 means every group holds one language. Technically, the size-weighted normalised entropy of each group's language mix.
   * **Translation cohesion** (0.2 to 1): all five versions of every sentence are sorted together. The score is the average share of a sentence's versions that land in the same group. Random vectors score about 0.28, so the measure separates meaning from noise.
   * **Same group as pivot** (0 to 1): for each language, the share of sentences placed in the same group as their pivot-language translation. Chance is about 0.05.
5. **Correction and robustness.** Each language's average vector is subtracted before grouping (per-language centring, after Libovický, Rosa and Fraser, 2020). Because FLORES is parallel, averages computed over the same sentences are unrealistically clean, so the correction is repeated with each language's average taken from **different topics** and from **different genres** (the devtest file is ordered by source, so consecutive blocks come from news, children's books and travel guides). Every test is run with five random seeds.
6. **Figures.** Matching accuracy by language and method (Figure 1), and the grouping score before and after correction (Figure 2).
7. **Current models.** Steps 3 to 5 are repeated with two current open models, **multilingual-e5-large** (Wang et al., 2024) and **BGE-M3** (Chen et al., 2024), alongside LaBSE, using the realistic correction only. multilingual-e5-large is run with the "query: " prefix that its documentation recommends for tasks other than retrieval; a check (Step 7c) repeats it with no prefix and with "passage: ". Figure 3 is drawn from the Step 7 tables.
8. **Real wiki text through the MediaWiki API.** The audit is repeated on Wikipedia, fetched through the MediaWiki API that any MediaWiki site, including BASAibu Wiki, exposes. For each local language, up to 300 random articles with a counterpart in Hindi or Indonesian are drawn, and the opening section of each is used (at least 80 characters). These texts are comparable rather than translated: each language's article was written separately. Each local language is sorted together with its main language into 20 groups, with five seeds; matching, grouping and the correction (each language's average taken from its own articles) are reported for LaBSE, multilingual-e5-large (no prefix) and BGE-M3.

## 5. Results

### 5.1 The script wall

![Figure 1: matching accuracy by language and method](figures/1_script_wall.png)

Character overlap matched Hindi-belt languages written in Devanagari well (0.90 to 0.97; Marathi 0.75) but failed for languages in other scripts: Bengali 0.10, Urdu 0.14, Gujarati 0.15, Tamil 0.15. LaBSE matched every Indian language at 0.99 or above, regardless of script. In Indonesia, where all languages tested use Latin script, character overlap scored 0.82 to 0.96 and LaBSE 0.83 to 1.00, with Buginese lowest for both. MiniLM scored below the spelling baseline for every Indonesian language (0.47 to 0.77) and failed on Bengali (0.22) and Tamil (0.11), which suggests these languages were weakly covered in its training.

### 5.2 The language wall

Grouping results for LaBSE, mean of five seeds:

| | India | Indonesia |
|---|---|---|
| Language mixing | 0.93 | 0.77 |
| Translation cohesion | 0.87 | 0.65 |

| Language | Same group as pivot | Language | Same group as pivot |
|---|---|---|---|
| Bengali | 0.88 | Javanese | 0.73 |
| Tamil | 0.88 | Balinese | 0.37 |
| Maithili | 0.75 | Banjarese | 0.37 |
| Bhojpuri | 0.71 | Buginese | 0.21 |

Every score varied by 0.04 or less across seeds. Two patterns stand out. First, **good matching can hide a language wall**: LaBSE matched Balinese translations 99 per cent of the time, yet placed them in the same group as Indonesian only 37 per cent of the time. Second, with LaBSE, the languages closest to Hindi in script and vocabulary, **Bhojpuri and Maithili, are separated from Hindi more often than Bengali and Tamil**; Section 5.4 shows that this pattern is weak with multilingual-e5-large and absent with BGE-M3, so it reflects particular models rather than the languages. MiniLM performed worse on every grouping measure (translation cohesion 0.56 for India and 0.58 for Indonesia, single run).

### 5.3 A simple correction

Subtracting each language's average vector removes a shared offset, a "language accent", that pulls sentences in one language together regardless of meaning. Results for LaBSE:

![Figure 2: the language wall and the correction](figures/2_language_wall.png)

| Language | Original | Centred, same sentences | Centred, different topics | Centred, different genres |
|---|---|---|---|---|
| Bengali | 0.88 | 0.90 | 0.88 | 0.78 |
| Tamil | 0.88 | 0.89 | 0.84 | 0.74 |
| Maithili | 0.75 | 0.89 | 0.85 | 0.79 |
| Bhojpuri | 0.71 | 0.84 | 0.82 | 0.81 |
| Javanese | 0.73 | 0.86 | 0.81 | 0.71 |
| Balinese | 0.37 | 0.77 | 0.73 | 0.72 |
| Banjarese | 0.37 | 0.75 | 0.73 | 0.64 |
| Buginese | 0.21 | 0.62 | 0.59 | 0.50 |

In Indonesia the correction survives realistic conditions: even when each language's average comes from a different genre, Balinese, Banjarese and Buginese are grouped with Indonesian roughly twice as often as before, and translation cohesion rises from 0.65 to at least 0.79. In India, where the wall was already low, the correction mostly redistributes separation: Bhojpuri and Maithili improve, but Bengali and Tamil fall under the genre shift, and cohesion barely changes (0.87 to 0.90). Where language walls are high, a cheap per-language correction removes much of them; where they are low, it does little.

### 5.4 Which model is chosen

In India, both current models match every language at 0.99 or above, as LaBSE does. In Indonesia they diverge: BGE-M3 matches local languages at 0.89 to 1.00, while multilingual-e5-large, in its recommended setup, matches them at only 0.43 to 0.69 (see 5.5). Grouping with the main language, mean of five seeds, before and after the correction (worst realistic case):

| Language | e5 | e5, corrected | LaBSE | LaBSE, corrected | BGE-M3 | BGE-M3, corrected |
|---|---|---|---|---|---|---|
| Bengali | 0.76 | 0.69 | 0.88 | 0.78 | 0.89 | 0.74 |
| Tamil | 0.74 | 0.65 | 0.88 | 0.74 | 0.87 | 0.71 |
| Maithili | 0.75 | 0.73 | 0.75 | 0.79 | 0.91 | 0.77 |
| Bhojpuri | 0.69 | 0.75 | 0.71 | 0.81 | 0.85 | 0.80 |
| Javanese | 0.02 | 0.32 | 0.73 | 0.71 | 0.86 | 0.69 |
| Balinese | 0.02 | 0.35 | 0.37 | 0.72 | 0.80 | 0.77 |
| Banjarese | 0.03 | 0.30 | 0.37 | 0.64 | 0.82 | 0.68 |
| Buginese | 0.02 | 0.27 | 0.21 | 0.50 | 0.54 | 0.59 |
| Cohesion, India | 0.88 | 0.84 | 0.87 | 0.87 | 0.92 | 0.86 |
| Cohesion, Indonesia | 0.54 | 0.71 | 0.65 | 0.79 | 0.83 | 0.81 |

The model chosen matters more than any correction. multilingual-e5-large builds an almost complete wall in Indonesia: every local language is grouped with Indonesian 2 to 3 per cent of the time, below chance. BGE-M3 largely removes the wall in India (all four languages 0.85 to 0.91) and lowers it sharply in Indonesia, but Buginese still trails at 0.54. The correction helps where the wall is high and mostly lowers scores for BGE-M3, where little language offset remains; Buginese is the one exception (0.54 to 0.59). Every score varied by 0.05 or less across five seeds.

### 5.5 A hidden setting

multilingual-e5-large expects a short prefix before each text. Its documentation recommends "query: " for tasks other than retrieval, and that setting was used above. A check repeats the Indonesian tests with no prefix and with "passage: ":

| Prefix | Matching, Indonesian local languages | Grouped with Indonesian (single run) |
|---|---|---|
| "query: " (recommended) | 0.43 to 0.69 | 0.02 to 0.03 |
| none | 0.91 to 1.00 | 0.10 to 0.15 |
| "passage: " | 0.76 to 0.97 | 0.02 to 0.04 |

The prefix decides the matching result: without it, multilingual-e5-large matches Buginese at 0.91, the best of any model tested, against 0.43 with the recommended prefix. The grouping wall survives every setting. Without the prefix, the model matches Balinese translations 99 per cent of the time yet groups them with Indonesian only 14 per cent of the time, the clearest case in this project of near-perfect matching hiding a language wall.

### 5.6 Real wiki text through the MediaWiki API

![Figure 4: matching and grouping on real Wikipedia text](figures/4_real_wiki_text.png)

Matching, grouping with the main language, and grouping after the correction, on Wikipedia articles (mean of five seeds; chance about 0.05, and 0.07 for Buginese):

| Language | Topics | LaBSE matching | LaBSE grouped | LaBSE corrected | e5 matching | e5 grouped | e5 corrected | BGE-M3 matching | BGE-M3 grouped | BGE-M3 corrected |
|---|---|---|---|---|---|---|---|---|---|---|
| Bengali | 300 | 0.93 | 0.84 | 0.86 | 0.97 | 0.25 | 0.84 | 0.96 | 0.81 | 0.84 |
| Bhojpuri | 300 | 0.92 | 0.76 | 0.84 | 0.98 | 0.75 | 0.84 | 0.97 | 0.84 | 0.85 |
| Maithili | 300 | 0.90 | 0.82 | 0.88 | 0.97 | 0.81 | 0.89 | 0.98 | 0.91 | 0.92 |
| Tamil | 300 | 0.95 | 0.84 | 0.84 | 0.97 | 0.11 | 0.82 | 0.98 | 0.78 | 0.79 |
| Balinese | 300 | 0.87 | 0.38 | 0.71 | 0.99 | 0.77 | 0.94 | 0.99 | 0.56 | 0.86 |
| Banjarese | 300 | 0.92 | 0.65 | 0.87 | 0.98 | 0.91 | 0.96 | 0.98 | 0.39 | 0.90 |
| Buginese | 158 | 0.38 | 0.16 | 0.24 | 0.39 | 0.16 | 0.19 | 0.40 | 0.23 | 0.22 |
| Javanese | 300 | 0.90 | 0.87 | 0.85 | 1.00 | 0.90 | 0.95 | 0.99 | 0.87 | 0.91 |

Three patterns hold on real text. First, near-perfect matching again hides walls: multilingual-e5-large matches Tamil and Bengali articles to their Hindi counterparts 97 per cent of the time but groups them together only 11 and 25 per cent of the time. Second, no model is safe everywhere: on this text BGE-M3 separates Banjarese from Indonesian (0.39) while e5 does not (0.91), the reverse of the translated test. Third, the correction, with each language's average computed from its own articles as a real platform would compute it, lifts the high walls (Tamil with e5 from 0.11 to 0.82; Banjarese with BGE-M3 from 0.39 to 0.90; Balinese with LaBSE from 0.38 to 0.71) and barely changes the low ones.

Buginese is again the weakest language, but this test cannot judge the models fairly on it. Only 158 sampled articles had enough text; their median length is 88 characters (160 for Balinese); 88 per cent mention French communes or France, mostly as bot-created stubs that differ only by name; and some link to Indonesian list pages rather than to matching articles. The result says more about how little authentic Buginese writing exists online than about the models. Because pairs are sorted two languages at a time and the texts are comparable rather than translated, these numbers are not directly comparable with Sections 5.2 to 5.5.

## 6. How to read the results

* A high matching score does not show that a tool is safe to use. Matching asks whether a translation can be found when it is known to exist; real platforms must group text with no answer key.
* A low score for a language does not mean the language is "harder". It usually means the language had less data when the model was trained, which is a question of resources and power, not of the language itself.
* Results depend on the model and its settings. A model can work well for one country and fail for another: multilingual-e5-large grouped Indian languages with Hindi 69 to 76 per cent of the time, but Indonesian local languages with Indonesian only 2 to 3 per cent of the time. Any team should test the model it actually plans to use, with its actual settings.
* The correction is not always an improvement: it helps models with a high wall and can harm models with a low one.
* The correction requires knowing which language each text is in. Platforms that collect proposals usually do, but mixed-language posts complicate this.

## 7. Limits

* FLORES-200 sentences come from news, children's books and travel guides, not from civic proposals. Results on real proposals will differ.
* Professional translations are more standardised than everyday writing, mixed-language posts or regional spellings.
* Twenty groups, four languages per country and 1,012 sentences make a small test. It shows a pattern; it does not certify or condemn any tool.
* Four embedding models were tested, each with one setting apart from the e5 prefix check. Other models, settings or grouping methods (such as the HDBSCAN clustering used by BERTopic) may behave differently.
* The Wikipedia test (Section 5.6) uses comparable rather than translated articles, sorts two languages at a time, and depends on what each Wikipedia contains; for Buginese, that is mostly short, bot-created stubs about French communes.
* FLORES-200 does not include several languages relevant to Indian governance, such as Rajasthani varieties (Marwari, Mewari), so they could not be tested.
* No conclusion about any real platform should be drawn without evaluation by native speakers and by the communities whose words are being grouped.
* No personal data is used.

## 8. What comes next

1. **A reusable audit.** Because results vary so much by model and setting, package the matching test, the grouping test and the correction so that any team can check its own model, settings and data for language walls before launch.
2. **Real civic text, with consent.** Repeat the test on actual proposals, with the agreement of the people who wrote them and the platform that hosts them. The Step 8 code already reads any MediaWiki site, including BASAibu Wiki, through its standard API.
3. **Community correction.** Let contributors rename, merge and correct groups, with their corrections taking priority over the model.
4. **More scripts and languages.** Add languages such as Santali (Ol Chiki script), Sasak and Rajasthani varieties, which are rarely covered by existing tools.
5. **Return to The Harm Lexicon.** Re-run the earlier workplace-harm analysis across scripts and languages, and diagnose why the first attempt produced weak findings.

## 9. Run it yourself

1. Click **Open in Colab** above.
2. Choose **Runtime → Change runtime type → T4 GPU**.
3. Run the cells in order. Step 3 downloads two models (about 2 GB) and Step 7 two more (about 4.5 GB). Steps 5 and 7 take several minutes each, and Step 8 needs internet access to Wikipedia (about 10 minutes to fetch).

Repository contents:

* `bhasha_bahasa.ipynb`: the full notebook, with results and notes under each step
* `figures/`: the four figures and the visual guide shown above
* `LICENSE`: MIT licence for the code

## 10. Where the idea comes from

The project brings together three strands of earlier work by Pratishruti Bandyopadhyay.

1. **Policy work.** Work inside a state government policy cell in India, reading schemes, notifications and proposals, showed how much depends on which voices reach decision makers, and in which language.
2. **Computational research.** Research at the DST Centre for Policy Research, Indian Institute of Science, used multilingual topic modelling (BERTopic) and network analysis to map patterns across text in many languages. This project applies the same family of methods to a civic question.
3. **Language and harm.** *The Harm Lexicon* (M.Sc. dissertation, IIT Jodhpur) and the simulation [*NameIT: Lexon*](https://prattband.github.io/NameIT_Lexon/) studied how language can carry harm that formal systems fail to see. This project asks a related question at the scale of whole languages: what does a system fail to see when it sorts people by the language they speak?

## 11. Readings

**Language inequality in language technology**
* Joshi, P., Santy, S., Budhiraja, A., Bali, K., and Choudhury, M. (2020). The State and Fate of Linguistic Diversity and Inclusion in the NLP World. *Proceedings of ACL 2020.*
* Blodgett, S. L., Barocas, S., Daumé III, H., and Wallach, H. (2020). Language (Technology) is Power: A Critical Survey of "Bias" in NLP. *Proceedings of ACL 2020.*
* Bird, S. (2020). Decolonising Speech and Language Technology. *Proceedings of COLING 2020.*
* Bender, E. M. (2019). The #BenderRule: On Naming the Languages We Study and Why It Matters. *The Gradient.*

**Indonesian and Indian language technology**
* Aji, A. F., et al. (2022). One Country, 700+ Languages: NLP Challenges for Underrepresented Languages and Dialects in Indonesia. *Proceedings of ACL 2022.*
* Winata, G. I., et al. (2023). NusaX: Multilingual Parallel Sentiment Dataset for 10 Indonesian Local Languages. *Proceedings of EACL 2023.*
* Gala, J., et al. (2023). IndicTrans2: Towards High-Quality and Accessible Machine Translation Models for all 22 Scheduled Indian Languages. *Transactions on Machine Learning Research.*

**Data, models and methods used here**
* NLLB Team (2022). No Language Left Behind: Scaling Human-Centered Machine Translation. *arXiv:2207.04672.* Introduces FLORES-200.
* Feng, F., Yang, Y., Cer, D., Arivazhagan, N., and Wang, W. (2022). Language-agnostic BERT Sentence Embedding. *Proceedings of ACL 2022.*
* Reimers, N., and Gurevych, I. (2020). Making Monolingual Sentence Embeddings Multilingual using Knowledge Distillation. *Proceedings of EMNLP 2020.*
* Wang, L., Yang, N., Huang, X., Yang, L., Majumder, R., and Wei, F. (2024). Multilingual E5 Text Embeddings: A Technical Report. *arXiv:2402.05672.*
* Chen, J., Xiao, S., Zhang, P., Luo, K., Lian, D., and Liu, Z. (2024). BGE M3-Embedding: Multi-Lingual, Multi-Functionality, Multi-Granularity Text Embeddings Through Self-Knowledge Distillation. *arXiv:2402.03216.*
* Libovický, J., Rosa, R., and Fraser, A. (2020). On the Language Neutrality of Pre-trained Multilingual Representations. *Findings of EMNLP 2020*, 1663-1674. The source of per-language centring.
* Grootendorst, M. (2022). BERTopic: Neural Topic Modeling with a Class-based TF-IDF Procedure. *arXiv:2203.05794.*

**Language and society**
* Mohanty, A. K. (2010). Languages, Inequality and Marginalization: Implications of the Double Divide in Indian Multilingualism. *International Journal of the Sociology of Language*, 205, 131-154.
* Sneddon, J. (2003). *The Indonesian Language: Its History and Role in Modern Society.* UNSW Press.

**Civic technology**
* Small, C., Bjorkegren, M., Erkkilä, T., Shaw, L., and Megill, C. (2021). Polis: Scaling Deliberation by Mapping High Dimensional Opinion Spaces. *Recerca*, 26(2).

## 12. Credits and licence

Built by Pratishruti Bandyopadhyay. Code under the MIT licence. FLORES-200 data under CC BY-SA 4.0, credited to the NLLB Team; the notebook displays sample sentences from it under the same licence. Wikipedia text (CC BY-SA 4.0) is fetched at run time for aggregate tests and is not stored in the repository. Code and documentation were developed with assistance from Claude (Anthropic); all runs, results and interpretations were checked by the author.
