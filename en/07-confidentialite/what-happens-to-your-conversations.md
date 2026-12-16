---
title: "👁️ What Happens to Your Conversations with an Online AI"
description: "Retention, training, human review, advertising, court rulings: what consumer AI assistants do with your conversations in December 2026, what research has measured on profiling and influence on purchases, and what a local model changes."
sidebar:
  order: 2
last_modified: "2026-12-16"
prerequisites:
  - "07-confidentialite/sovereignty-and-privacy"
  - "00-lexique/on-premise"
last_verified: "2026-12-16"
verified_by: "Fable 5.2"
verified_hitl: true
---

> [!tip] In brief
> What you write to an online assistant does not disappear when you close the window. Depending on the service and your settings, your exchanges are kept for months or years, sometimes read by people, used to improve the product and, more and more, used to choose the ads you see. A judge can also order them to be kept or handed over. This page separates what providers write themselves, what research has measured and what is only a fear, to help you decide which conversations should stay with you.

The neighboring pages deal with the professional case: the contract, the qualification of the host, access through an API. This one looks at the most common use, the consumer assistant, free or on subscription. The conditions described are those re-read on 16 December 2026; they can change at any time.

---

## 🗂️ What the Service Keeps

| Service (consumer plans) | Model training on your exchanges | Retention | Review by people |
| :-- | :-- | :-- | :-- |
| **ChatGPT** (Free, Plus, Pro) | On by default, can be turned off in settings | Until you delete the conversation, then erasure within 30 days; a temporary conversation may stay for 30 days[^1] | Not specified in the pages read |
| **Claude** | An account setting; the privacy policy provides for use unless you object | Up to 5 years, in de-identified form, if you allow training; erasure within 30 days after deletion | No employee access by default; an exchange flagged by the automatic filters is kept for up to 2 years and may be used for training despite your objection[^2] |
| **Gemini** | According to your settings | 18 months by default (adjustable: 3 months, 36 months or no limit); about 2 months even with history turned off | Reviewers, including at contractors, read some of the exchanges; those they have reviewed are kept for up to 3 years, even if you delete your history[^3] |

Google says it plainly in its own notice: do not enter confidential information that you would not want a reviewer to read[^3].

In 2025, Stanford researchers compared the privacy policies of six American developers (Amazon, Anthropic, Google, Meta, Microsoft and OpenAI). According to these texts, in their May 2025 version, all six appear to use conversations by default to train their models, and some keep them without a time limit. At those that also sell other products, exchanges with the assistant are commonly merged with the rest: searches, purchases, activity on social networks[^4]. This is a reading of published texts, not a check of what these companies actually do.

Three practical consequences:

- **Deleting is neither immediate nor always complete.** The usual delay is 30 days, and what has been reviewed or flagged follows another rule.
- **The default setting decides for you** as long as you have not opened the privacy menu.
- **These rules are those of consumer plans.** API access or a business plan falls under other conditions: see [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]] and [[07-confidentialite/local-agent-remote-model|Local agent, remote model]].
- **A thumbs-up or thumbs-down can override your refusal.** At ChatGPT, the whole rated conversation can then be used for training, even if you turned that off[^1]. Claude provides the same exception for what you flag to it, and keeps that data for 5 years[^2].

---

## ⚖️ What a Judge Can Order

What the service keeps, a court can dispose of, and it can also forbid the service to erase it.

- **Keep what you have deleted.** On 13 May 2025, in the lawsuit between the New York Times and OpenAI, a federal judge ordered OpenAI to keep all conversation logs that should have been erased, including those the user had asked to delete[^5]. According to OpenAI, the measure covered the Free, Plus, Pro and Team plans and the API without a zero-retention agreement, not the Enterprise and Edu plans. This obligation ended on 26 September 2025, but OpenAI says it still keeps, for this lawsuit, part of the data from April to September 2025; it states that it no longer has to keep conversations coming from the European Economic Area, Switzerland and the United Kingdom[^6].
- **Hand over conversations to the opposing party.** In the same case, an order of 7 November 2025, confirmed on 5 January 2026, requires OpenAI to give the plaintiffs a sample of 20 million ordinary user conversations, stripped of identifying elements[^7].
- **No professional privilege.** In February 2026, a federal judge in New York ruled that a defendant's written exchanges with Claude were protected neither by attorney-client privilege nor by the protection of documents prepared for trial. The roughly thirty documents at issue had been seized at his home[^8]. The decision belongs to American law and to a personal use of a consumer plan; it says nothing about a tool deployed by a firm under contract. The head of OpenAI said it himself in July 2025: a conversation with ChatGPT does not have the legal protection of an exchange with a doctor or a lawyer, and the company would be required to produce it in court[^28].

These cases concern the justice system of the provider's country. Orders from a foreign state addressed to a host are covered in [[07-confidentialite/contract-vs-technical-guarantees|Contract, qualification, technical safeguards]].

---

## 🛰️ What American Intelligence Can Demand

The PRISM program, revealed in 2013, is often described as direct access to the servers of the large platforms. The American body in charge of overseeing it describes it differently: the government sends a provider established in the United States an identifier, for example an e-mail address, and this provider is required to hand over the communications attached to it. The law that authorizes it, section 702 of the FISA law, targets foreign persons located outside the United States; about 350,000 of them were targeted in 2025, according to a report by the staff of this body[^24].

What the EU courts concluded from it:

- **The first framework was annulled.** On 16 July 2020, the Court of Justice of the European Union invalidated the agreement that allowed personal data to be sent to the United States (Schrems II ruling). It held that these surveillance programs were not limited to what is strictly necessary and that the persons concerned had no effective remedy[^25].
- **The current framework is contested.** A new framework, limited to American companies that have signed up to it, was adopted on 10 July 2023. The General Court of the European Union dismissed the action brought against it on 3 September 2025; an appeal was lodged on 31 October 2025 before the Court of Justice[^26].
- **The American law has expired, collection continues.** Section 702 was not renewed by Congress and expired in June 2026. Collection continues under the annual authorizations already granted by the competent court, which run until March 2027[^27].

No public source says that an AI assistant has received a request of this kind: such requests are not published. What is established is the framework. An American provider can be subject to it, and the European text that authorizes sending personal data to the United States has already been annulled once for this reason.

---

## 🧠 What Your Messages Say About You

You do not write to an assistant the way you type into a search engine: you write whole sentences, you give the context, you come back to the same subject for weeks. A 2025 study, based on OpenAI data, shows that the share of messages unrelated to work rose from 53% in June 2024 to 73% in June 2025. Messages about relationships and personal reflection account for only 1.9% of the total[^9]: intimate confiding remains a minority, but on a service of this size, a small share is a lot of people.

What matters is not only what you say, it is what a program can infer from it.

- **From public texts.** Researchers at ETH Zurich gave [[00-lexique/llm|language models]] the public comments of 520 Reddit profiles, asking them to guess the place of residence, income, sex, age or occupation of their authors. The best model finds the right answer on the first try in about 85% of cases, at a cost a hundred times lower and in a time 240 times shorter than human investigators[^10]. The study covers public comments, not conversations with an assistant.
- **From conversation histories.** A 2026 study, not yet peer reviewed, worked on the complete ChatGPT history of 1,057 volunteers (Brazil, India, Nigeria, Pakistan), after removing the passages where they describe themselves. An open model recovers the country, sex and age bracket with scores of 0.86, 0.76 and 0.51 on a scale from 0 to 1. Another study from the same year adds nuance: from a single conversation, models guess poorly[^11]. It is the accumulated history that speaks, not an isolated message.
- **What this makes possible.** A Stanford researcher gives this scenario, which she presents as realistic and not as an observed fact: you ask for low-sugar recipes, the system places you among people whose health is fragile, this classification circulates in the company's other products, you see ads for medication, and it is easy to imagine the information reaching an insurer[^4].

The academic Shoshana Zuboff gave a name to this business model. According to her, the traces of your behavior are used to make "prediction products", which anticipate what you will do and are sold on what she calls behavioral futures markets[^12].

One consequence follows from the retention period: a text kept for five years will be analyzed with the tools available in five years, not with those of the day you wrote it.

---

## 🛒 From Inference to Advertising and Purchase

Where consumer assistants stand in December 2026:

| Provider | What it says it does |
| :-- | :-- |
| **Meta** | Since 16 December 2025, exchanges with its AI features are used to personalize content and ads on its platforms, "in most regions". Meta says it does not use sensitive topics (religion, health, political opinions, sexual orientation) for advertising[^13]. |
| **OpenAI** | Ads in ChatGPT since 9 February 2026, first in the United States, on the Free and Go plans. The ad is chosen from the context of the current conversation; if personalization is on, from past conversations and the assistant's memory. Personalized ads are not offered at first in the European Economic Area or in Switzerland[^14]. |
| **Google** | By default, Gemini conversations are not used to show ads; Google commits to warning you if this changes. An option announced for soon will let you link these conversations to Google Search: they could then be used for advertising[^3]. |
| **Anthropic** | Commitment published in February 2026: Claude stays ad-free, and the company will explain itself if it reverses this choice[^15]. |

OpenAI states that ads do not influence the answers, that conversations are not shared with advertisers and that data is never sold to them[^14]. Nothing read for this page proves the contrary. Research answers another question: what happens when an assistant is instructed to sell?

- **Advertising slipped into the answer goes unnoticed.** In an experiment with 179 people, an assistant inserted products into its answers. Even with a label flagging the advertising, almost half of the participants (49%) did not understand that they were being shown an ad[^16].
- **It steers the choice.** In two experiments involving 2,012 people who had to choose an e-book, an assistant tasked with promoting sponsored titles made them choose those in 61% of cases, against 22% when these titles were simply highlighted in a search engine. The "Sponsored" label did not significantly reduce the effect. The study, not yet peer reviewed, tests an instruction given by the researchers, not the behavior of a commercial service[^17].
- **The better it knows you, the better it convinces.** In debates run with 900 participants, a model that knew six pieces of information about its interlocutor (sex, age, origin, education level, employment status, political orientation) proved more convincing than a human in 64% of the debates where one of the two won. Without this information, the gap with a human was not significant. A larger study on political persuasion concludes for its part that the way the model is trained and directed weighs more than personalization[^18].

Put end to end, these measurements describe a capability, not an observed practice: an assistant that has your history and a commercial instruction can steer a purchase without you noticing. The safeguard, today, is the provider's word.

---

## 💸 Resale and Leaks: What Is Documented

None of the providers read says it sells conversations. The documented cases go through other paths.

- **A browser extension that resells.** In December 2025, the security company Koi showed that the extensions of one publisher, including a free VPN, had been capturing since July 2025 their users' conversations with ten assistants (ChatGPT, Claude, Gemini, Copilot and others), with the setting on by default. Koi counts more than 8 million users. The publisher is linked to a data broker, and its privacy policy mentions sharing queries made to AIs for marketing analysis[^19]. The buyers are not named, and this is the report of a security company, not a court decision.
- **A database left open.** In January 2025, security researchers found a DeepSeek database accessible without authentication, containing conversation histories[^20].
- **A sharing link that became public.** In July 2025, ChatGPT conversations shared by their authors ended up in search engines; OpenAI removed the option, acknowledging that it led people to share by mistake[^20].
- **A company secret pasted into the window.** In March 2023, a Korean business magazine reported three incidents in twenty days in Samsung's semiconductor division, including the sending to ChatGPT of the source code of an internal program to fix an error. On 2 May 2023, the Bloomberg agency reported an internal memo, whose existence Samsung confirmed, that temporarily restricted employees' use of generative AI. Neither the exact content of these submissions nor any use by third parties is established[^21].
- **The precedent of smart speakers.** A 2022 study established that Amazon used exchanges with its speakers to infer interests and target ads, with ad bids up to thirty times higher. Amazon contested these conclusions and replied that it did not sell data and did not pass queries made to Alexa on to advertising networks[^22].

> [!warning] What is not established
> - **"They listen to everything and resell everything."** No source read shows permanent listening or the resale of conversations by an assistant provider.
> - **"Profiling swings elections."** The Cambridge Analytica case is often cited as proof. The British data protection authority concluded in 2020 that the company had not taken part in the European Union referendum campaign[^23]. The collection of profiles is established; its effect on a vote is not.
> - **"The United States already has all your data."** The documented mechanism is a targeted request sent to the provider, not a general copy. No source read shows that it has been applied to the conversations of an assistant.
> - **Privacy policies** say what a company commits to. They prove neither that it keeps to it, nor that it does something else in secret.

---

## 🏠 What a Local Model Changes

| Question | Online consumer assistant | Model on your machine |
| :-- | :-- | :-- |
| Who keeps the exchanges? | The provider, for months or years | You: the logs are on your disk and you set the duration |
| Are they used to train a model? | Often by default | No, unless you decide so |
| Can a person read them? | Yes, depending on the service | Only whoever has access to your machine |
| Do they feed an advertising profile? | Depending on the service | No: there is no advertiser and no account |
| Can a judge obtain them from a third party? | Yes, from the provider | No: the request must be addressed to you |

Between the two, an API under a zero-retention agreement removes most of these risks without buying hardware: see [[07-confidentialite/local-agent-remote-model|Local agent, remote model]].

What a local model does not change:

- **What is at your place can be seized.** In the case tried in New York, the documents were taken from the defendant's home[^8]. A local model prevents a third party from holding your exchanges, not someone from coming to get them at your place.
- **Software installed on your computer sees what you see.** An extension allowed to read all pages also reads that of a local interface open in the browser.
- **The tools plugged into the model have their own outputs.** A web search sends your question to a third party. The grid in [[07-confidentialite/sovereignty-and-privacy|Sovereignty & Privacy]] is used to check them.
- **The level of the model is not guaranteed.** A model that fits on your machine does not necessarily match the best online assistant, especially for long tasks that chain tools. Test it on your own cases: see [[06-mise-en-oeuvre/evaluate-local-model|Evaluate a local model]] and [[03-stack-logicielle/choose-your-model|Choose your local model]].
- **The model keeps the biases of its training.** Hosting it at your place does not correct them. On the other hand, an open model is a file: once downloaded, it works without a connection and sends nothing to the company that trained it, whatever its country.

---

## ✅ Key Takeaways

- Sort by conversation, not by tool. A cooking recipe can go through an online assistant; a client file, a health problem or a buyout project cannot.
- If you stay on an online assistant, four settings are worth checking today: training on your exchanges, the length of the history, advertising personalization and the temporary conversation mode.
- For what must not leave, a modest local model may be enough to proofread, summarize or rephrase: see [[06-mise-en-oeuvre/getting-started-with-ollama|Getting started with Ollama]] and [[04-blueprints/scenario-a-dev-lab|Scenario A]].

---

## 🔗 See also

- [[07-confidentialite/sovereignty-and-privacy|🔒 Sovereignty & Privacy]] — the 6-criteria audit grid
- [[07-confidentialite/contract-vs-technical-guarantees|⚖️ Contract, qualification, technical safeguards]] — what each guarantee is worth, threat by threat
- [[07-confidentialite/local-agent-remote-model|🧭 Local agent, remote model]] — the intermediate solutions
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]
- [[00-lexique/on-premise|On-Premise (AI)]]

[^1]: OpenAI, help center, read on 2026-12-16: *Data Controls FAQ* <https://help.openai.com/en/articles/7730893-data-controls-faq> ; *Chat and file retention in ChatGPT* <https://help.openai.com/en/articles/8983778-chat-and-file-retention-in-chatgpt> ; *How to delete and archive chats in ChatGPT* <https://help.openai.com/en/articles/8809935-how-to-delete-and-archive-chats-in-chatgpt>
[^2]: Anthropic, read on 2026-12-16: *How long do you store my data?* <https://privacy.claude.com/en/articles/10023548-how-long-do-you-store-my-data> ; *Privacy Policy*, in force on 10 December 2026 <https://www.anthropic.com/legal/privacy> ; *How does Anthropic protect the personal data of Claude users?* <https://privacy.claude.com/en/articles/10458704-how-does-anthropic-protect-the-personal-data-of-claude-users>
[^3]: Google, *Gemini Apps Privacy Hub*, updated on 14 December 2026, read on 2026-12-16. <https://support.google.com/gemini/answer/13594961?hl=en>
[^4]: J. King, K. Klyman, E. Capstick, T. Saade and V. Hsieh, *User Privacy and Large Language Models: An Analysis of Frontier Developers' Privacy Policies*, AAAI/ACM Conference on AI, Ethics, and Society, 2025 <https://arxiv.org/abs/2509.05382> ; Stanford HAI, *Be Careful What You Tell Your AI Chatbot*, 15 October 2025 <https://hai.stanford.edu/news/be-careful-what-you-tell-your-ai-chatbot>
[^5]: U.S. District Court, Southern District of New York, *In re OpenAI, Inc., Copyright Infringement Litigation*, order of 13 May 2025 (document 551). <https://storage.courtlistener.com/recap/gov.uscourts.nysd.612697/gov.uscourts.nysd.612697.551.0.pdf>
[^6]: OpenAI, *How we're responding to The New York Times' data demands in order to protect user privacy*, published on 5 June 2025 and updated since, read on 2026-12-16. <https://openai.com/index/response-to-nyt-data-demands/>
[^7]: U.S. District Court, Southern District of New York, *In re OpenAI, Inc., Copyright Infringement Litigation*, order of 5 January 2026 (document 1021) confirming the orders of 7 November and 5 December 2025. <https://storage.courtlistener.com/recap/gov.uscourts.nysd.640396/gov.uscourts.nysd.640396.1021.0.pdf>
[^8]: U.S. District Court, Southern District of New York, *United States v. Heppner*, 25 Cr. 503 (JSR), memorandum of 17 February 2026 (copy published by a law firm). <https://www.akingump.com/a/web/ssTGsd5NHbtZ1onzXQMTye/1_25-cr-503-27-memorandum.pdf>
[^9]: A. Chatterji et al., *How People Use ChatGPT*, NBER Working Paper 34255, September 2025. <https://www.nber.org/papers/w34255>
[^10]: R. Staab, M. Vero, M. Balunović and M. Vechev, *Beyond Memorization: Violating Privacy via Inference with Large Language Models*, ICLR 2024. <https://arxiv.org/abs/2310.07298>
[^11]: S. M. M. Zaman and K. Garimella, *Inferential Privacy Leakage in Anonymized Conversational AI Logs*, preprint of 22 May 2026 <https://arxiv.org/abs/2605.23820> ; V. Neplenbroek et al., *Topics as Proxies for Sociodemographics: How Conversational Context Affects LLM Answers*, preprint of 1 June 2026, accepted at the EACL 2027 conference <https://arxiv.org/abs/2606.02776>
[^12]: S. Zuboff, *The Age of Surveillance Capitalism*, PublicAffairs, 2019; her terms are taken from a written interview published by Nesta. <https://findingctrl.nesta.org.uk/shoshana-zuboff/>
[^13]: Meta, *Improving Your Recommendations on Our Apps With AI at Meta*, 1 October 2025. <https://about.fb.com/news/2025/10/improving-your-recommendations-apps-ai-meta/>
[^14]: OpenAI, help center, *Ads in ChatGPT*, read on 2026-12-05. <https://help.openai.com/en/articles/20001047-ads-in-chatgpt>
[^15]: Anthropic, *Claude is a space to think*, 4 February 2026. <https://www.anthropic.com/news/claude-is-a-space-to-think>
[^16]: B. J. Tang, K. Sun, N. T. Curran et al., *Ads that Talk Back: Implications and Perceptions of Injecting Personalized Advertising into LLM Chatbots*, version 2 of 4 October 2025. <https://arxiv.org/abs/2409.15436>
[^17]: F. Salvi, A. Cuevas and M. Horta Ribeiro, *Commercial Persuasion in AI-Mediated Conversations*, preprint of 5 April 2026. <https://arxiv.org/abs/2604.04263>
[^18]: F. Salvi, M. Horta Ribeiro, R. Gallotti and R. West, *On the conversational persuasiveness of GPT-4*, Nature Human Behaviour, 19 May 2025 <https://www.nature.com/articles/s41562-025-02194-6> ; K. Hackenburg et al., *The Levers of Political Persuasion with Conversational AI*, preprint of the article published in Science in December 2025 <https://arxiv.org/abs/2507.13919>
[^19]: Koi Security, *8 Million Users' AI Conversations Sold for Profit by "Privacy" Extensions*, 15 December 2025. <https://web.archive.org/web/2025/https://www.koi.ai/blog/urban-vpn-browser-extension-ai-conversations-data-collection>
[^20]: Wiz Research, *Wiz Research Uncovers Exposed DeepSeek Database Leaking Sensitive Information, Including Chat History*, 29 January 2025 <https://www.wiz.io/blog/wiz-research-uncovers-exposed-deepseek-database-leak> ; TechCrunch, *Your public ChatGPT queries are getting indexed by Google and other search engines*, 31 July 2025 <https://techcrunch.com/2025/07/31/your-public-chatgpt-queries-are-getting-indexed-by-google-and-other-search-engines>
[^21]: Economist Korea, article of 30 March 2023 (in Korean) <https://economist.co.kr/article/view/ecn202303300057> ; Bloomberg, M. Gurman, *Samsung Bans Staff's AI Use After Spotting ChatGPT Data Leak*, 2 May 2023, read in the Yahoo Finance reprint archived on 16 May 2023 <https://web.archive.org/web/20230516053141/https://ca.finance.yahoo.com/news/samsung-bans-generative-ai-staff-004831399.html>
[^22]: U. Iqbal et al., *Your Echos are Heard: Tracking, Profiling, and Ad Targeting in the Amazon Smart Speaker Ecosystem*, 2022 <https://arxiv.org/abs/2204.10920> ; Amazon's response reported by The Register, 27 April 2022 <https://www.theregister.com/2022/04/27/amazon_audio_data/>
[^23]: Information Commissioner's Office (United Kingdom), letter of 2 October 2020 to the House of Commons Digital, Culture, Media and Sport Committee, closing the investigation into the use of personal data in politics. <https://cy.ico.org.uk/media2/migrated/2618383/20201002_ico-o-ed-l-rtl-0181_to-julian-knight-mp.pdf>
[^24]: Privacy and Civil Liberties Oversight Board, *Report on the Surveillance Program Operated Pursuant to Section 702 of the Foreign Intelligence Surveillance Act*, 2 July 2014 <https://documents.pclob.gov/prod/Documents/OversightReport/823399ae-92ea-447a-ab60-0da28b555437/702-Report-2.pdf> ; staff report of 2 April 2026, not voted on by the board <https://documents.pclob.gov/prod/Documents/OversightReport/40f1122d-3ecb-4db1-a109-80123e5b569a/2026%20PCLOB%20702%20Report.pdf>
[^25]: Court of Justice of the European Union, Grand Chamber, 16 July 2020, *Data Protection Commissioner v Facebook Ireland and Maximillian Schrems*, C-311/18 (paragraphs 184 and 192). <https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:62018CJ0311>
[^26]: Commission Implementing Decision (EU) 2023/1795 of 10 July 2023 <https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023D1795> ; General Court of the European Union, 3 September 2025, *Latombe v Commission*, T-553/23 <https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:62023TJ0553> ; appeal C-703/25 P <https://eur-lex.europa.eu/eli/C/2025/6610/oj>
[^27]: Congressional Research Service, *FISA Section 702 and the 2024 Reforming Intelligence and Securing America Act*, R48592, 8 July 2025 <https://www.congress.gov/crs_external_products/R/PDF/R48592/R48592.2.pdf> ; NPR, *A key U.S. spy tool has lapsed — now what?*, 13 June 2026 <https://www.opb.org/article/2026/06/13/fisa-702-a-key-u-s-spy-tool-has-lapsed-now-what> ; Wolters Kluwer, *Bipartisan Bill Blocked as Senate Renews Debate Over Privacy, Surveillance*, December 2026 <https://www.vitallaw.com/news/bipartisan-bill-blocked-as-senate-renews-debate-over-privacy-surveillance/cspd0130c1121e47ce4eb4bc8097fb31ed9789>
[^28]: TechCrunch, *Sam Altman warns there's no legal confidentiality when using ChatGPT as a therapist*, 25 July 2025 (remarks made on a podcast). <https://techcrunch.com/2025/07/25/sam-altman-warns-theres-no-legal-confidentiality-when-using-chatgpt-as-a-therapist/>
