# Bhasha-Bahasa

**Do open AI models group people's words by meaning, or by language?**
A reproducible test across Indian and Indonesian languages.

Hindi *bhāṣā*, Bengali *bhasha* and Indonesian *bahasa* all descend from the Sanskrit *bhāṣā*, "language". The name marks one shared question asked in two countries.

## 1. Purpose

Governments and civic platforms increasingly use AI to read large volumes of public input: policy proposals, grievances, consultation responses, survey answers. In multilingual countries, that input arrives in many languages. A common shortcut translates everything into one dominant language, or analyses only the text written in it.

This project tests a quieter risk. Even when every language is included, an AI tool may group text **by the language it is written in rather than by what it says**. If that happens, a proposal written in Bhojpuri or Buginese ends up beside other proposals in the same language instead of beside proposals that make the same point in Hindi or Indonesian. The tool then reports shared priorities that are really shared languages, and voices in smaller languages are separated from the conversation without anyone deciding to separate them.

The project asks one measurable question: **when open models group sentences that mean the same thing in different languages, do they put them together?**

## 2. Why India and Indonesia

Both countries are deeply multilingual, and in both a dominant language sits above many others.

* **India.** Hindi is widely used in administration, and many languages of the Hindi belt, including Bhojpuri, Magahi, Awadhi and Chhattisgarhi, are often labelled its "dialects". Census practice has grouped many such mother tongues under Hindi. Maithili, by contrast, gained constitutional recognition in the Eighth Schedule in 2003. Other major languages, such as Bengali, Marathi, Gujarati, Tamil and Urdu, use different scripts entirely.
* **Indonesia.** Indonesian is the national language, while several hundred local languages remain in daily use. Civic platforms such as BASAibu Wiki invite young people to write policy proposals in local languages, including Balinese, Buginese, Banjarese and Javanese, and route the strongest proposals to policymakers.

Testing the same method in both countries shows whether a pattern belongs to one language system or to the technology itself.

## 3. Where the Idea Comes From

The project brings together three strands of earlier work by Pratishruti Bandyopadhyay.

1. **Policy work.** Work inside a state government policy cell in India, reading schemes, notifications and proposals, showed how much depends on which voices reach decision makers, and in which language.
2. **Computational research.** Research at the DST Centre for Policy Research, Indian Institute of Science, used multilingual topic modelling (BERTopic) and network analysis to map patterns across text in many languages. This project applies the same family of methods to a civic question.
3. **Language and harm.** *The Harm Lexicon* (M.Sc. dissertation, IIT Jodhpur) and the simulation *NameIT: Lexon* studied how language can carry harm that formal systems fail to see. This project asks a related question at the scale of whole languages: what does a system fail to see when it sorts people by the language they speak?

It also draws on a body of research showing that language technology serves a small number of languages well and most others poorly (see Readings).

## 4. The Data

The project uses **FLORES-200**, a public benchmark of 1,012 sentences from news and wiki-style articles, translated by professional translators into about 200 languages. Because every language contains the same sentences, it is possible to check exactly whether a model treats two translations of one sentence as the same idea.

| Country | Dominant language | Languages tested |
|---|---|---|
| India | Hindi | Bhojpuri, Maithili, Magahi, Awadhi, Chhattisgarhi, Bengali, Marathi, Gujarati, Tamil, Urdu |
| Indonesia | Indonesian | Balinese, Buginese, Banjarese, Javanese, Sundanese, Minangkabau, Acehnese |

FLORES-200 is licensed CC BY-SA 4.0. The sentences are not civic proposals; Section 8 explains why that matters.

## 5. How It Works, Step by Step

### Step 1: Load the sentences
Each row of the table is one sentence; each column is one language. Row 12 in Bhojpuri means the same as row 12 in Hindi.

### Step 2: The word-based baseline
The simplest approach breaks every sentence into small pieces of three to five characters and treats two sentences as similar when they share many pieces (a method called character n-gram TF-IDF). It needs no AI model. It can only see **spelling**, not meaning, so it is expected to work between languages that share a script and many words, and to fail between languages written in different scripts.

### Step 3: Multilingual AI models
Sentence-embedding models turn a sentence into a long list of numbers, a position on a "map of meaning". These models were trained on translated sentence pairs, so that a sentence and its translation should land close together on the map, whatever the language or script. Two open models are compared:

* **paraphrase-multilingual-MiniLM-L12-v2**, a small, fast model trained on around 50 languages.
* **LaBSE** (Language-agnostic BERT Sentence Embedding), a larger model trained to align sentences across 109 languages.

Languages outside a model's training data may be placed poorly on its map. The results show where.

### Step 4: The matching test
For each sentence in a local language, the method finds the closest sentence in the dominant language. If the closest one is its true translation, the match is correct. The score is the share of correct matches, from 0 to 1. This is the **easier test**: it only asks whether a translation can be recognised when it is known to exist.

### Step 5: The mixed-language grouping test
This is the test that matters for a civic tool. Each sentence is shown in **one randomly chosen language**, as real proposals would be, and the model sorts all sentences into 20 groups (k-means clustering).

The **language-mixing score** then measures what the groups are made of:

* **Close to 1:** each group mixes all languages evenly. The model grouped by meaning.
* **Close to 0:** each group contains one language. The model grouped by language, and smaller-language voices were walled off.

Technically, the score is the normalised entropy of the language mix in each group, averaged and weighted by group size.

### Step 6: Figures
Three figures summarise the results: matching scores by language, language-mixing scores by model, and the language make-up of every group.

## 6. Results

*[To be completed after running the notebook. For each figure, state what it shows in one sentence, then the main finding.]*

* **Matching, India:** [result]
* **Matching, Indonesia:** [result]
* **Grouping by meaning or by language:** [result]
* **Languages most at risk of being walled off:** [result]

## 7. How to Read the Results

* A high matching score does not prove a tool is safe to use. Translations of one sentence often share names and numbers, which makes matching easier than real-world grouping.
* The mixing score is the stronger signal, because real proposals arrive one language at a time.
* A low score for a language does not mean the language is "harder". It usually means the language had less data when the model was trained, which is a question of resources and power, not of the language itself.

## 8. Limits

* FLORES-200 sentences come from news and wiki-style articles, not from civic proposals. Results on real proposals will differ.
* Each language is represented by professional translations, which are more standardised than everyday writing, mixed-language posts or regional spellings.
* Twenty groups and 1,012 sentences make a small test. It shows a pattern; it does not certify a tool.
* No conclusion about any real platform should be drawn without evaluation by native speakers and by the communities whose words are being grouped.
* No personal data is used.

## 9. What Comes Next

1. **Real civic text, with consent.** Repeat the test on actual proposals, with the agreement of the people who wrote them and the platform that hosts them.
2. **Community correction.** Let contributors rename, merge and correct groups, with their corrections taking priority over the model.
3. **More scripts and languages.** Add languages such as Santali (Ol Chiki script) and Sasak, which are rarely covered by existing tools.
4. **Return to The Harm Lexicon.** Re-run the earlier workplace-harm analysis across scripts and languages, and diagnose why the first attempt produced weak findings: small corpus, fictional dialogue, or methods that only catch explicit harm and miss coercion that is implied.

## 10. Readings

### Language inequality in language technology
* Joshi, P., Santy, S., Budhiraja, A., Bali, K., and Choudhury, M. (2020). The State and Fate of Linguistic Diversity and Inclusion in the NLP World. *Proceedings of ACL 2020.* Sorts the world's languages into classes by available data and shows that most fall far behind.
* Blodgett, S. L., Barocas, S., Daumé III, H., and Wallach, H. (2020). Language (Technology) is Power: A Critical Survey of "Bias" in NLP. *Proceedings of ACL 2020.* Argues that bias in language technology must be tied to power and social hierarchy.
* Bird, S. (2020). Decolonising Speech and Language Technology. *Proceedings of COLING 2020.* Questions who language technology is built for, and by whom.
* Bender, E. M. (2019). The #BenderRule: On Naming the Languages We Study and Why It Matters. *The Gradient.* Why every result should name its languages.

### Indonesian and Indian language technology
* Aji, A. F., et al. (2022). One Country, 700+ Languages: NLP Challenges for Underrepresented Languages and Dialects in Indonesia. *Proceedings of ACL 2022.*
* Winata, G. I., et al. (2023). NusaX: Multilingual Parallel Sentiment Dataset for 10 Indonesian Local Languages. *Proceedings of EACL 2023.*
* Gala, J., et al. (2023). IndicTrans2: Towards High-Quality and Accessible Machine Translation Models for all 22 Scheduled Indian Languages. *Transactions on Machine Learning Research.*

### Data and models used here
* NLLB Team (2022). No Language Left Behind: Scaling Human-Centered Machine Translation. *arXiv:2207.04672.* Introduces FLORES-200.
* Feng, F., Yang, Y., Cer, D., Arivazhagan, N., and Wang, W. (2022). Language-agnostic BERT Sentence Embedding. *Proceedings of ACL 2022.* The LaBSE model.
* Reimers, N., and Gurevych, I. (2020). Making Monolingual Sentence Embeddings Multilingual using Knowledge Distillation. *Proceedings of EMNLP 2020.* How the multilingual MiniLM model was trained.
* Grootendorst, M. (2022). BERTopic: Neural Topic Modeling with a Class-based TF-IDF Procedure. *arXiv:2203.05794.*

### Language and society
* Mohanty, A. K. (2010). Languages, Inequality and Marginalization: Implications of the Double Divide in Indian Multilingualism. *International Journal of the Sociology of Language*, 205, 131-154.
* Sneddon, J. (2003). *The Indonesian Language: Its History and Role in Modern Society.* UNSW Press.

### Civic technology
* Small, C., Bjorkegren, M., Erkkilä, T., Shaw, L., and Megill, C. (2021). Polis: Scaling Deliberation by Mapping High Dimensional Opinion Spaces. *Recerca*, 26(2). How opinion maps are used in public deliberation, including vTaiwan.

## 11. Credits and Licence

Built by Pratishruti Bandyopadhyay. Code under the MIT licence. FLORES-200 data under CC BY-SA 4.0, credited to the NLLB Team. Related work: [NameIT: Lexon](https://prattband.github.io/NameIT_Lexon/).
