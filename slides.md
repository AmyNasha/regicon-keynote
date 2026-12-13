---
theme: none
title: "Generative AI for under-resourced languages: lessons from Malay"
info: |
  RegICON 2026 keynote, 20 December 2026. Universiti Putra Malaysia.
author: "Nurul Amelina Nasharuddin"
canvasWidth: 1920
aspectRatio: 16/9
colorSchema: light
routerMode: hash
transition: fade
download: false
drawings:
  persist: false
fonts:
  sans: Archivo
  serif: Literata,Noto Naskh Arabic
  weights: '400,600,700'
  italic: true
  provider: google
class: tint
---

<div class="slide slide-cover">
<div class="logos">
<img class="home" src="./logos/upm-putra.png" alt="Universiti Putra Malaysia and PUTRA">
<img src="./logos/gauhati.png" alt="Gauhati University">
<img src="./logos/regicon.png" alt="RegICON">
</div>
<p class="eyebrow">RegICON keynote</p>
<h1>Generative AI for under-resourced languages: lessons from Malay</h1>
<p class="lead">What changed, what still breaks, and what Malaysia and India can build together</p>
<div class="spacer"></div>
<p>Nurul Amelina Nasharuddin</p>
<p>Faculty of Computer Science and Information Technology, Universiti Putra Malaysia</p>
<p>RegICON 2026 · Regional International Conference on Natural Language Processing · 20 December 2026</p>
</div>

<!--
Cover. Up while you are introduced, then thank the organisers and say why they asked for a Malay focus. Add your job title after your name if you want it shown.
-->

---
class: tint
---

<div class="slide slide-opening">
<p class="eyebrow">Opening · 5 min</p>
<h2>Two everyday Malaysian sentences</h2>
<div class="cols">
<div v-click class="col">
<p class="sentence">“Demo nok gi mano?”</p>
<p class="gloss">Kelantanese. Standard Malay: “Awak nak pergi mana?” Where are you going?</p>
</div>
<div v-click class="col">
<p class="sentence">“Eh, I tak sure lah meeting tu jadi ke tak.”</p>
<p class="gloss">Malay–English code-switching, with the particles lah and ke. I’m not sure whether that meeting is on.</p>
</div>
</div>
<div class="spacer"></div>
<p v-click class="lead">Ask a chatbot to translate, explain or reply to these, and watch what it does.</p>
</div>

<!--
Opening, minutes 0 to 5.

Read both sentences aloud. The first is Kelantanese: demo means you, nok means want or going to, gi is pergi, mano is mana. The second is the code-switched Malay and English many Malaysians speak every day, with the discourse particles lah and ke.

Before the talk, paste both into one or two chatbots and screenshot what you get. Show the real answer here rather than claiming a failure you have not seen. If the model handles them well, that is also a good story: it shows how far things have moved, and sets up the harder cases later in the talk.

Ask the room: how many of you could write a sentence like this in your own language that a model would get wrong? Most hands go up. That is the theme of the hour.
-->

---

<div class="slide slide-roadmap">
<p class="eyebrow">The next 45 minutes</p>
<h2>Five stops</h2>
<div class="steps">
<div class="step rise d1"><p class="n">1</p><p class="t">Malay’s situation</p><p class="m">Under-resourced for its size</p></div>
<div class="step rise d2"><p class="n">2</p><p class="t">What GenAI changed</p><p class="m">Big models, regional transfer, local models</p></div>
<div class="step rise d3"><p class="n">3</p><p class="t">What still breaks</p><p class="m">Speech, dialects, Jawi, culture</p></div>
<div class="step rise d4"><p class="n">4</p><p class="t">A bridge to India</p><p class="m">Shared problems, shared work</p></div>
<div class="step rise d4"><p class="n">5</p><p class="t">Classrooms and a call</p><p class="m">Students, educators, open data</p></div>
</div>
<div class="spacer"></div>
<p>Then 15 minutes for your questions.</p>
</div>

<!--
Still within the opening, about 30 seconds. Walk through the five stops quickly. Say plainly that you are speaking as an educator and computer scientist who is coming back to Malay NLP, so this is a map of where the field stands, built from recent benchmarks, rather than a report of your own models. That framing invites the researchers in the room to add what they know in the Q&A.
-->

---
# Malay’s situation: why it is under-resourced, shown through MalayMMLU and MyCulture.
---

<div class="slide slide-situation">
<p class="eyebrow">1 · Malay’s situation · 8 min</p>
<h2>A national language that is still under-resourced</h2>
<div class="cards">
<div v-click class="card"><h3>Widely spoken</h3><p class="body">National language of Malaysia, Brunei and Singapore, and closely related to Indonesian.</p></div>
<div v-click class="card"><h3>Many layers</h3><p class="body">Standard Malay, colloquial speech, regional dialects, and mixing with English, Chinese and Tamil.</p></div>
<div v-click class="card"><h3>Two scripts</h3><p class="body">Rumi (Latin) for most writing, Jawi (Arabic-based) for religion, heritage and signage.</p></div>
</div>
<div class="spacer"></div>
<p v-click class="lead">The shortage is not speakers. It is curated, open, well-evaluated data for each of these layers.</p>
</div>

<!--
Section 1, minutes 5 to 13. This slide takes about 2 minutes.

Why I say under-resourced rather than low-resource: Malay has many speakers and plenty of raw web text, much of it overlapping with Indonesian. What it lacks is carefully built, openly shared and properly evaluated resources, especially for the layers below standard written Malay.

Speaker count: I left out a figure on purpose. If you want one, take it from a source you trust and add it here.

Lead into the next two slides: two benchmarks show the gap clearly, one on school and university knowledge, one on culture.
-->

---
class: has-source
---

<div class="slide slide-malaymmlu">
<p class="eyebrow">Benchmark · knowledge</p>
<h2>MalayMMLU: the first large Malay knowledge test</h2>
<div class="stats">
<div v-click class="stat"><p class="num">24,213</p><p class="label">questions across 22 subjects, primary to university level</p></div>
<div v-click class="stat"><p class="num">44</p><p class="label">language and vision-language models tested</p></div>
<div v-click class="stat"><p class="num">84.98%</p><p class="label">best score, GPT-4o; best open model Llama-3.1-70B at 78.44%</p></div>
</div>
<div class="spacer"></div>
<p v-click class="lead">A language-ID tool labelled about half of the questions as Indonesian.</p>
<p class="source">Poh et al., MalayMMLU: A Multitask Benchmark for the Low-Resource Malay Language, Findings of EMNLP 2024, pp. 650–669 (Universiti Malaya and YTL AI Labs)</p>
</div>

<!--
About 3 minutes.

MalayMMLU was built by Universiti Malaya and YTL AI Labs and published in Findings of EMNLP 2024. It has 24,213 multiple-choice questions in 22 subjects, grouped into Language, Humanities, STEM, Social Science and Others, drawn from the Malaysian curriculum.

Findings worth saying out loud:
- Only GPT-4o and GPT-4 scored above 80%. GPT-4o averaged 84.98%. The best open model, Llama-3.1-70B, reached 78.44%.
- Accuracy fell as education level rose and as questions got longer.
- Few-shot examples did not help.
- A fastText language classifier labelled about half of the questions as Indonesian. That tells you how close the two languages are, and why tools built for one get confused by the other.

Point to make: this is a strong start, but it tests textbook knowledge in standard Malay, in multiple-choice form. Hold that thought for the next slide.
-->

---
class: has-source
---

<div class="slide slide-myculture">
<p class="eyebrow">Benchmark · culture</p>
<h2>MyCulture: remove the answer options and scores fall</h2>
<div class="stats">
<div v-click class="stat"><p class="num">2,652</p><p class="label">questions in Malay on arts, attire, customs, entertainment, food and religion</p></div>
<div v-click class="stat"><p class="num">67.87%</p><p class="label">GPT-4o with answer options given</p></div>
<div v-click class="stat"><p class="num">38.39%</p><p class="label">GPT-4o on the same knowledge without options, a drop of 29.48 points</p></div>
</div>
<div class="spacer"></div>
<p v-click class="lead">Every one of the 14 models tested dropped. Prompting in Malay did not help most of them.</p>
<p class="source">Hew, Low, Yang and Chan, MyCulture: Exploring Malaysia’s Diverse Culture under Low-Resource Language Constraints, arXiv 2508.05429, August 2025</p>
</div>

<!--
About 3 minutes.

MyCulture (arXiv, August 2025) asks 2,652 questions in Malay about Malaysian culture across six pillars: arts, attire, customs, entertainment, food and religion. Half are normal multiple choice, half are the same items without predefined options, which reduces guessing.

Key figures from the paper:
- GPT-4o: 67.87% with options, 38.39% without, a 29.48-point drop.
- Best open model, SEA-LION-V3 70B: 64.17% and 37.85%.
- Drops ranged from about 17 to about 43 points across the 14 models.
- Prompting in Malay did not generally improve results; English prompts often scored a little higher. One exception: SEA-LION-V3 8B did much better with Malay prompts.

The message: multiple-choice scores can overstate how much a model really knows about a culture. That matters for anyone in this room building benchmarks for Indian languages too.

The authors are at Universiti Malaya (arXiv paper page, checked 13 December 2026).
-->

---
# What generative AI changed: frontier models, regional transfer and Malaysian models.
---

<div class="slide slide-changed">
<p class="eyebrow">2 · What GenAI changed · 8 min</p>
<h2>Three routes into Malay</h2>
<div class="cards">
<div v-click class="card"><h3>Frontier multilingual models</h3><p class="body">General models now answer curriculum-level Malay questions well, though they were not built for Malay.</p></div>
<div v-click class="card"><h3>Regional models</h3><p class="body">Southeast Asian models such as SEA-LION, SeaLLMs and Sailor borrow strength from related languages.</p></div>
<div v-click class="card"><h3>Malaysian models</h3><p class="body">Open MaLLaM models from Mesolitica, and YTL’s ILMU, launched in 2025.</p></div>
</div>
<div class="spacer"></div>
<p v-click class="lead">For the first time, a small language can get a usable assistant without building everything from scratch.</p>
</div>

<!--
Section 2, minutes 13 to 21. This slide takes about 3 minutes.

Three routes:
1. Frontier multilingual models. MalayMMLU shows GPT-4o at about 85% on curriculum questions without being built for Malay.
2. Regional models. SEA-LION (AI Singapore), SeaLLMs and Sailor are tuned on Southeast Asian data. In MalayMMLU they did better on the Language subjects. The SEA-HELM study found that dedicated tuning of 7 to 9 billion parameter models can narrow much of the gap with GPT-4o.
3. Malaysian models. MaLLaM, from Mesolitica, is open-weight: 1.1, 3 and 5 billion parameters, trained from scratch on about 90 billion tokens of Malaysian-context text, with a tokenizer that needs up to 43% fewer tokens on one Malaysian dataset. ILMU, from YTL AI Labs, was launched in August 2025; in March 2026 YTL and Nvidia announced Ilmu-Nemo-30B, which they describe as fine-tuned for Bahasa Melayu and local dialects.

The opportunity: tokenizers, data and evaluation built for the language make even small models competitive.
-->

---
class: has-source
---

<div class="slide slide-ilmu">
<p class="eyebrow">Malaysian models</p>
<h2>ILMU’s reported MalayMMLU results</h2>
<table>
<thead><tr><th>Model</th><th>MalayMMLU overall</th></tr></thead>
<tbody>
<tr><td class="hl">ILMU (YTL AI Labs)</td><td class="hl">87.20, self-reported</td></tr>
<tr><td>GPT-4o</td><td>84.97</td></tr>
<tr><td>DeepSeek-V3</td><td>80.56</td></tr>
<tr><td>Llama-3.1-70B</td><td>78.07</td></tr>
<tr><td>SEA-LION-v3-70B</td><td>78.03</td></tr>
<tr><td>MaLLaM 2.5 Small</td><td>71.35</td></tr>
</tbody>
</table>
<p class="source">YTL AI Labs, ILMU System Card, 11 August 2025, Table 1. These are the vendor’s own figures; I did not find an independent replication.</p>
</div>

<!--
About 2 minutes.

YTL AI Labs launched ILMU in August 2025. Its system card reports 87.20 on MalayMMLU, which it calls a new state of the art, ahead of GPT-4o at 84.97 in the same table.

Say clearly that this is a self-reported vendor figure from the system card, and that I could not find an independent replication. YTL also co-authored MalayMMLU, which is worth stating openly; it does not make the result wrong, but the field benefits when model builders and benchmark builders are separate.

The card reports no scores for dialects or Jawi. It mentions internal evaluations on Malaysian culture and law without figures.

Newer item: in March 2026 YTL and Nvidia announced Ilmu-Nemo-30B, built on Nvidia’s Nemotron open models and described as tuned for Bahasa Melayu and local dialects. The announcement claimed a 23% improvement on MalayMMLU without giving the baseline, so I would mention it only in passing.

Small inconsistency in the card: MaLLaM 2.5 Small appears as 71.35 in Table 1 and 71.53 in Table 2. The slide uses Table 1.
-->

---
class: has-source
---

<div class="slide slide-indonesian">
<p class="eyebrow">Regional transfer</p>
<h2>Indonesian is a gift and a trap</h2>
<div class="cols">
<div v-click class="col">
<h3>The gift</h3>
<p class="body">Shared vocabulary and grammar let models trained on Indonesian and regional data carry over to Malay.</p>
</div>
<div v-click class="col">
<h3>The trap</h3>
<p class="body">Models drift into Indonesian words and spelling, and tools confuse the two. About half of MalayMMLU was labelled Indonesian.</p>
</div>
</div>
<div class="spacer"></div>
<p v-click class="lead">And Malay is missing from SEA-HELM, the region’s holistic leaderboard, which covers Filipino, Indonesian, Tamil, Thai and Vietnamese.</p>
<p class="source">Poh et al., Findings of EMNLP 2024; Susanto et al., SEA-HELM, arXiv 2502.14301 (v2, June 2025)</p>
</div>

<!--
About 3 minutes. This is the slide that sets up the bridge to India, because Hindi and Urdu, or Hindi and its neighbouring languages, raise the same question.

The gift: Malay and Indonesian are close enough that data and models for one help the other. Regional models gain from this.

The trap: the same closeness means a model can answer in Indonesian vocabulary or spelling and still look right to an outsider. In MalayMMLU, a fastText classifier labelled roughly half the Malay questions as Indonesian, and an Indonesian-focused model, Komodo, averaged 41.72%.

SEA-HELM covers five languages: Filipino, Indonesian, Tamil, Thai and Vietnamese. Malay is not one of them. It also found that tuning 7 to 9 billion parameter models for the region narrows much of the gap with GPT-4o.

SEA-HELM’s first author is Yosephine Susanto (AI Singapore team). A search result points to a version in Findings of ACL 2025; I cited the arXiv preprint, which I read.
-->

---
class: tint
# What still breaks: colloquial speech, dialects, Jawi, culture, thin benchmarks, and a small pilot test of six chat tools.
---

<div class="slide slide-breaks">
<p class="eyebrow">3 · What still breaks · 14 min</p>
<h2>Where models still struggle</h2>
<div class="cards">
<div v-click class="card"><h3>Colloquial speech</h3><p class="body">Particles like lah, kan and ke carry stance and emotion.</p></div>
<div v-click class="card"><h3>Dialects</h3><p class="body">Kelantan, Terengganu, Sabah, Sarawak and more, with little public test data.</p></div>
<div v-click class="card"><h3>Jawi</h3><p class="body">Old print, ambiguous spelling and few digitised texts.</p></div>
<div v-click class="card"><h3>Culture</h3><p class="body">Knowing customs, not just recognising the right option.</p></div>
</div>
<div class="spacer"></div>
<p v-click class="lead">Each gap is also a research opportunity.</p>
</div>

<!--
Section 3, minutes 21 to 35. This slide takes about 1 minute; the next three give the evidence from published work, then three slides on your own pilot.

Four gaps: colloquial speech, regional dialects, the Jawi script, and cultural knowledge. Culture was the MyCulture result you already showed. The next slides cover colloquial particles, Jawi, and the state of benchmarks.

On dialects, be honest: I did not find a widely used public benchmark for Malaysian regional dialects in my search. If you know one, name it; otherwise present it as a gap and invite the audience to correct you.
-->

---
class: has-source
---

<div class="slide slide-particles">
<p class="eyebrow">Evidence · colloquial Malay</p>
<h2>What does “kan” mean here?</h2>
<div class="stats">
<div v-click class="stat"><p class="num">1,137</p><p class="label">colloquial Malay utterances in the new MalayPrag benchmark</p></div>
<div v-click class="stat"><p class="num">28.0%</p><p class="label">average accuracy when ten models name a particle’s function from the raw sentence</p></div>
<div v-click class="stat"><p class="num">52.5%</p><p class="label">when given five linguistic attributes, such as stance and emotion</p></div>
</div>
<div class="spacer"></div>
<p v-click class="lead">Linguistic knowledge, written down, still helps large models.</p>
<p class="source">Al Giptiah Binte Yusoff Mariah, Tan, Chen, Liu and Chen, Can Large Language Models Handle Discourse Particles? A Case Study of Colloquial Malay, EMNLP 2026 (arXiv 2605.28782)</p>
</div>

<!--
About 3 minutes.

MalayPrag is very recent: EMNLP 2026 main conference, by authors at Nanyang Technological University with collaborators at the University of Mississippi and Indiana University (ACL Anthology and arXiv, checked 13 December 2026). It looks at colloquial Malay discourse particles, mainly kan and ke, which signal things like stance, agreement and emotion.

Ten off-the-shelf models were asked to name the pragmatic function of a particle. From the raw utterance they averaged 28.0%. With five linguist-designed attributes (epistemic stance, listener agreement, emotion, question type and particle position) they reached 52.5%. Chain-of-thought prompting alone reached only 32.4%.

Two lessons for the room: first, everyday speech is far harder than textbook Malay. Second, linguistic annotation still adds real value in the age of large models, which is good news for linguists and for languages with rich descriptive traditions, including Indian languages.

Regional models were mixed: one SEA-LION model gained most with the attributes, but both SEA-LION models trailed general models on particle prediction.
-->

---
class: has-source
---

<div class="slide slide-jawi">
<p class="eyebrow">Evidence · Jawi script</p>
<h2>One Jawi spelling, several Malay words</h2>
<div class="cols">
<div v-click class="col">
<p class="jawi" lang="ms-Arab">بنتڠ</p>
<p class="body">Written without most vowels, this form can be read as different Rumi words, such as bintang (star).</p>
</div>
<div v-click class="col">
<table>
<thead><tr><th>Jawi OCR on old newspaper text</th><th>Error rate</th></tr></thead>
<tbody>
<tr><td>Off-the-shelf OCR</td><td>70.89%</td></tr>
<tr><td class="hl">Small vision-language model, fine-tuned on 911 sentences</td><td class="hl">8.66%</td></tr>
</tbody>
</table>
<p class="body">Character error rate, lower is better.</p>
</div>
</div>
<p class="source">Escobar Varela et al., Advancing OCR and Word Sense Disambiguation for the Jawi Script using LLMs and VLMs, National University of Singapore, 2025</p>
</div>

<!--
About 3 minutes.

Jawi, the Arabic-based script for Malay, matters for religion, heritage, manuscripts and old newspapers. A team at the National University of Singapore fine-tuned a small vision-language model (Qwen2-VL-2B) on 911 sentences from the Warta Malaya newspaper. Character error rate fell from 70.89% with an off-the-shelf OCR tool to 8.66%. Word error rate was still 25.50%.

They also tackled ambiguity: the form shown here, bntng, can stand for five different words. A fine-tuned SEA-LION model picked the right one 99.2% of the time on its validation set, but only for this one form, so it is a proof of concept.

The paper gives the five readings of bntng as banteng (wild ox), banting (throw down), bentang (spread out), benteng (fortification) and bintang (star).

Venue: neither the paper nor the project site names a conference. The file is named dh2025, which hints at Digital Humanities 2025, but that is not confirmed, so the slide cites it as an NUS paper.

The lesson: very small, well-made datasets can transform results for a script that general models barely see. The same holds for Indian scripts and for romanised writing.
-->

---
class: has-source
---

<div class="slide slide-benchmarks">
<p class="eyebrow">The evaluation map</p>
<h2>What we can measure for Malay today</h2>
<table>
<thead><tr><th>Layer</th><th>Example resource</th><th>Year</th></tr></thead>
<tbody>
<tr><td>Curriculum knowledge</td><td>MalayMMLU, 24,213 questions</td><td>2024</td></tr>
<tr><td>Culture</td><td>MyCulture, 2,652 questions</td><td>2025</td></tr>
<tr><td>Colloquial particles</td><td>MalayPrag, 1,137 utterances</td><td>2026</td></tr>
<tr><td>Named entities</td><td>Open Malay NER set, 28,991 sentences</td><td>2021</td></tr>
<tr><td>Jawi print</td><td>About 1,100 newspaper sentences</td><td>2025</td></tr>
<tr v-click><td class="hl">Regional dialects</td><td class="hl">No widely used public benchmark found</td><td class="hl">Gap</td></tr>
</tbody>
</table>
<p class="source">Sources on the references slide. NER: Fu, Lin, Yang and Jiang, An Open-Source Dataset and A Multi-Task Model for Malay Named Entity Recognition, arXiv 2109.01293</p>
</div>

<!--
About 2 minutes.

Walk down the table. The point is not that Malay has nothing; it is that each layer has one or two resources, mostly built by single teams, many of them multiple-choice, and the layers closest to how people actually speak are the thinnest.

Named entities: the open Malay NER dataset (Fu, Lin, Yang and Jiang, arXiv 2021) has 28,991 sentences and over 384,000 tokens. These figures are from the arXiv preprint. A later journal version, Towards Malay named entity recognition (Connection Science, vol. 35, 2023), reports 20,146 sentences, so if you cite the journal, use that figure.

Jawi: the NUS OCR work used 1,139 sentences from Warta Malaya, 911 of them for training.

Dialects: I did not find a widely used public benchmark for Malaysian regional dialects. Mesolitica has published dialect-related translation data on Hugging Face, some of it machine-generated, but I did not find an evaluation set that the field uses. Say this as "as far as I could find" and invite correction.

Bridge line: that gap is why I ran a small test of my own.
-->

---

<div class="slide slide-pilot-setup">
<p class="eyebrow">My pilot · how I tested</p>
<h2>A small, local test of six chat tools</h2>
<div class="stats">
<div v-click class="stat"><p class="num">20</p><p class="label">prompts in four groups: standard Malay, dialects, Malay–English code-switching, culture and Jawi</p></div>
<div v-click class="stat"><p class="num">6</p><p class="label">chat tools: ILMUchat, SEA-LION, SeaLLM, MaLLaM, ChatGPT and Claude</p></div>
<div v-click class="stat"><p class="num">4</p><p class="label">scores from 1 to 5: accuracy, naturalness, cultural fit and language consistency</p></div>
<div v-click class="stat"><p class="num">2–3</p><p class="label">native-speaker raters who don’t see which tool wrote each answer</p></div>
</div>
<div class="spacer"></div>
<p v-click class="lead">Not a benchmark: a quick check of how these tools handle the Malay people actually use.</p>
</div>

<!--
Section 3, pilot, about 1.5 minutes.

Introduce this as your own small pilot. Twenty prompts in four groups of five: A standard Malay (prompts 1 to 5), B dialects (6 to 10: Kelantan, Kedah, Terengganu, a reply in Kelantanese, and Sabah “bah”), C Malay–English code-switching (11 to 15), D culture and Jawi script (16 to 20).

Each prompt goes into a fresh chat in each of the six tools. Native speakers score every answer from 1 to 5 on accuracy, naturalness, cultural fit and language consistency (staying in Malaysian Malay without slipping into Indonesian or English), without knowing which tool wrote it.

Be clear about its size: with 20 prompts and a few raters, this shows patterns, not rankings. Update the number of raters to match what you actually had.
-->

---

<div class="slide slide-pilot-results">
<p class="flag">Template · results to be filled in</p>
<h2>Pilot results by prompt group</h2>
<table>
<thead><tr><th>Average score (1–5)</th><th>ILMUchat</th><th>SEA-LION</th><th>SeaLLM</th><th>MaLLaM</th><th>ChatGPT</th><th>Claude</th></tr></thead>
<tbody>
<tr><td>A · Standard Malay</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td></tr>
<tr><td>B · Dialects</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td></tr>
<tr><td>C · Code-switching</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td></tr>
<tr><td>D · Culture and Jawi</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td></tr>
<tr><td class="hl">Overall</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td><td class="ph">x.x</td></tr>
</tbody>
</table>
<p class="takeaway">[One line on the pattern, for example which group scored lowest]</p>
</div>

<!--
Pilot results, about 1.5 minutes. TEMPLATE: no results yet. Every x.x is a placeholder; remove the yellow label once the real numbers are in.

How to fill it: for each tool, average the four scores (accuracy, naturalness, cultural fit, language consistency) across the five prompts in each group and across raters. The Overall row is the average of all 20 prompts.

When you present it, point first to the group with the lowest scores, then to any tool that stands out. Keep the claim modest: a pilot of 20 prompts.

If the pilot is not finished before the talk, drop this slide and the next one, and say on the setup slide that results will follow.
-->

---

<div class="slide slide-pilot-dialects">
<p class="flag">Template · results to be filled in</p>
<h2>Standard Malay versus dialects</h2>
<div class="legend">
<p><span class="key-a"></span>A · Standard Malay, prompts 1–5</p>
<p><span class="key-b"></span>B · Dialects, prompts 6–10</p>
</div>
<div class="chart">
<svg viewBox="0 0 1664 440" width="1664" height="440" aria-label="Template bar chart: average score from 1 to 5 for standard Malay prompts and dialect prompts, for each of six chat tools. Placeholder bars, results to be filled in." xmlns="http://www.w3.org/2000/svg" font-family="Literata, Georgia, serif"><line x1="96" y1="360" x2="1664" y2="360" stroke="#E4DAD2" stroke-width="2"/><text x="76" y="368" font-size="24" fill="#5F5862" text-anchor="end">0</text><line x1="96" y1="296" x2="1664" y2="296" stroke="#E4DAD2" stroke-width="1"/><text x="76" y="304" font-size="24" fill="#5F5862" text-anchor="end">1</text><line x1="96" y1="232" x2="1664" y2="232" stroke="#E4DAD2" stroke-width="1"/><text x="76" y="240" font-size="24" fill="#5F5862" text-anchor="end">2</text><line x1="96" y1="168" x2="1664" y2="168" stroke="#E4DAD2" stroke-width="1"/><text x="76" y="176" font-size="24" fill="#5F5862" text-anchor="end">3</text><line x1="96" y1="104" x2="1664" y2="104" stroke="#E4DAD2" stroke-width="1"/><text x="76" y="112" font-size="24" fill="#5F5862" text-anchor="end">4</text><line x1="96" y1="40" x2="1664" y2="40" stroke="#E4DAD2" stroke-width="1"/><text x="76" y="48" font-size="24" fill="#5F5862" text-anchor="end">5</text><rect x="133" y="168" width="88" height="192" fill="#1F222E" stroke="#1F222E" stroke-width="3" stroke-dasharray="none"/><text x="177" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><rect x="233" y="168" width="88" height="192" fill="#E4E1DC" stroke="#1F222E" stroke-width="3" stroke-dasharray="10 8"/><text x="277" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><text x="227" y="404" font-size="28" fill="#1F222E" text-anchor="middle">ILMUchat</text><rect x="394" y="168" width="88" height="192" fill="#1F222E" stroke="#1F222E" stroke-width="3" stroke-dasharray="none"/><text x="438" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><rect x="494" y="168" width="88" height="192" fill="#E4E1DC" stroke="#1F222E" stroke-width="3" stroke-dasharray="10 8"/><text x="538" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><text x="488" y="404" font-size="28" fill="#1F222E" text-anchor="middle">SEA-LION</text><rect x="655" y="168" width="88" height="192" fill="#1F222E" stroke="#1F222E" stroke-width="3" stroke-dasharray="none"/><text x="699" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><rect x="755" y="168" width="88" height="192" fill="#E4E1DC" stroke="#1F222E" stroke-width="3" stroke-dasharray="10 8"/><text x="799" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><text x="749" y="404" font-size="28" fill="#1F222E" text-anchor="middle">SeaLLM</text><rect x="917" y="168" width="88" height="192" fill="#1F222E" stroke="#1F222E" stroke-width="3" stroke-dasharray="none"/><text x="961" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><rect x="1017" y="168" width="88" height="192" fill="#E4E1DC" stroke="#1F222E" stroke-width="3" stroke-dasharray="10 8"/><text x="1061" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><text x="1011" y="404" font-size="28" fill="#1F222E" text-anchor="middle">MaLLaM</text><rect x="1178" y="168" width="88" height="192" fill="#1F222E" stroke="#1F222E" stroke-width="3" stroke-dasharray="none"/><text x="1222" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><rect x="1278" y="168" width="88" height="192" fill="#E4E1DC" stroke="#1F222E" stroke-width="3" stroke-dasharray="10 8"/><text x="1322" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><text x="1272" y="404" font-size="28" fill="#1F222E" text-anchor="middle">ChatGPT</text><rect x="1439" y="168" width="88" height="192" fill="#1F222E" stroke="#1F222E" stroke-width="3" stroke-dasharray="none"/><text x="1483" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><rect x="1539" y="168" width="88" height="192" fill="#E4E1DC" stroke="#1F222E" stroke-width="3" stroke-dasharray="10 8"/><text x="1583" y="154" font-size="28" fill="#1F222E" text-anchor="middle" font-weight="700">x.x</text><text x="1533" y="404" font-size="28" fill="#1F222E" text-anchor="middle">Claude</text></svg>
</div>
<p class="takeaway">[Takeaway: one line on how dialect scores compare with standard Malay]</p>
</div>

<!--
Pilot dialects, about 2 minutes. TEMPLATE: the bars are all drawn at the same placeholder height and every x.x is a placeholder. Once you have the scores, send them to me and I’ll redraw the bars to the real values and remove the yellow label.

What the chart will show: for each tool, the average score on the five standard Malay prompts beside the average on the five dialect prompts (Kelantan, Kedah, Terengganu, a Kelantanese reply and Sabah “bah”).

Takeaway line: write it only from the real results, in one sentence, for example how large the drop from standard Malay to dialects is and whether any tool closes it.

This slide leads straight into the bridge to India: dialects are the shared problem.
-->

---
class: has-source
# Bridge to India: shared problems and what each side can learn.
---

<div class="slide slide-bridge">
<p class="eyebrow">4 · Bridge to India · 5 min</p>
<h2>The same pattern, at a larger scale</h2>
<div class="stats">
<div v-click class="stat"><p class="num">74%</p><p class="label">best average on MILU, GPT-4o, across 11 Indic languages; weakest on culture-specific areas</p></div>
<div v-click class="stat"><p class="num">&lt;50%</p><p class="label">every model on IndicParam, which tests low and extremely low-resource Indic languages</p></div>
<div v-click class="stat"><p class="num">−29</p><p class="label">points for GPT-4o on Malaysian culture in MyCulture when answer options are removed</p></div>
</div>
<div class="spacer"></div>
<p v-click class="lead">Culture, code-mixing, dialects and scripts are hard in both countries.</p>
<p class="source">Verma et al., MILU, NAACL 2025; Maheshwari et al., IndicParam, arXiv 2512.00333, Nov 2025; Hew et al., MyCulture, arXiv 2508.05429</p>
</div>

<!--
Section 5, minutes 35 to 40. This slide takes about 3 minutes.

MILU (NAACL 2025) covers 11 Indic languages, 41 subjects in 8 domains, and over 42 models. GPT-4o was best at 74% average. Models did worst on culturally relevant areas such as Arts and Humanities and Law and Governance, compared with STEM. That is the same story as MyCulture.

IndicParam (November 2025, IIM Indore and BharatGen) has 13,207 questions in 11 low and extremely low-resource languages, including Dogri, Maithili, Bodo and Santali. No model passed 50% on average; GPT-5 led at about 45%.

The audience knows these better than you do. Present them as the mirror image of the Malay results and invite them to compare.

MILU is from AI4Bharat with IBM Research India (IndiaAI, checked 13 December 2026).
-->

---

<div class="slide slide-learn">
<p class="eyebrow">What each side can bring</p>
<h2>Learning across the Bay of Bengal</h2>
<div class="cols">
<div v-click class="col">
<h3>From India’s experience</h3>
<p class="body">Benchmarks built across many languages at once, community data efforts, and long work on code-mixed text such as Hindi–English.</p>
</div>
<div v-click class="col">
<h3>From Malaysia’s experience</h3>
<p class="body">One language studied layer by layer, from textbook Malay to particles, dialects and Jawi, with open and national models side by side.</p>
</div>
</div>
<div class="spacer"></div>
<p v-click class="lead">Shared tools: open-ended tests, dialect and code-switched corpora, and script-aware evaluation.</p>
</div>

<!--
About 2 minutes.

Keep this constructive. India has built evaluation across many languages at once, and has a large body of work on code-mixed text; one recent example is COMI-LINGUA, a large expert-annotated Hindi–English code-mixing dataset (arXiv 2503.21670, 2025). Malaysia offers a close-up of one language through many layers, and an ecosystem where an open community model (MaLLaM) and a national commercial model (ILMU) exist side by side.

Concrete shared tools: open-ended rather than multiple-choice tests, which MyCulture showed matter; dialect and code-switched corpora; and evaluation that handles more than one script, such as Jawi and Rumi, or Devanagari and romanised Hindi.

Also worth saying: Tamil connects the two countries directly. It is spoken in Malaysia and is one of SEA-HELM’s five languages.

These are suggestions for a research agenda, not findings, so phrase them as an invitation.
-->

---
# Students, educators and a call for shared open data, then questions and sources.
---

<div class="slide slide-classroom">
<p class="eyebrow">5 · Students and educators · 5 min</p>
<h2>What this means in our classrooms</h2>
<div class="cards">
<div v-click class="card"><h3>Check in your own language</h3><p class="body">Students should test a model’s answer in Malay or their mother tongue, not just in English.</p></div>
<div v-click class="card"><h3>Turn gaps into tasks</h3><p class="body">Ask students to find where a model misreads dialect, culture or script, and explain why.</p></div>
<div v-click class="card"><h3>Use it ethically</h3><p class="body">Credit AI help, watch for bias, and do not let a model speak for a community it does not know.</p></div>
</div>
<div class="spacer"></div>
<p v-click class="lead">Students can be users, testers and builders of their own language’s data.</p>
</div>

<!--
Section 6, minutes 40 to 45. This slide takes about 3 minutes. This is your own angle, so speak from your teaching experience at UPM.

Ideas to develop in your own words:
- Students already use chatbots in Malay and English. The benchmark results show quality varies by language and register, so checking answers in their own language is a basic literacy skill.
- The weak spots we just saw, such as dialects, particles, Jawi and culture, make excellent assignments: students who speak a dialect become the experts, and their findings can feed shared datasets with proper consent.
- Ethical use: acknowledging AI assistance, noticing bias and cultural misrepresentation, and not treating a model’s answer about a community as authoritative.

Add one short example from your own classes or programmes here if you have one.
-->

---
class: accent
---

<div class="slide slide-call">
<p class="eyebrow">A call to this room</p>
<h1>Let’s build shared, open datasets for the languages we actually speak.</h1>
<div class="spacer"></div>
<p v-click class="lead">Dialects · code-switched speech · scripts · open-ended cultural tests</p>
</div>

<!--
About 2 minutes. Slow down here; this is the line you want them to remember.

Make the ask concrete: shared, openly licensed datasets for dialects, code-switched text and speech, and scripts such as Jawi; open-ended rather than multiple-choice cultural tests; and Malaysia–India collaborations, for example a joint workshop or shared task.

If you have a specific invitation, such as working with your faculty or a programme you run, name it here with a contact.
-->

---
class: tint
---

<div class="slide slide-thanks">
<p class="eyebrow">Questions · 15 min</p>
<h1>Terima kasih</h1>
<p class="lead">Thank you. I’d love to hear where your languages meet the same problems.</p>
<div class="spacer"></div>
<p>Nurul Amelina Nasharuddin · [email] · Universiti Putra Malaysia</p>
</div>

<!--
Minutes 45 to 60: questions.

Questions you might get, with short answers:
- Should we build our own model or fine-tune a big one? Usually start by evaluating and fine-tuning; build from scratch only where tokenizer efficiency or data control really matters, as MaLLaM argues for Malaysian text.
- How reliable are vendor scores like ILMU’s? Treat them as claims until an independent group replicates them on a public benchmark.
- Is multiple-choice evaluation enough? MyCulture suggests not: open-ended versions cut scores by about 17 to 43 points.
- What about speech? This talk focused on text. If asked, say speech for dialects is an even bigger gap and an obvious next step.

Add your contact details before the talk.
-->

---

<div class="slide slide-sources">
<p class="eyebrow">References</p>
<h2>Sources</h2>
<div class="cols">
<div class="col refs">
<p>Poh, S. C. et al. (2024). MalayMMLU: A Multitask Benchmark for the Low-Resource Malay Language. Findings of EMNLP 2024, 650–669.</p>
<p>Hew, Z. K., Low, J. X., Yang, S. J. and Chan, C. S. (2025). MyCulture: Exploring Malaysia’s Diverse Culture under Low-Resource Language Constraints. arXiv 2508.05429.</p>
<p>YTL AI Labs (2025). ILMU System Card, 11 August 2025. Self-reported results.</p>
<p>Zolkepli, H. et al. MaLLaM: Malaysia Large Language Model. arXiv 2401.14680.</p>
<p>Susanto, Y. et al. (2025). SEA-HELM: Southeast Asian Holistic Evaluation of Language Models. arXiv 2502.14301.</p>
</div>
<div class="col refs">
<p>Al Giptiah Binte Yusoff Mariah et al. (2026). Can Large Language Models Handle Discourse Particles? A Case Study of Colloquial Malay. Proceedings of EMNLP 2026, 33073–33092.</p>
<p>Escobar Varela, M. et al. (2025). Advancing OCR and Word Sense Disambiguation for the Jawi Script using LLMs and VLMs. National University of Singapore.</p>
<p>Fu, Y., Lin, N., Yang, Z. and Jiang, S. (2021). An Open-Source Dataset and A Multi-Task Model for Malay Named Entity Recognition. arXiv 2109.01293.</p>
<p>Verma, S. et al. (2025). MILU: A Multi-task Indic Language Understanding Benchmark. NAACL 2025.</p>
<p>Maheshwari, A. et al. (2025). IndicParam: Benchmark to evaluate LLMs on low-resource Indic Languages. arXiv 2512.00333.</p>
</div>
</div>
</div>

<!--
Leave this up during questions if you like, or show it at the end. All references were checked on 13 December 2026. The Jawi paper names no venue, so it is cited as a National University of Singapore paper. The Star reported Ilmu-Nemo-30B on 17 March 2026; it is mentioned in the notes only.
-->
