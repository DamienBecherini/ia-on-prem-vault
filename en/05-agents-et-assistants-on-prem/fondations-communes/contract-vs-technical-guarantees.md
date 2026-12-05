---
title: "⚖️ Contract, Qualification, Technical Safeguards: What a Guarantee Is Worth"
description: "What a contract, a SecNumCloud qualification, a hardware enclave and a machine of your own really prevent, threat by threat, when a company entrusts sensitive data to a host and an AI."
sidebar:
  order: 4
last_modified: "2026-12-05"
prices_valid_as_of: "2026-12"
prerequisites:
  - "05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy"
  - "00-lexique/zero-data-retention"
---

> [!tip] In brief
> When a host says your data is protected, it can mean four very different things: it promises not to read it, no foreign state can force it to hand it over, a body checks how it works, or it is materially unable to read it. Only the last one really prevents anything. The other three make abuse rarer, riskier and more costly for the host, without making it impossible. This page helps choose the level that matches what you have to lose.

The page [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty & Privacy]] sorts deployments into three tiers. This one answers the question that comes right after: what is the guarantee of each tier worth, and against whom?

---

## 🧱 Four guarantees that are not equal

| Guarantee | What the host says | What makes it hold | Examples |
| :-- | :-- | :-- | :-- |
| **Contractual** | "We will not read your data, we will not keep it." | Its liability, if the abuse is discovered | [[00-lexique/zero-data-retention\|ZDR]] clause, GDPR data processing agreement |
| **Legal** | "No foreign state can compel us to hand it over." | The law that applies to the company and its shareholders | European company with no control from outside the European Union |
| **Supervised organizational** | "A third party checks our procedures." | Audits, and loss of the label in case of breach | SecNumCloud, HDS (health data hosting), ISO 27001 |
| **Technical** | "We cannot read it." | The hardware and the encryption | [[00-lexique/confidential-computing\|Confidential computing]], machine of your own |

The first three add up: a SecNumCloud qualification brings together a supervised contract, legal protection and audit control. None of the three removes from the host the material ability to read what runs on its machines.

---

## 🏛️ SecNumCloud: what the qualification contains

SecNumCloud is a standard from ANSSI, the French cybersecurity agency. The version in force is 3.2, dated 8 March 2022[^1]. Four points set its scope:

- **It covers a service, not a company.** A host qualified for one offer cannot claim it for its other offers[^1]. A GPU server or a language model sold "as a service" is covered only if it appears in the scope of the decision.
- **It lasts three years**, subject to compliance with the commitments made[^3].
- **It is checked every year** by a qualified auditor, on a sample of the infrastructure. It is the host that schedules this audit in its own audit program (requirement 18.2.1)[^1].
- **The customer can terminate without penalty** if the qualification is lost (requirement 19.1.g)[^1].

### What the standard requires

| Subject | Requirement | Ref. |
| :-- | :-- | :-- |
| Host's access to data for support | Only after the customer's explicit consent; actions logged like administration actions; access withdrawn at the end of the intervention. If the technician is outside the Union, they go through a secure gateway and are supervised in real time | 9.7.d |
| Staff | Background checks, reinforced for administrators able to act without leaving technical traces | 7.1 |
| Logs | Kept for at least six months; provided to the customer on request for what concerns them | 12.6 |
| Location | Data stored and processed in the European Union; administration and supervision from the Union. Customer support may however be provided from a country outside the Union, for a documented list of operations controlled from the Union | 19.2 |
| Use of data | The contract forbids the host from making use of the customer's data | 19.1.k |
| Encryption at rest | Prevents recovering data from a removed disk or a reassigned resource | 10.1 |

### Protection against non-European laws

This is the specific contribution of version 3.2 (chapter 19.6)[^1]:

- the head office, central administration and main establishment of the host are in a Member State of the European Union;
- entities headquartered outside the Union hold no more than **24% of the capital and voting rights each, nor more than 39% together**, and can neither hold a veto right nor appoint the majority of the executives;
- a non-European supplier or subcontractor, or one controlled by a non-European company, must not have the **technical ability** to obtain the data, including logs and administrator identities.

This is what allows an offer built on American technology operated by a French company to be qualified: ANSSI's decision for "Cloud de confiance S3NS" (Google technology, operated by a Thales subsidiary) attests « une protection vis-à-vis du droit extra-européen » (our translation: "protection against non-European law")[^3]. This protection rests on an organization verified by audit, not on technical proof.

### What the standard itself says it does not guarantee

Chapter 3.3.2 of the standard says so plainly[^1]:

> « […] ce référentiel repose sur un objectif de protection des données du commanditaire, mais n'apporte pas de garanties techniques fortes contre un accès du prestataire aux données traitées sur le système d'information du service, uniquement des engagements contractuels. Les commanditaires souhaitant assurer la protection, sur le plan technique, de leurs données contre un accès par le prestataire, devront par conséquent mettre en œuvre des moyens complémentaires de chiffrement, sous leur maîtrise, de leurs données. »
>
> (Our translation: "[…] this standard rests on an objective of protecting the client's data, but provides no strong technical guarantees against access by the provider to the data processed on the service's information system, only contractual commitments. Clients wishing to ensure the technical protection of their data against access by the provider must therefore implement complementary means of encryption, under their control, of their data.")

Three practical consequences:

- the required encryption protects against a stolen disk, not against the host, which manages the key;
- the standard imposes no [[00-lexique/confidential-computing|confidential computing]];
- it governs the infrastructure, not what an AI service does with requests (retention, reuse) if that service is not in the qualified perimeter.

### Qualified offers useful for AI

In the ANSSI catalog updated on 3 December 2026, fifteen providers have at least one qualified service[^2]. For renting infrastructure: OVHcloud (Bare Metal Pod, SNC Cloud Platform), Outscale, Cloud Temple, NumSpot, S3NS, Orange Business, Worldline, Free Pro, Cegedim, Ecritel and Magellan. Scaleway and Bleu do not appear there at this date.

No line of the catalog names a graphics card or a language model: ask the host for the text of its qualification decision and check that the service you are interested in is in it.

> [!warning] Prices and rates — validity
> Rates captured in **2026-12**. Cloud offer prices change frequently.
> Check the official pricing pages before building a business case.

Cloud Temple publishes a full price list, which gives an order of magnitude, excluding tax[^4]:

| Cloud Temple offer | Public price | Commitment |
| :-- | :-- | :-- |
| Language model as a service | €1.80 per million input tokens, €8.00 output | None |
| Dedicated server, 2 × NVIDIA L40S 48 GB | €3,147.60 per month | 12 months |
| Dedicated server, 2 × NVIDIA H100 80 GB | €6,141.60 per month | 24 months |

Cloud Temple presents its model service as hosted on its qualified infrastructure; the service itself does not appear by name in the ANSSI catalog[^2][^4].

The detailed list, offer by offer, is in [[05-agents-et-assistants-on-prem/fondations-communes/confidential-ai-offers|AI offers with enhanced confidentiality]].

---

## 🌍 The laws that compel a host to hand over data

The 2018 US Cloud Act obliges any provider subject to US law to hand over the data it holds "in its possession, custody, or control", whether located in the United States or elsewhere[^5]. Renting a server in Paris from an American company therefore does not change the law that applies.

On 10 June 2025, before a Senate commission of inquiry, the director of public and legal affairs of Microsoft France was asked whether he could guarantee, under oath, that the data entrusted to Microsoft through public procurement would never be transmitted on the order of the US government without the agreement of the French authorities. His answer: « Non, je ne peux pas le garantir, mais, encore une fois, cela ne s'est encore jamais produit. » (our translation: "No, I cannot guarantee it, but, once again, it has never happened yet.")[^6]

The figures published by Microsoft give the measure of the risk, in both directions. In the second half of 2025, 190 requests from judicial authorities worldwide targeted enterprise accounts; 45 led to content being handed over. Three of these customers were not American and their data was stored outside the United States, including one customer located in the European Union or in the European Free Trade Association[^7]. It is rare, and it is not zero. These figures do not count requests made under national security.

Two limits to keep in mind:

- **A contract does not bind a state.** No clause exempts a host from obeying the law it is subject to.
- **SecNumCloud only targets non-European law.** A regular requisition from a French judge applies to a qualified host as it does to you.

---

## 🕵️ "What if it reads without my knowing?"

The objection comes up often: if the theft of information cannot be proven, nothing says it was not used, at the moment that matters, by a competitor or in a stock market operation. It is well founded, and the standard confirms it: against access by the host, it offers only commitments.

What these commitments really change:

1. **Who can demand your data silently.** A European host not controlled from outside the Union cannot receive the foreign order that Microsoft's representative could not rule out.
2. **The number of people who can access it, and the trace they leave.** Prior consent, vetted administrators, logged actions: curiosity and negligence, which are the common cases, become rare and visible.
3. **The price of abuse for the host.** Loss of the qualification, termination without penalty, civil liability, criminal prosecution of individuals. The risk exists: a former Twitter employee was sentenced in December 2022 to 42 months in prison for passing account information to a foreign state in return for payment[^8].
4. **The proof you can show** to a customer, a public buyer or a regulator.

What they do not change:

- **The logs are produced by the one you want to control.** The standard itself defines high-privilege administrators as those who can act without technical traces, or alter them (requirement 7.1.b)[^1]. It answers with checks and commitments: a human answer to a technical blind spot.
- **A host can be hacked without knowing it.** The official US inquiry into the 2023 intrusion in Microsoft's online email concludes that it was preventable, and that Microsoft still did not know how the signing key had been stolen[^9].
- **The law will not always warn you.** The obligation to notify a leak within 72 hours applies only to personal data (GDPR, Article 33)[^10]. For a trade secret, an acquisition file or a pricing strategy, only a clause in your contract can require the host to warn you.

In other words, faced with deliberate exploitation by the host or one of its administrators, the contract and the qualification **deter, without preventing or proving**. For data whose exploitation would be serious, the only solid answer is not to entrust it in the clear to a third party.

---

## 🎯 Threat by threat

| Threat | Contract alone | SecNumCloud | Hardware enclave | Machine of your own |
| :-- | :-- | :-- | :-- | :-- |
| Curious or negligent administrator | Deters | **Reduces** (supervised and logged access) | **Prevents** access by software | Not applicable: the risk becomes internal |
| Order from a non-European state | No effect | **Strongly reduces** | Reduces: the host can only hand over what it can read | **Reduces**: the request would be addressed to you |
| French or European requisition | No effect | No effect | Limits what the host can hand over | You are served directly |
| Hacking of the host | Repairs after the fact | **Reduces** (hardening, audits) | Reduces for data being processed | All the defense rests on you |
| Deliberate exploitation by the host | Deters | Deters | **Strongly reduces**: blocks reading by software; not enough against targeted attacks (physical access, firmware) | **Prevents**: there is no host |
| Retention or reuse by the AI service | To be written into the contract | Not covered outside the perimeter | Reduces during processing | **Controlled**: local model and logs |

ANSSI published its position on confidential computing on 17 October 2025: it is not secure enough against a hostile administrator carrying out targeted, active attacks, and on its own it does not satisfy the requirements of chapter 19.6[^14]. The enclave and the qualification therefore complement each other; neither replaces the other. The limits of the hardware enclave are detailed in [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|Confidential inference]].

---

## 🏢 What a qualification is for, for a private company

- **Access certain markets.** The legal obligation targets the State, its operators and certain public interest groupings (see [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|Sovereignty & Privacy]]). A private company comes to it through its customers: public buyer, prime contractor, healthcare sector.
- **Rule out the risk of a foreign order.** This is the only one of the four contributions that an ordinary contract cannot give.
- **Demonstrate due diligence.** In case of an incident, having chosen an audited host carries weight with a customer or the CNIL. It does not transfer responsibility: the Paris Bar recalls that « l'avocat demeure responsable des données, y compris lorsqu'elles sont traitées par des prestataires tiers » (our translation: "the lawyer remains responsible for the data, including when it is processed by third-party providers"), and that encryption does not obstruct the legal disclosure obligations that weigh on a provider[^11].
- **Do not confuse with HDS.** The certification of health data hosts requires storage in the European Economic Area and transparency about the non-European laws to which the host is subject. It does not require escaping them: an HDS-certified host may be subject to the Cloud Act, provided it declares it[^12]. This declaration is public: the host must display it on a page of its website, and only an activity qualified SecNumCloud 3.2 may state there that there is no risk of access imposed by the law of a third country[^13].

---

## ✅ Takeaways

- A qualification is a good answer to three common risks: the foreign order, negligence, cascading subcontracting. It is not an answer to a host that wants to harm you.
- Ask the question per piece of data, not per tool: what happens if this document is read by a third party without your knowing? If the answer is "nothing serious", a contractual commitment is enough. If it is "we lose the contract", you need a technical guarantee.
- Technical guarantees exist without buying a compute server: see [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|Local agent, remote model]].

---

## 🔗 See also

- [[05-agents-et-assistants-on-prem/fondations-communes/sovereignty-and-privacy|🔒 Sovereignty & Privacy]] — the three deployment tiers and the audit grid
- [[05-agents-et-assistants-on-prem/fondations-communes/confidential-inference|🛡️ Confidential inference]] — the model in an enclave, European and other providers
- [[05-agents-et-assistants-on-prem/fondations-communes/local-agent-remote-model|🧭 Local agent, remote model]] — the intermediate solutions
- [[05-agents-et-assistants-on-prem/fondations-communes/confidential-ai-offers|📇 AI offers with enhanced confidentiality]] — who sells what, with the date of verification
- [[00-lexique/zero-data-retention|Zero Data Retention (ZDR)]]

[^1]: ANSSI, *Prestataires de services d'informatique en nuage (SecNumCloud) — référentiel d'exigences* (cloud computing service providers, requirements standard), version 3.2 of 8 March 2022 (chapters 3.2, 3.3.2, 7.1, 9.7, 10.1, 12.6, 18.2, 19.1, 19.2 and 19.6), read on 2026-12-04. <https://cyber.gouv.fr/sites/default/files/document/secnumcloud-referentiel-exigences-v3.2.pdf>
[^2]: ANSSI, *Catalogue des produits et services certifiés, qualifiés et agréés* (catalog of certified, qualified and approved products and services), December 2026 edition, updated 2026-12-03 (qualified cloud computing services). <https://messervices.cyber.gouv.fr/visas/catalogue-produits-services-profils-de-protection-sites-certifies-qualifies-agrees-anssi.pdf>
[^3]: ANSSI, qualification decision no. 2057/ANSSI/SDE/NP of 17 December 2025, *Cloud de confiance S3NS* (valid for three years, « protection vis-à-vis du droit extra-européen » — our translation: "protection against non-European law"). <https://messervices.cyber.gouv.fr/visas/2025_2057_np.pdf>
[^4]: Cloud Temple, *Our public rates* (prices excluding tax), recorded on 2026-12-04. <https://www.cloud-temple.com/en/our-public-rates/>
[^5]: United States, 18 U.S.C. § 2713, added by the *CLOUD Act* (Pub. L. 115-141, 23 March 2018). <https://www.govinfo.gov/link/uscode/18/2713>
[^6]: Sénat (French Senate), commission of inquiry into the actual costs and procedures of public procurement, hearing of Messrs. Anton Carniaux and Pierre Lagarde (Microsoft France), minutes of 10 June 2025. <https://senat.fr/compte-rendu-commissions/20250609/ce_commande_publique.html>
[^7]: Microsoft, *Enterprise Disclosures to Law Enforcement*, July-December 2025. <https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/Microsoft-Enterprise-Demands-H2-2025.pdf>
[^8]: U.S. Department of Justice, *Former Twitter Employee Sentenced to 42 Months in Federal Prison for Acting as a Foreign Agent*, December 2022. <https://www.justice.gov/usao-ndca/pr/former-twitter-employee-sentenced-42-months-federal-prison-acting-foreign-agent>
[^9]: Cyber Safety Review Board, *Review of the Summer 2023 Microsoft Exchange Online Intrusion*, 20 March 2024 (archived copy of the PDF published by CISA). <https://web.archive.org/web/20241230123728/https://www.cisa.gov/sites/default/files/2024-04/CSRB_Review_of_the_Summer_2023_MEO_Intrusion_Final_508c.pdf>
[^10]: CNIL, *Règlement européen sur la protection des données* (European data protection regulation), chapter IV (Articles 28, 32, 33 and 34). <https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre4>
[^11]: Ordre des avocats du Barreau de Paris, *Stratégie numérique de l'Ordre des avocats du Barreau de Paris — « Vers un barreau souverain »* (digital strategy of the Paris Bar), report of 7 May 2026 presented to the Conseil de l'Ordre on 19 May 2026 (pages 6 and 8), read on 2026-12-04. <https://www.avocatparis.org/sites/bdp/files/2026-05/Rapport%20Vers%20un%20barreau%20souverain_Strat%C3%A9gie%20num%C3%A9rique%20du%20Barreau%20de%20Paris_2026.pdf>
[^12]: Draft order approving the certification standard for health data hosts (version 2), notification 2023/0682/FR to the European Commission: storage in the European Economic Area, informing the customer of « une éventuelle sujétion à une réglementation extra-communautaire » (our translation: "a possible subjection to non-EU regulation"), and the choice « de ne pas s'aligner, à date, sur les exigences en termes d'immunité extra-territoriale » (our translation: "not to align, to date, with the requirements in terms of extra-territorial immunity") of SecNumCloud 3.2; read on 2026-12-04. <https://technical-regulation-information-system.ec.europa.eu/it/notification/25159/text/D/FR>
[^13]: Agence du numérique en santé, *Référentiel de certification Hébergeur de données de santé (HDS) — Exigences* (health data host certification standard — requirements), working document of version 2.1 ("post concertation"), which shows the differences from version 2.0 approved by the order of 26 April 2024: requirements 28 (storage in the European Economic Area), 23-2 (which takes over requirement 30 of version 2.0: list of non-European regulations, measures taken, residual risks) and 31 (public information); read on 2026-12-04. <https://esante.gouv.fr/produits-services/cybersecurite/hds>
[^14]: ANSSI, *Technical Position Paper on Confidential Computing*, version 1.0, published on 17 October 2025, read on 2026-12-05. <https://messervices.cyber.gouv.fr/guides/en-technical-position-paper-confidential-computing>
