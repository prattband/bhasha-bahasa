# Bhasha-Bahasa

**Do open AI models group people's words by meaning, or by language?**
A reproducible test across Indian and Indonesian languages.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/prattband/bhasha-bahasa/blob/main/bhasha_bahasa.ipynb)

Hindi *bhāṣā*, Bengali *bhasha* and Indonesian *bahasa* all descend from the Sanskrit *bhāṣā*, "language". The name marks one shared question asked in two countries.

**New to AI and language technology?** Start with the [visual guide](#visual-guide), which explains vectors, TF-IDF, LaBSE, MiniLM and both tests without code.

---

## Key findings

1. **The script wall.** Methods that compare spelling cannot see across alphabets: character overlap matched Bengali, Gujarati, Tamil and Urdu sentences to their Hindi translations only 10 to 15 per cent of the time. The multilingual model LaBSE matched every language tested at 0.99 or above in India and 0.83 or above in Indonesia.
2. **The language wall.** Even LaBSE separates smaller languages when it sorts mixed text into groups. Buginese sentences were grouped with their Indonesian translations only 21 per cent of the time, and Balinese and Banjarese 37 per cent, although LaBSE matched those translations almost perfectly. In India, Bhojpuri (71 per cent) and Maithili (75 per cent) were separated from Hindi more often than Bengali and Tamil (88 per cent).
3. **A simple correction.** Subtracting each language's average position removes much of the wall where it is high. In the harshest realistic test, Buginese rose from 21 to 50 per cent, Balinese from 37 to 72 and Banjarese from 37 to 64. Buginese still trails, which points to a remaining gap in how well the model represents it.

![Figure 2: the language wall and the correction](figures/2_language_wall.png)

---

## Visual guide

![A visual guide to Bhasha-Bahasa. It explains why AI sorting can wall off smaller languages, the FLORES-200 test sentences, spelling-based matching (TF-IDF) and why it fails across alphabets, what a vector and an embedding are, the LaBSE and MiniLM models, the matching and grouping tests with results by language, why each language carries a shared offset or "hat", the centring fix and its results, three takeaways, limits and a glossary.](figures/bhasha_bahasa_guide.png)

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

The notebook runs in six steps.

1. **Load the sentences.** One row per sentence, one column per language. Row 12 in Bhojpuri means the same as row 12 in Hindi.
2. **Spelling baseline.** Character n-gram TF-IDF (pieces of three to five characters) compares how sentences look, not what they mean. For each sentence in a local language, the method finds the closest sentence in the pivot language. **Matching accuracy** is the share of cases where the closest one is the true translation.
3. **Multilingual models.** Two open sentence-embedding models place each sentence on a "map of meaning", where translations should land close together whatever the language or script: **LaBSE** (trained to align sentences across 109 languages) and **paraphrase-multilingual-MiniLM-L12-v2** (a smaller model trained on about 50 languages). The same matching test is repeated.
4. **Grouping test.** Matching only asks whether a translation can be found when it is known to exist. A civic tool must instead sort a mixed pile of text into groups on its own. Sentences are sorted into 20 groups with k-means clustering, and three measures are computed:
   * **Language mixing** (0 to 1): each sentence is shown in one randomly chosen language, as real proposals would be. A score near 1 means every group mixes languages evenly; near 0 means every group holds one language. Technically, the size-weighted normalised entropy of each group's language mix.
   * **Translation cohesion** (0.2 to 1): all five versions of every sentence are sorted together. The score is the average share of a sentence's versions that land in the same group. Random vectors score about 0.28, so the measure separates meaning from noise.
   * **Same group as pivot** (0 to 1): for each language, the share of sentences placed in the same group as their pivot-language translation. Chance is about 0.05.
5. **Correction and robustness.** Each language's average vector is subtracted before grouping (per-language centring, after Libovický, Rosa and Fraser, 2020). Because FLORES is parallel, averages computed over the same sentences are unrealistically clean, so the correction is repeated with each language's average taken from **different topics** and from **different genres** (the devtest file is ordered by source, so consecutive blocks come from news, children's books and travel guides). Every test is run with five random seeds.
6. **Figures.** Matching accuracy by language and method (Figure 1), and the grouping score before and after correction (Figure 2).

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

Every score varied by 0.04 or less across seeds. Two patterns stand out. First, **good matching can hide a language wall**: LaBSE matched Balinese translations 99 per cent of the time, yet placed them in the same group as Indonesian only 37 per cent of the time. Second, in India the languages closest to Hindi in script and vocabulary, **Bhojpuri and Maithili, are separated from Hindi more often than Bengali and Tamil**. MiniLM performed worse on every grouping measure (translation cohesion 0.56 for India and 0.58 for Indonesia, single run).

### 5.3 A simple correction

Subtracting each language's average vector removes a shared offset, a "language accent", that pulls sentences in one language together regardless of meaning.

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

## 6. How to read the results

* A high matching score does not show that a tool is safe to use. Matching asks whether a translation can be found when it is known to exist; real platforms must group text with no answer key.
* A low score for a language does not mean the language is "harder". It usually means the language had less data when the model was trained, which is a question of resources and power, not of the language itself.
* The correction requires knowing which language each text is in. Platforms that collect proposals usually do, but mixed-language posts complicate this.

## 7. Limits

* FLORES-200 sentences come from news, children's books and travel guides, not from civic proposals. Results on real proposals will differ.
* Professional translations are more standardised than everyday writing, mixed-language posts or regional spellings.
* Twenty groups, four languages per country and 1,012 sentences make a small test. It shows a pattern; it does not certify or condemn any tool.
* FLORES-200 does not include several languages relevant to Indian governance, such as Rajasthani varieties (Marwari, Mewari), so they could not be tested.
* No conclusion about any real platform should be drawn without evaluation by native speakers and by the communities whose words are being grouped.
* No personal data is used.

## 8. What comes next

1. **A reusable audit.** Package the grouping test and the correction so that any team can check its own data for language walls before launch.
2. **Real civic text, with consent.** Repeat the test on actual proposals, with the agreement of the people who wrote them and the platform that hosts them.
3. **Community correction.** Let contributors rename, merge and correct groups, with their corrections taking priority over the model.
4. **More scripts and languages.** Add languages such as Santali (Ol Chiki script), Sasak and Rajasthani varieties, which are rarely covered by existing tools.
5. **Return to The Harm Lexicon.** Re-run the earlier workplace-harm analysis across scripts and languages, and diagnose why the first attempt produced weak findings.

## 9. Run it yourself

1. Click **Open in Colab** above.
2. Choose **Runtime → Change runtime type → T4 GPU**.
3. Run the cells in order. Step 3 downloads two models (about 2 GB). Step 5 takes a few minutes on CPU.

Repository contents:

* `bhasha_bahasa.ipynb`: the full notebook, with results and notes under each step
* `figures/`: the two figures shown above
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
* Libovický, J., Rosa, R., and Fraser, A. (2020). On the Language Neutrality of Pre-trained Multilingual Representations. *Findings of EMNLP 2020*, 1663-1674. The source of per-language centring.
* Grootendorst, M. (2022). BERTopic: Neural Topic Modeling with a Class-based TF-IDF Procedure. *arXiv:2203.05794.*

**Language and society**
* Mohanty, A. K. (2010). Languages, Inequality and Marginalization: Implications of the Double Divide in Indian Multilingualism. *International Journal of the Sociology of Language*, 205, 131-154.
* Sneddon, J. (2003). *The Indonesian Language: Its History and Role in Modern Society.* UNSW Press.

**Civic technology**
* Small, C., Bjorkegren, M., Erkkilä, T., Shaw, L., and Megill, C. (2021). Polis: Scaling Deliberation by Mapping High Dimensional Opinion Spaces. *Recerca*, 26(2).

## 12. Credits and licence

Built by Pratishruti Bandyopadhyay. Code under the MIT licence. FLORES-200 data under CC BY-SA 4.0, credited to the NLLB Team; the notebook displays sample sentences from it under the same licence. Code and documentation were developed with assistance from Claude (Anthropic); all runs, results and interpretations were checked by the author.
