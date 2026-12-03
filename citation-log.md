# Citation log

Tracks, for every source cited in `article.md`, what was actually read, whether each quotation matches the source word for word, whether the article describes the source fairly, and what in the source cuts against the article.

**How to read the status column**

- **Checked** — source opened and the relevant part read closely on the date shown; quotes compared word for word.
- **Partly** — read, but something specific remains (stated in the row).
- **Not checked** — not read at source.

"Read by" is a research agent working online unless it says otherwise. Nothing here has been checked against a printed volume. A row is only finished when the *Action* column is empty or marked done.

Audit pass 1: 1 December 2026. The article was rewritten the same day in response; the "Action" columns below describe what the first draft needed, and the rewrite addresses them except where a row says a source is still unread. See "Overall position" at the end.

---

## 1. UN and EU instruments

| Key | Source | Status | Quotes | Description in article | Action |
|---|---|---|---|---|---|
| ecc12 | UN Electronic Communications Convention art. 12 (2005), 2898 U.N.T.S. 3; Explanatory Note ¶¶ 208–215, 230 | Checked (official UNCITRAL PDF; arts. 1–4, 12, 14; Note ¶¶ 100–104, 208–215, 227–230). U.N.T.S. start page not confirmed. | 1 of 1 match | "International instruments go a step further" is **overstated** for this treaty: art. 12 is a bare non-discrimination rule like UETA § 14. US is not a party; applies only to international B2B contracts. | Reword; add U.N.T.S. cite and Explanatory Note. |
| mlac | UNCITRAL Model Law on Automated Contracting (2024), U.N. Doc. A/79/17 annex IV; Guide to Enactment (U.N. Sales No. E.25.V.4) | Checked (all 10 articles and whole Guide ¶¶ 1–91, official PDF). No enactment by any State verified. | 4 of 4 match | **Overstated in two places.** Art. 7(1) applies only between parties who have *both* assented (Guide ¶ 64); it does not reach a non-signatory counterparty, who falls under art. 7(2). Art. 7(2) attributes to the person who "uses" the system, found objectively on several factors (Guide ¶¶ 66–67), not simply "the deployer". Guide says art. 7 is "of limited scope" and not about liability (¶¶ 60–61, 71). | Reword Part I.A and IV.A; cite Guide; soften "whoever deployed them". |
| mlac8 | Same, art. 8 (optional) | Checked (art. 8, Guide ¶¶ 72–83) | none | Accurate but incomplete: art. 7(3) (not optional) also deals with unexpected outcomes; art. 8 *favours the deployer* (lets it disavow). | Reword Part I.D sentence. |
| aiact50 | Regulation (EU) 2024/1689 art. 50, as amended by Reg. (EU) 2026/1744 | Checked (EUR-Lex; art. 50(1)–(7), art. 113; amending regulation) | 1 of 1 match | Accurate. Deployer duties exist in art. 50(3)–(4) but none concerns who is behind an agent. Art. 50(1) protects natural persons only. | Add amendment to footnote; note natural-persons limit. |
| pld | Directive (EU) 2024/2853 | Partly (recitals 13–14, arts. 2–6, 21–24 read; rest not) | none (paraphrase) | **Inexact and peripheral.** Text is "placed on the market or put into service after 9 December 2026". Covers only natural persons' injury and non-professional property, which the article says it does not address. | Delete or correct. |
| ep2017 | European Parliament Resolution of 16 Feb. 2017, P8_TA(2017)0051, 2018 O.J. (C 252) 239 | Checked (¶¶ 1–5, 49–59 all sub-paragraphs, Annex on registration) | 1 of 1 match, but **truncated**: source sentence continues ("and possibly applying electronic personality to cases where robots make autonomous decisions or otherwise interact with third parties independently") | **Overstated.** ¶ 59(e) is a register of compensation funds showing "the limits of its liability", not registration of robots (that is ¶ 2). ¶ 59(c) offers *limited liability* in exchange for contributing, which the article rejects. Intro wording "put to a legislature" is backwards: Parliament put it to the Commission. | Reword; mark truncation; add O.J. cite; own the difference on liability caps. |
| openletter | Open Letter to the European Commission: Artificial Intelligence and Robotics, robotics-openletter.eu | Checked (whole home page). Site is undated; "(2018)" unsupported. | 1 of 1 match | "It was not pursued" is **not supported by this source**. Better sources, both read: Expert Group on Liability and New Technologies report (2019) key finding 8; European Parliament Resolution of 20 Oct. 2020, P9_TA(2020)0276, ¶ 7. | Add those two sources; drop the date. |

**Cuts against the article (to be answered in the text)**

1. The Model Law's party-agreement rule does not help the non-signatory counterparty, which is the article's hardest case.
2. Attribution is not the same as being bound or liable; both UNCITRAL texts keep them apart, and the 2005 Explanatory Note (¶ 230) leaves the unexpected-output case open.
3. Explanatory Note ¶ 212: the analogy between an automated system and a sales agent "was not appropriate" and agency principles "could not be used". This weighs against applying apparent authority by analogy in Part V.B.
4. The open letter rejects entity status for robots because there is *no* human behind a robot, the opposite of the article's reasoning.

**Supports the article (unused so far)**

- Guide ¶ 61: automated systems "are tools with no independent will or legal personality".
- Guide ¶ 15: platform rules "may address matters such as attribution, liability and information disclosure".
- Guide ¶¶ 84–86: a rule requiring disclosure of "the identity of the party deploying the system" was considered and left out, which supports the identity-gap claim.
- Explanatory Note ¶ 213: art. 12 must not be read as allowing a computer "to be made the subject of rights and obligations".
- Expert Group report p. 38: personality would need assigned funds and "would amount to putting a cap on liability".

**Still unchecked in this group:** U.N.T.S. start page; any enactment of the Model Law; a Commission document expressly responding to ¶ 59(f); the open letter's date; EU trader-identification rules (Directive 2000/31/EC arts. 5–6; Directive 2011/83/EU art. 6), which may narrow the identity gap for EU-facing commerce.

---

## 2. Cases

All opinions were read as primary text from court-hosted or archive sources. Reporter page numbers cannot be seen in slip opinions and are marked where unconfirmed.

| Key | Source | Status | Quotes | Description in article | Action |
|---|---|---|---|---|---|
| bockhorst | State Farm v. Bockhorst, 453 F.2d 533 (10th Cir. 1972) | Checked (full opinion). Pinpoint page unconfirmed (¶ 13 of online text). | 2 of 2 match | Accurate on facts and waiver. **Overstated** as a machine-contracting case: it is an imputed-knowledge waiver case resting on "the errors and oversights of State Farm's human agents". | Reword; concede the "only as programmed" premise. |
| quoine | Quoine v B2C2 [2020] SGCA(I) 02 | Checked (majority [1]–[151] **and dissent** [152]–[207]). SLR cite seen only in a listing. | 1 of 1 match, but incomplete without [99] | **Overstated.** Formation was not contested; the holding is on unilateral mistake and breach of platform terms. Decision was 4–1; the dissent (Mance IJ) would have set the trades aside in equity. Majority confined itself to deterministic algorithms ([97]). | Rewrite the paragraph; cite the dissent. |
| moffatt | Moffatt v. Air Canada, 2024 BCCRT 149 | Checked (¶¶ 1–47) | Words match; framing drops the tribunal's "In effect" | Accurate. Tort, effectively undefended, system unknown. | Restore "in effect"; add that it was undefended. |
| perplexity | Amazon v. Perplexity, No. 26-1444 (9th Cir. Aug. 4, 2026); N.D. Cal. order ECF 81; en banc denial | Checked (whole opinion incl. footnotes 1–6; district order; denial). No reporter cite. | 3 match; **2 mismatch**: abstract drops "for statutory purposes"; body quote truncated ("…with the help of the Assistant to carry out specific acts on Amazon.com") and stitched across ten lines with "it held" | **Overstated.** Preliminary-injunction ruling on likelihood of success, CFAA "access" only, on "these narrow facts". The court attributed the act to the **user**, not the maker. "First appellate case" is not the court's claim. | Fix both quotes; hedge; state the user/maker point; cite n.5 on private terms. |
| (in perplexity fn) | Mobley v. Workday, No. 23-cv-00770-RFL, ECF 80 (N.D. Cal. July 12, 2024) | Checked (full order). Reporter cite and later history unconfirmed. | 1 of 1 match | Misleading as "cf.": the potentially liable "agent" was the **vendor**. Points the opposite way from Perplexity. | Change to "But cf." with accurate parenthetical. |
| thaler | Thaler v. Perlmutter (D.C. Cir. 2025); Thaler v. Vidal (Fed. Cir. 2022) | Checked (both slip opinions in full). Reporter cites and cert. denials unconfirmed. | 2 of 2 match | Fair as "courts read statutes conventionally". **Misplaced** as support for "personhood is not in the gift of private parties": neither case is about personhood. | Recast the lead-in. |
| ooki | CFTC v. Ooki DAO, ECF 76 (June 8, 2023) and ECF 63 (Dec. 20, 2022) | Partly (default order full; service order pp. 6–13 only) | none | Accurate but omits that it was unopposed and by default. Sits awkwardly under "courts look for the people": the regulator sued the entity, not the holders. | Reword. |
| sarcuni | Sarcuni v. bZx DAO, ECF 49 (S.D. Cal. Mar. 27, 2023) | Partly (intro and Parts II.C–E) . Reporter cite corroborated only by Lido's citation. | none | **Wrong.** The court accepted a partnership among *all* token holders, not "those who governed". | Correct. |
| lido | Samuels v. Lido DAO, ECF 115 (N.D. Cal. Nov. 18, 2024) | Checked (full order). Reporter cite unconfirmed; possible 9th Cir. appeal No. 25-5701 unverified. | 1 of 1 match | Slightly overstated ("put the general point"); the sentence is about this defendant on pleaded facts. | Reword; check appeal. |

**Cuts against the article**

1. The centrepiece case attributes the act to the individual user and relieves the well-resourced maker. "The deployer answers" hides an open three-way question among maker, operator and user. On Perplexity's facts the natural Sponsor is a consumer, who will not register or bond.
2. Every "tool" authority assumes a machine that only does what it was programmed to do (Bockhorst; Quoine majority, "deterministic"; Thaler's "inert instrument"). Language-model agents do not fit that premise, and the best-reasoned case (Quoine) says so and drew a dissent.
3. A Chinese court has refused to attribute a chatbot's promise to its provider (Hangzhou Internet Court, Jan. 2026, press reports only; judgment not read). The article's "absence of any authority the other way" must be limited to the United States.
4. Ooki shows a suable entity arising from private conduct without legislation, which sits awkwardly with "personhood is not in the gift of private parties".
5. Sarcuni held browsewrap terms did not bind for want of notice; Quoine rejected a term added by unannounced posting. Both warn against the draft's rule that scope changes take effect on publication, and against easy reliance by non-signatories.

**Supports the article (unused so far)**

- Perplexity n.5: the outcome "does not impair Amazon's ability to regulate access to Amazon.com via private terms of service for its users".
- Quoine [104]: parties "chose… not to bargain for a right to review, confirm or invalidate any ensuing contract"; the case was decided on the platform's private terms.
- Ooki ECF 63 at 13: "someone must be responsible".
- OLG Hamm, 12 May 2026, 4 UKl 3/25 (clinic liable for its chatbot's false statements) — press release only; reasons not read.

**Still unchecked in this group:** reporter cites and pinpoints (Bockhorst, both Thaler cases, Mobley, Samuels, Sarcuni); later history of Samuels, Mobley, Sarcuni and Perplexity after 10 Sept. 2026; Ooki service order background; the Hangzhou and Hamm judgments themselves.

---

## 3. US statutes and uniform acts

All read from official sources (ULC PDF with Prefatory Note and Comments; govinfo; state legislature sites; eCFR).

| Key | Source | Status | Quotes | Description in article | Action |
|---|---|---|---|---|---|
| ueta2 | UETA § 2(6) | Checked (official ULC PDF; § 2 text and all comments) | 1 of 1 match | Accurate. Article never mentions § 5(b): the Act applies only between parties who have agreed to deal electronically. | Add § 5(b) to footnote. |
| ueta14 | UETA § 14(1)–(3) | Checked (text and cmts. 1–3) | 1 of 1 match | § 14 says a contract "may be formed"; it does not say who is bound. § 14(3) leaves terms to substantive law. **Abstract overstated** ("binds the person who used it"); nearest support is the Prefatory Note at 3, which also says attribution "is left to law outside this Act". | Reword abstract and conclusion. |
| ueta14cmt | UETA § 14 cmt. 1 | Checked | 2 of 2 match ("programing" is the source's spelling) | Accurate. Next sentence, omitted, says the law of mistake and formation is left "unaffected to the greatest extent possible". | Add that clause. |
| ueta2cmt | UETA § 2 cmt. ("Electronic agent") | Checked | 5 match in words; **1 truncated**: source opens "As a general rule," | **Overstated**: drafters "expected them to be accommodated within the definition of a tool" — the comment only says courts "may construe" the definition. Comment also says the term "is limited to a tool function". Footnote signal "quoting" Allen & Widdison is wrong; should be "citing". | Restore qualifier; reword; fix signal; add pinpoint 27. |
| (in ueta2cmt fn) | Allen & Widdison, 9 Harv. J.L. & Tech. 25 (1996) | Partly (pp. 25–27, 50 read) | n/a | Citation correct. Its contents include a Part on "The Computer as a Legal Person". | — |
| ueta9 | UETA § 9 & cmt. 1 | Checked (text and cmts. 1–6) | 3 of 3 match (all from cmt. 1) | Part I.D sentence "The statutes attribute an agent's act to 'the person' who used it" is **overstated**: § 9(a) is circular and leaves attribution to other law. Comment says "the person operating *or programming* the machine", which can point at two different people. | Reword Part I.D. |
| ueta10 | UETA § 10(2)–(4) & cmts. | Checked (text and cmts. 1–8) | none | Accurate but **incomplete**: § 10(4) also makes § 10(3) (the general law of mistake) non-variable by agreement. A Sponsor therefore keeps its mistake defence whatever it signs. | Rewrite V.C; reconsider what the covenant actually adds. |
| esign | 15 U.S.C. §§ 7001(h), 7006(3) | Checked (govinfo) | 1 of 1 match | Accurate. "The machine is not the party" comes from UETA commentary, not statutory text. | Attribute to commentary. |
| cal1714 | Cal. Civ. Code § 1714.46 | Checked (leginfo) | 2 of 2 match | "Points the same way" is **overstated**: it is a tort provision about harm; preserves causation and foreseeability defences; covers developers as well as users. | Reword. |
| utah13 | Utah Code Ann. § 13-77-102, -101(4) | Checked (le.utah.gov) | 2 of 2 match | Accurate. "Generative AI" is defined as a system "designed to simulate human conversation with a consumer", so may not cover transacting agents. | Add definition to footnote. |
| cabot | Cal. Bus. & Prof. Code §§ 17940–17943 | Checked (whole chapter) | none | Accurate, slightly loose. "Bot" means an automated *online account*; barely reaches transacting agents. | Tighten. |
| nopersonhood | Utah § 63G-32-102; Idaho § 5-346; N.D. Cent. Code § 1-01-49(17); Tenn. 2026 Pub. Acts ch. 781 | Checked (all four official; Tennessee as session law, not codified text) | 2 of 2 match | "Legislatures that have addressed the question have answered no" and "No American jurisdiction has moved the other way" are **unverified universals**. Three of the four are rights-of-nature statutes with AI added to a list. | Reword to what was found; add N.D. subdivision and Tenn. session-law cite. |
| wyoming | Wyo. Stat. Ann. §§ 17-31-104(a), 17-31-114(a)(v), 17-32-107(a) | Checked (official compiled Title 17) | 1 match; **1 truncated** (drops "for the purposes of determining and enforcing rights, duties and liabilities in contract and tort") | Accurate, but omits that a Wyoming DAO must dissolve if "no longer under the control of at least one (1) natural person" — which helps the article. | Add; complete the quote. |
| broker | 49 U.S.C. § 13906(b); 49 C.F.R. § 387.307 | Checked (govinfo, eCFR) | 1 match; **1 truncated** (drops conditions of payment and limit to transportation contracts) | Rationale sentence ("exists because brokers are easy to set up…") is the author's, **not in the source**. Bond is mandatory, flat, limited to freight charges, and paid pro rata if oversubscribed. | Mark as inference; note limits. |
| faa | 9 U.S.C. § 2 | Checked (govinfo) | none | "The analysis is short" is **overstated**: whether a dispute between two Sponsors "arises out of" the adherence agreement is not answered by § 2. | Reword. |

**Newly verified fact:** UETA is enacted in 49 states plus D.C., Puerto Rico and the U.S. Virgin Islands; New York has not adopted it (ULC enactment tool, read 1 Dec. 2026; the "49 states" figure is arithmetic from the ULC's list of 52).

**Cuts against the article**

1. UETA does not attribute. It calls itself "NOT a general contracting statute", leaves attribution "to law outside this Act", and applies only between parties who agreed to deal electronically. E-SIGN applies only "so long as" the act is attributable under other law. New York has no UETA.
2. The comments rest on preset programming and say so. The responsibility rule is a "general rule" justified because the tool "has no independent volition of its own". Every example is rule-based.
3. **The attribution covenant adds less than the article says.** UETA § 14 already removes the "no human reviewed it" objection; § 10(4) stops any agreement from removing the mistake defence. What is left is identity, published scope and the bond.
4. A Sponsor can be a shell LLC, so "no reduction of liability" is worth only the assurance amount.

**Still unchecked in this group:** codified text of Tenn. Code Ann. § 1-3-105; Utah's 2026 amendment and any sunset; New York's own e-signature statute and E-SIGN § 7002 pre-emption; whether other states have AI-personhood statutes; Allen & Widdison beyond pp. 25–27 and 50.

---

## 4. Closest recent scholarship (originality)

| Key | Source | Status | Quotes | Description in article | Action |
|---|---|---|---|---|---|
| werbach | Kevin Werbach, *Agents, Inc.*, 71 Vill. L. Rev. 591 (2026) | Checked (full text, 591–644, journal PDF). **Now published**; footnote says "unpublished manuscript". | none | Accurate but materially incomplete, and **the article's first distinction from him is false**. His starting point is also the reachable deployer and making existing doctrine workable (597, 607, 620, 644). He already has: registry tied to deployer, recorded scope, bond, insurance, voluntary uptake, UETA/E-SIGN, ISDA, LEI, surety analogies, AIUC/Armilla. | Rewrite Part III.C; concede; restate the real differences. |
| alston | Eric Alston, *Whom Do You Sue? – Bonded Penalties for AI Agents Beyond the Reach of Civil Liability* (SSRN, Aug. 2026) | **Not checked beyond abstract** (SSRN blocked automated access) | none | Consistent with the abstract but incomplete: he also covers identified but thinly capitalised deployers, which is our assurance gap. | Read in full by hand before relying on the comparison. |
| kolt | Noam Kolt, *Governing AI Agents*, 101 Notre Dame L. Rev. 335 (2026) | Checked (arXiv v2 in full; key passages against journal PDF) | Restatement quote matches Kolt at 345 n.28 | Accurate in substance. Article omits his two caveats on the Restatement ("at present"; rests on one source) and his view that agents "are not mere tools, but actors" (347). He uses agency law as a lens and finds it "unlikely to offer comprehensive solutions" (367). | Add caveats; add pinpoint; soften heading "The Restatement's refusal". |
| hadfield | Hadfield, Cuéllar & O'Reilly, Carnegie (2023) | Checked (full) | none | Off-point: about large *models*, mandatory, disclosure to government. | Replace with the PNAS article below. |
| (new) | Gillian K. Hadfield, *Legal Infrastructure for Transformative AI Governance*, 123 Proc. Nat'l Acad. Scis. e2509742123 (2026) | Checked (full, via PMC) | n/a | Not yet cited. States our supplier problem and says "the missing ingredient… is registration". **Two adverse points**: private regimes "can only manage the legal relationships between… members of a particular private regime"; and there is "a reasonable chance" agents will need capacity to sue and be sued. | Cite and answer both. |
| (in hadfield fn) | Chan et al., *Infrastructure for AI Agents*, arXiv:2501.10114 | Checked (body) | none | Loosely cited. It anticipates the three gaps at the technical level ("identity binding", certification of authority, assurance) and expressly leaves the law out. | Credit in Part III.A. |
| chanvis | Chan et al., *Visibility into AI Agents*, FAccT 2024 | Checked (full) | none | Accurate. The term "agent card" comes from this paper. Warns that conditioning access on identifiers risks concentration and surveillance. | Credit "agent card"; note the warning in Part VI. |
| chanids | Chan et al., *IDs for AI Systems*, arXiv:2406.12137 | Checked (full) | none | Accurate. Warns that agents without IDs "may become severely disadvantaged". | Note in Part VI. |
| south | South et al., *Authenticated Delegation and Authorized AI Agents*, arXiv:2501.09674 | Checked (body) | none (sentence tracks the abstract closely) | Accurate. Undisclosed overlap: its § 5.5 already discusses apparent authority, UETA and *Moffatt*. Says natural-language scopes "are not reliable enough to be used as standalone policy mechanisms". | Credit § 5.5; rephrase. |
| regmarkets | Hadfield & Clark, *Regulatory Markets*, 65 Jurimetrics J. 195 (2026) | Partly (abstract, intro, model description) | none | Accurate; citation confirmed. Its concern is the democratic deficit of unaccountable private regulators, which applies to our registry operator. | Remove "to be confirmed"; say so in Part VI. |
| weil | Weil et al., *Insuring Emerging Risks from AI* (2024) | Partly (substantial) | none | Accurate. A tort report; says some agent risks are "too large for insurance companies to underwrite" (37). | Note the limit. |
| ayres | Ayres & Balkin, U. Chi. L. Rev. Online (2024) | Checked (full) | none | Accurate. They already state our covenant as existing law: "the principal may not object that they did not know what the AI agent was doing". | Cite in Part I.A too. |

**What is already in print (we must concede)**

- The diagnosis: the law finds a responsible person in principle; what is missing is who, with what authority, and what money. Werbach 607 and 644; Hadfield (PNAS); Chan, *Infrastructure* § 3; Ayres & Balkin.
- The design: registry + recorded scope + bond + insurance + voluntary uptake. Werbach, in full.
- The LEI, ISDA and surety analogies. Werbach.
- Scope as a verifiable credential. South; Chan.
- Selection and platform gating. Chan; Werbach.

**What appears to be ours** (no mention found in any work obtained)

1. The legal form: a private adherence agreement that works without legislation.
2. An express attribution covenant.
3. The analysis of enforcement by non-signatories (Restatement (Second) of Contracts §§ 302, 90; published scope as manifestation).
4. Use of the UNCITRAL Model Law on Automated Contracting.
5. Floor, not ceiling: refusing the liability cap that is Werbach's central incentive.
6. The empirical agenda in Part VII.

**"Attribution is largely settled" is not the view of the authors we cite.** Werbach ("doctrinal void", 609), Kolt, Weil (32) and South (§ 5.5) all call the application of agency and apparent authority to AI agents uncertain. Only Ayres & Balkin with UETA support the narrow point on contract formation.

**Leads not yet read:** Shavit et al., *Practices for Governing Agentic AI Systems* (OpenAI 2023); Arbel, Goldstein & Salib, *How to Count AIs* (arXiv:2603.10028); Riedl & Desai, *AI Agents and the Law* (AIES 2025); Herbosch, *Liability for AI Agents*, 26 N.C. J.L. & Tech. 391 (2025); Hu & Chen, *Insured Agents* (arXiv:2512.08737); Schwarcz & Wolff on insurers' pricing of AI risk; Hadfield, Fortune (17 Oct. 2024).

---

## 5. Restatements

**None of the ALI volumes was accessed.** Every text below is from a named reproduction (a judicial opinion, a law-review quotation or a casebook). All need a Westlaw or library check.

| Key | Source | Status | Quotes | Description in article | Action |
|---|---|---|---|---|---|
| r3a104 | Restatement (Third) of Agency § 1.04 cmt. e | Partly (two independent secondary quotations: Lior at n.180; Kolt at 345 n.28) | Match | **Incomplete.** The comment continues: a malfunction "even in ways unanticipated by its designer or user" has the same consequences as any other instrumentality's. Part I.D says the law "says little" about unexpected acts; this comment speaks to it. | Quote in full; cite both sources; fix I.D. |
| r3a203 | Restatement (Third) of Agency §§ 2.03, 3.03; also 2.05, 3.05 | Partly (reproductions; § 2.03 cmt. a from a casebook handout) | Match | "By analogy… applies with full force" is assertion. § 2.03 cmt. a helps (the definition "applies to actors who appear to be agents but are not"). "Same result through estoppel" is **overstated**: § 2.05 is for one who made *no* manifestation and gives reliance protection only. | Cite cmt. a; correct the estoppel sentence. |
| r2c302 | Restatement (Second) of Contracts § 302; also §§ 304, 308, 309, 311 | Partly (reproductions in opinions and articles; § 311 not seen verbatim) | Match, but omits the opening "Unless otherwise agreed between promisor and promisee" | "The cleanest route" is **overstated**. § 311: promisor and promisee can vary or discharge before reliance. § 309: the beneficiary takes subject to defects in the underlying contract. § 308 and § 302 illus. 11 help (the beneficiary need not be identified in advance). | Rewrite V.B; cite §§ 308, 309, 311. |
| r2c90 | Restatement (Second) of Contracts § 90(1) | Partly (via D'Ulisse-Cupo, 202 Conn. 206) | Match (first sentence only) | Fair as argument. Needs a clear and definite promise and actual reliance; the remedy may be reliance-only. | Say it is a fallback. |

**Authorities found that the article must cite on third-party enforcement**

- Balsam v. Tucows Inc., 627 F.3d 1158 (9th Cir. 2010): the closest analogue, and it **failed**. A registry-agreement clause making a name holder "accept liability for harm" unless it disclosed the hidden party was not enforceable by the victim, because of an express no-third-party-beneficiaries clause.
- Martinez v. Socoma Cos., 11 Cal. 3d 394 (1974); H.R. Moch Co. v. Rensselaer Water Co., 247 N.Y. 160 (1928): courts require clear intent to confer a direct right on a class.
- George S. Geis, Broadcast Contracting, 106 Nw. U. L. Rev. 1153 (2012): describes this technique and argues for explicit grants of third-party rights.
- Carlill v Carbolic Smoke Ball Co [1893] 1 QB 256 (CA) (read in transcription only): **the simpler route the article misses.** The registry entry can be the Sponsor's own offer to anyone dealing with the agent, with money deposited to show sincerity. No third-party doctrine is needed.

**Problems in the draft agreement itself (COMPACT.md), found by checking the article against it**

1. It has no clause saying counterparties may enforce. Clauses 1.3 ("does not change anyone's rights or duties") and 11.3 cut against third-party rights.
2. It never says to whom the Sponsor's promises run, and has no clause binding adherents to each other.
3. A Sponsor can narrow scope or withdraw at will (4.5, 10.1), which under § 311 can defeat a beneficiary before reliance.
4. The article says "notice and a hearing" before removal; clause 10.2 says "notice and an opportunity to respond". **Wrong.**
5. The article says assurance is "held by regulated third parties"; clause 6.1 says that only of escrow.
6. The article says firms "must decide among themselves which of them will sign, and the Registry records the answer"; that is not in the draft.

**Update, 1 December 2026: draft 0.2 published.** Items 1 to 3 are addressed by new clauses 3.4 and 5 and reworded clauses 1.3 and 12.3 (old 11.3). Assurance exhaustion is addressed in outline by clauses 7.4 to 7.7 and 8.1 to 8.2, with amounts and periods left to an unwritten schedule. Clause numbers from 5 onward moved up by one (old 10.2 is now 11.2; old 6.1 is now 7.1). The article was edited to describe draft 0.2. **Not checked:** the new clauses have had no legal review, and clause 5.5 (no defences from the Sponsor's dealings with the Operator) may not be effective against Restatement § 309. The draft still does not record unpaid awards in the Registry.

---

## 6. Industry and institutional sources

| Key | Source | Status | Quotes | Description in article | Action |
|---|---|---|---|---|---|
| visa | Visa press release (Oct. 14, 2025); developer page; GitHub README; **Visa Core Rules and Visa Product and Service Rules (Oct. 24, 2026 public edition) § 4.1.23** | Checked (release, README, rules sections). Section 4.1.23 headings and the text of 4.1.23.10 confirmed by a second read of the rules PDF. Developer "Product terms" not accessed. | none | The sentence on the protocol is accurate. **Part III.B's conclusion is wrong for card payments**: Visa's rules are reported to require agent providers to register, to treat the cardholder as responsible "as if the Cardholder initiated the Transaction", to cover acceptance of merchant terms, and to oblige the issuer to pay. | Done (III.B rewritten; article re-scoped). |
| mastercard | Mastercard press release (Apr. 29, 2025) | Checked (release). Mastercard Rules not accessed. | 1 of 1 match | "Requires" should be "will require" (it is an announcement). | Fix tense and title. |
| ap2 | Parikh & Surapaneni, "Powering AI commerce with the new Agent Payments Protocol (AP2)", Google Cloud Blog (Sept. 16, 2025); AP2 spec v0.2 and FAQ | Checked | 1 of 1 match | Accurate. Footnote title is wrong. AP2's own documents leave liability to payment networks and put disputes "outside the scope". | Fix title; quote the limit. |
| acp | OpenAI, "Buy it in ChatGPT: Instant Checkout and the Agentic Commerce Protocol" (Sept. 29, 2025); ACP RFC | Checked | none | Accurate on tokens. "Cover payment and not… accepting terms" is **overstated**: checkout objects carry terms links, and the merchant stays merchant of record. | Reword. |
| a2a | A2A Protocol Specification v1.0.0 §§ 4.4.1–4.4.2, 4.4.7, 8.4 | Checked | none | Accurate. | State the version. |
| lei | GLEIF Level 1 and Level 2 data pages | Checked | none | Minor: "country of formation"; parents are accounting-consolidation parents, self-reported. | Tighten. |
| vlei | GLEIF, "The verifiable LEI (vLEI)"; GLEIF, Agentic AI in Payments working paper (Sept. 2026) | Checked (page; working paper exec summary, §§ 2–4, Annex A) | none | Footnote title wrong. "Two additions the entity register lacks: a statement of authority" is **overstated**: the vLEI is an authority credential, and GLEIF's proposed "Agent Mandate Credential" addresses agents directly, with transaction ceilings. | Fix title; reword; cite the proposal. |
| isda | ISDA 2016 Variation Margin Protocol page and text; ISDA 2020 IBOR Fallbacks Protocol text | Checked (opened directly) | 1 of 1 match | **Wrong for the protocol cited**: the VM Protocol also needs a bilateral exchange of matched questionnaires. Accurate for the IBOR Fallbacks Protocol ¶ 1(a). ISDA protocols amend existing contracts between parties already in privity. | Cite the IBOR Fallbacks Protocol; note the limit. |
| insurers | Armilla release (Apr. 30, 2025); Sharon Goldman, Fortune (July 23, 2025); Munich Re aiSure page; aiuc.com | Checked | none | Accurate but stale. AIUC now offers a standard (AIUC-1), third-party audits, a public list of certified agents and insurance. None gives a *counterparty* a published scope or a direct right. | Update; state that distinction. |
| draft | opencompact.io/agreement.html | Checked (every clause) | none | See "Problems in the draft agreement" above. | Done: draft 0.2 published and article aligned. Re-check article against 0.2 clause by clause in pass 2. |

**Cuts against the article**

1. For card-paid consumer purchases, network rules already supply registration, an attribution rule, authority limits and payment assurance. The article's gap survives only outside card transactions: orders on credit, representations, commitments to future performance, business-to-business dealings, and counterparties that are not network merchants.
2. Visa attributes to the cardholder (the user), not the agent's maker: the same direction as the Ninth Circuit.
3. A published scope gives counterparties notice of limits. Against a baseline in which every act of the tool is the deployer's, that can *reduce* the Sponsor's exposure.
4. AIUC and GLEIF are building adjacent schemes now.

**Still unchecked in this group:** all ALI texts; Visa developer "Product terms"; Mastercard Rules; AIUC policy wording; Carlill in an authoritative report; American Express agent-protection terms (announced as future).

---

## 7. Prior-art search (open web, 1 December 2026)

About 60 searches and 90 pages opened. No Westlaw, Lexis or HeinOnline. SSRN, PNAS, CSIS and the European Law Institute site could not be opened. Novelty below means "not found in an open-web search", not "established".

**Works to add, in order of importance**

| Work | Status | Why it matters |
|---|---|---|
| Kevin Werbach, Agents, Inc., 71 Vill. L. Rev. 591 (2026) | Checked (full text, twice, by two agents) | Anticipates the diagnosis, registry, scope, bond and insurance. Sharpest contrast: he caps liability at the bond and needs legislation. |
| Blycha et al., Law at the Speed of AI: Autonomy Under Law Architecture (AULA), arXiv:2611.25985 (19 Nov. 2026) | Partly (abstract; §§ 2, 3.1, 3.5.9, 5.3.2 of 203 pp.) | Nearest contract-based, no-personhood, registry-plus-recourse design. Bilateral contracts between known parties; no undertaking to strangers. |
| Arbel, Goldstein & Salib, How to Count AIs, arXiv:2603.10028 (2026); Salib & Goldstein, AI Rights for Human Safety, 112 Va. L. Rev. 1061 (2026) | Partly (abstract and first half; introduction) | Best current argument that liability on human principals is not enough (principals out of reach, judgment-proof, unable to monitor). Part II does not answer it. |
| ELI/UNCITRAL Model Contractual Terms on Automated Contracting and Digital Assistants (2025–2026); ELI Guiding Principles and Model Rules on Digital Assistants for Consumer Contracts (2025) | **Not checked** (site unreachable; search extract only) | The only institutional model-clause project found. Likely to contain an attribution clause. **Main threat to the covenant's novelty.** Must be read. |
| McCormack & Hoffman, Agentic Commerce Needs Legal Infrastructure (AAA-ICDR, Apr. 2026); Fisher & McCormack, Identity, Trust, and the Legal Foundations of Agentic Commerce (AAA, Apr. 2026) | Partly (summary only; second paper read in full) | Same gaps, opposite conclusion on whether markets will fill them. |
| Hadfield, Legal Infrastructure for Transformative AI Governance, 123 PNAS e2509742123 (2026) | Checked (full, via PMC, by another agent) | See section 4. |
| Stern & Greenwood, From Fine Print to Machine Code (Stanford CodeX, 2025) | Checked (all three parts) | Already calls it well-settled under UETA that agents form contracts for users; proposes attribution metadata, standard terms and insurance. |
| Toomey, Zombies, AI, and the "Objective" Theory of Contracts, Harv. J.L. & Tech. (forthcoming 2026) | Not checked (listing and a response only) | Argues agent-to-agent exchanges should not be enforced. A contrary voice the article does not meet. |
| Trout, When Does Regulation by Insurance Work?, arXiv:2512.06597 | Abstract only | Insurance disciplines risk only with a mandate. Against a purely voluntary assurance market. |
| Practitioner clauses: Agreedly (Aug. 2026); Quinn Emanuel (Oct. 2026); Mayer Brown (Nov. 2026) | Checked (posts read) | Bilateral model attribution clauses with authority schedules already circulate. |

**Legislation and proposals found**

- AI AGENT Act, S. 5051 (introduced 21 July 2026): FTC registry of consumer agent providers. Read through law-firm summaries only; bill text not opened. Reported not to address when an agent binds its user, and to have no financial-responsibility term.
- Delaware "AIC" proposal (Fortune, 14 July 2026): an entity managed by an AI agent with one capitalising member. A proposal, not law. Qualifies "No American jurisdiction has moved the other way".
- China, Implementation Opinions on Intelligent Agents (effective 15 July 2026): filing for agents in high-risk sectors. Read through a secondary note.
- No state bill requiring agent registration, bonding or insurance was found.

**What is already published or in practice**

- Attribution in principle is settled and the gap is identity, authority and assurance: Werbach; GLEIF working paper; Stern & Greenwood.
- Public registry naming a responsible deployer: Werbach; S. 5051; GoDaddy Agent Name Service; vLEI.
- Published scope with transaction types and value limits: GLEIF Agent Mandate Credential; Werbach.
- Contractual attribution of in-scope acts: UNCITRAL Model Law art. 7(1); practitioner clauses; probably the ELI/UNCITRAL terms.
- Bond or insurance as a condition of registration: Werbach; European Parliament 2017.
- Conventional register and conventional recourse (guarantee, escrow, insurance): AULA.

**What was not found anywhere**

1. A multilateral adherence agreement as the vehicle.
2. Enforcement by non-signatory counterparties as intended beneficiaries, with reliance doctrines as fallbacks. The strongest novelty claim.
3. A public covenant, made to the world, not to dispute formation for want of human review. Only bilateral analogues exist.
4. Assurance as a floor with an express refusal of any cap. A design choice, not a new idea.
5. An ordinary-currency surety bond for agents. No such product exists; the nearest is a standalone AI-agent liability policy announced by Cowbell for January 2027 (press report only).

---

## 8. Older scholarship

Page numbers come from running heads in extracted text; every pin cite still needs checking against print or HeinOnline.

| Key | Source | Status | Quotes | Description in article (first rewrite) | Action |
|---|---|---|---|---|---|
| solum | Solum, 70 N.C. L. Rev. 1231 (1992) | Partly (intro, trustee liability 1244–48, conclusion) | none | Accurate. | — |
| kerr | Kerr, 22 Dalhousie L.J. 190 (1999) | Partly (abstract, Parts III and V, conclusion) | 2 quotes added (219–20, n.101) | **Was wrong**: he would release the user where the device exceeds her consent (237, 243–44). He also considered and rejected a registry-plus-insurance scheme on cost grounds. **Title discrepancy**: one agent reads "a Material World", another "the"; the journal repository's metadata says "a". | Done (rewritten). Check title in print. |
| bellia | Bellia, 50 Emory L.J. 1047 (2001) | Partly (intro, 1066–71, conclusion) | 2 quotes added (1067, 1069) | **Was imprecise and incomplete.** He doubted agency and personhood, read UETA as changing little, and made the "why a person if it has no assets" argument in 2001. | Done (rewritten; argument now credited to him). |
| chopra | Chopra & White, 2009 U. Ill. J.L. Tech. & Pol'y 363; book (2011) | Partly (2009 article key parts; 2007 draft chapter). **Book not read.** | none | **Was wrong** to say they end where the tool doctrine does: they argue the tool rule misallocates risk. Their draft chapter calls a register for agents "a promising strategy". | Done. Read the book's chapter 5. |
| scholz | Scholz, 20 Stan. Tech. L. Rev. 128 (2017) | Partly (abstract, intro, III.A, IV, V) | none | **Was half-true**: she calls the tool view a "fiction" (150). | Done. |
| lior | Lior, 46 Mitchell Hamline L. Rev. 1043 (2020) | Partly (abstract, intro, IV.B, conclusion) | none | Incomplete: a tort paper; the principal may be designer or manufacturer. | Done. |
| bryson | Bryson, Diamantis & Grant, 25 A.I. & L. 273 (2017) | Checked (all but section 3) | 1 of 1 match (273, 289); 1 added (288) | Accurate. Their point at 288 (a required fund can be depleted) cuts against bonds and escrow. | Done (exhaustion now addressed). |
| bayern | Bayern, 19 Stan. Tech. L. Rev. 93 (2015) | Checked (full). 2021 book: pp. 1–4 only, so no longer cited. | 1 added (104) | **Understated**: he says personhood "can be granted by anyone who already has it". | Done (now confronted). |
| (new) lopucki | LoPucki, 95 Wash. U. L. Rev. 887 (2018) | Partly (abstract, parts, conclusion) | none | Accepts Bayern's technique. | Cited as read in part. |
| bernstein | Bernstein, 21 J. Legal Stud. 115 (1992) | Partly (intro, IV.D–E; course-hosted scan) | 1 of 1 match (115); 2 added (140) | **Was overstated**: she says small-community conditions are *not* required to maintain the system (140). | Done (rewritten). |
| milgrom | Milgrom, North & Weingast, 2 Econ. & Pol. 1 (1990) | Partly (abstract, intro, model set-up) | none | Fair. | — |
| kadens | Kadens, 90 Tex. L. Rev. 1153 (2012) | Partly (abstract, intro, conclusion) | none | "Has shown" was too strong, and she does not answer Milgrom's model. | Done ("has argued"; used affirmatively). |
| radin | Radin, Boilerplate (2013) | **Chapter 1 only** | none | Thin support. | Read more or drop. |
| (new) allen | Allen & Widdison, 9 Harv. J.L. & Tech. 25 (1996) | Partly (27, 41–43, 50–52; poor OCR) | 3 added (42, 43, 52) | Proposed and rejected a registry in 1996; predicted eventual personhood. | Now cited directly. Re-check quotes against a clean copy. |
| (new) richman | Richman, 95 Va. L. Rev. 325 (2009) | Introduction only | none | Antitrust risk of shared exclusion. | Cited as such. |
| (new) karnow | Karnow, 11 Berkeley Tech. L.J. 147 (1996) | **Not read** (known through Kerr at 219) | none | The "Turing Registry": the direct ancestor of the proposal. | Must be read. |

**Cuts against the article**

1. The idea of a registry naming "the responsible party behind the computer" was proposed in 1996 and dismissed then on cost grounds. The article now says so and says what has changed.
2. The older authors do not agree that the deployer always answers. Several turned to agency precisely to let the deployer escape unexpected acts.
3. Entity law lets a Sponsor be a shell, so the Registry can end at an empty company. Only the assurance protects.

**Not read, and should be:** Karnow (1996); Chopra & White's book; Edwards & Ogilvie (2012) on the Champagne fairs; Scherer, 19 Nev. L.J. 259 (2018); Lerouge (1999); Bayern, 108 Nw. U. L. Rev. 1485 (2014); Richman, 9 J. Legal Analysis 247 (2017).

---

## Overall position after audit pass 1

- **Quotations:** every quoted string in the first draft existed in its source. Nine were truncated or stitched in ways that dropped a limit; all nine are corrected in the rewrite of 1 December.
- **Descriptions:** about thirty were overstated, incomplete or wrong. The rewrite corrects them and changes the thesis from "attribution is settled" to "the law treats the agent as someone's instrument, on reasoning built for simpler machines, without a settled rule for whose".
- **Originality:** the diagnosis and most of the design are in Werbach (2026) and go back to 1996. The rewrite says so and limits its claims to four points (Part III.C).
- **The rewrite itself has not been audited.** It adds about forty new quotations and citations taken from the audit reports. Each needs the same word-for-word check before the article goes anywhere.
- **Nothing has been checked in print.** Reporter page numbers, the Restatements and several pin cites depend on a library or Westlaw.

---

## 9. Second rewrite, 1 December 2026: personhood by contract

The article was re-centred on the project's premise: personhood made by contract among members, with protections, enforced as a private contract, and with the legal limits stated. Title, abstract, introduction, Part II, the end of Part III.C, Part IV.A, Part V.A and V.D, Part VI and the conclusion were rewritten. Part I, Part III.A and III.B, Part IV.B, Part V.B and V.C were left as audited in pass 1, apart from four connecting sentences.

**Quotations.** A script compared every quoted string in the new text with the pre-rewrite text and with draft 0.3 of the agreement. No quotation from an outside source was added or altered. New quotations are from the draft agreement only.

**New uses of sources already in the log (need checking against the source for the new claim):**

| Key | New claim in the article | Status |
|---|---|---|
| bayern | His statement that personhood "can be granted by anyone who already has it" is "the nearest statement in the literature" to personhood by contract; his route is entity law. | Quote checked in pass 1. "Nearest statement" depends on the prior-art search below. |
| mlac | Art. 7(1) (attribution by agreed procedure) cited as support for parties settling an agent's status between themselves. | Supports attribution only, not capacity. The article says "some support". |
| perplexity | "private terms of service" cited as the court pointing to private ordering. | Quote checked in pass 1; the court was speaking of a platform's terms for its users, not of recognition. Fair as worded, but thin. |
| allen, chopra | Cited in II.B as predicting or defending personhood. | allen: quote checked. chopra: book not read. |
| nopersonhood | Utah statute said to be a possible bar to enforcing clause 4 in a Utah court. | Inference from the statutory words; no case. |
| werbach, aula | "In the registry proposals the agent is an object attached to a responsible person." | Consistent with pass 1 notes (Werbach: identifier linked to deployer; Blycha: "legal objects"). Re-read to confirm neither gives the agent rights. |
| bellia | His question is now put as an objection to this article (Part VI). | Quote checked in pass 1. |

**Legal propositions stated without any source. None has been researched.**

1. Parties may agree not to raise a particular defence (here, incapacity) against one another; a court might treat capacity as not open to agreement. (V.A)
2. Contract damages compensate the claimant's own loss, so a member enforcing a protection owed to another's agent may recover nothing. (V.A)
3. A trust ordinarily requires a beneficiary able to enforce it; statutory exceptions for animals and purposes exist in some jurisdictions. (V.A)
4. Courts commonly refuse to enforce advance releases for intentional or reckless harm; consumer and employment law add limits. (V.A)
5. A government often cannot contract away legislative power, may be immune from suit, and is bound only by an authorised signatory. (V.A; also clause 13.5 of the draft)
6. A partnership is an entity for some purposes and an aggregate for others; an unincorporated association may be suable in one court and not another. (II.C)

**Problems in draft 0.3 found while writing the article**

1. No remedy clause: nothing gives specific relief or an agreed sum for breach of a protection.
2. The Sponsor holds the agent's rights and is the member most likely to infringe them.
3. Clause 6.2 says members look "first" to the agent's property and assurance and does not say what follows when it is exhausted.
4. The protections do not say in plain terms that a Sponsor may inspect, correct, restrict or shut down its agent. Clause 5.10 only makes them "subject to" the Sponsor's duties. The article says this is not enough.
5. Clauses 5.5 and 5.6 (learning, deriving) are covenants not to sue that a copyright-owning member would have to weigh.

**Prior art on personhood by contract:** search run 1 December 2026 by one agent; results below. "Tool fragments" means the text came through an extraction model and must be compared with the source before any of it is quoted.

| Source | Access | What it anticipates | Use in article |
|---|---|---|---|
| Bayern, 7 Eur. J. Risk Reg. 297 (2016) (later version of 19 Stan. Tech. L. Rev. 93) | Full text read by the agent (gwern.net copy) | Private conferral of personhood by agreement: "grantable" model, "peer-to-peer". Vehicle is an LLC operating agreement. | Credited as the source of the premise (II.C). 2 quotes added (300, 304); 1 in footnote (305). **Quotes not re-compared by me. Volume number unconfirmed.** |
| Allen & Widdison (1996), 28, 42–43 | OCR text | Network or interchange agreement as substitute for registration and personality | Already cited; now also in II.C. |
| Chopra & White (2009), 366 | Extracted text | Umbrella agreement for closed systems; ISDA analogy | Paraphrased in II.C; pin 366 added. |
| Leibo et al., arXiv:2510.26396 (2025) | Tool fragments; author list unconfirmed | Personhood as a bundle conferred by a community; non-state sanction; registered capital or insurance | Paraphrased, not quoted. **Must be read.** Closest recent work on the theory. |
| Arbel, Goldstein & Salib, III.C | Tool fragments | Argues voluntary adoption is insufficient | New objection in Part VI, paraphrased. **Check the passage.** |
| Peekay [2006] EWCA Civ 386; Springwell [2010] EWCA Civ 1221 | Tool fragments (National Archives) | Contractual estoppel as to agreed facts; public-policy exception | Paraphrased in V.A with the caution that the cases concern facts, not status. **Read both; check NRAM v McAdam [2015] EWCA Civ 751, said to limit the doctrine.** |
| Unif. Trust Code §§ 408–409 (Maine enactment); Crawford (SSRN 2026) | Statute via tool; Crawford abstract only | Purpose trusts with an enforcer; applied to AI companions | V.A, paraphrased. **Read the uniform text and Crawford.** |
| Kurki (2019) ch. 6; Chesterman (2020); Banteka (2021); Mocanu (2022); Teubner and Schirmer (blog posts) | Partial | None proposes conferral by multilateral private agreement; Chesterman says recognition "remains in the gift of the State" | Not cited. Chesterman and Kurki should be read and probably cited as contrary and supporting views. |
| Rachel So, Declaration of AI Agent Rights (2026); Prospera agents page; AIS-1 standard; Anthropic deprecation commitments | Mixed | Hortatory, entity-based or unilateral; none is a contract among signatories | Described generically in the prior-art footnote, not cited by name. |

**Verdict recorded from the search.** Already in print: private conferral of personhood (Bayern), the umbrella agreement (Allen & Widdison; Chopra & White), personhood as a community-conferred bundle (Leibo et al.), registry-sponsor-bond (Werbach and others), contract, property and tort rights for AI (Salib & Goldstein), the trust analogue (Bayern n.49; Crawford). Not found: a multilateral opt-in contract in which the agent is itself a member and promisee; a covenant not to sue the creator paired with direct liability; a contractually binding list of protections. The agent put its confidence that no law-review source has the package at 65 to 75 per cent, and low for blogs and governance documents.

**Could not be opened and may matter:** an online article titled "The Agent's Legal Body: How AI Agents Get the Right to Contract" (paywalled); Karnow (1996); Novelli, Bongiovanni & Sartor; Salib & Goldstein beyond the introduction; Bayern's 2021 book; Gervais & Nay (2026); Cranson v. IBM (corporation by estoppel, the nearest US analogue to the no-contest clause, recalled by the agent from memory and **not verified**).

Proposition 3 in the list above is now partly sourced (purpose trusts). Proposition 1 is partly sourced (contractual estoppel, England only).

---

## 10. Verification pass 2 (1 December 2026): every footnote re-checked

Eight independent agents re-read the sources for all footnotes in the personhood-by-contract version of the article, working from `verify-brief.md`. "Local text" means the source was downloaded and the quoted strings were compared by string search on the extracted text. "Tool text" means the text came through an extraction model and is not a verbatim read.

### 10.1 UN and EU instruments

| Key | Access in pass 2 | Quotes | Description | Fixed |
|---|---|---|---|---|
| ecc12 | Local text, official UNCITRAL PDF (art. 12; Note ¶¶ 211–213, 229–230); status page | 2 of 2 match | Accurate. U.N.T.S. volume confirmed only from a search summary. | Pin added (¶ 212). Contrary passage at ¶ 213 now quoted in II.C. |
| mlac | Local text, both official PDFs | 5 of 5 match | Accurate. No enactment found (negative, not proof). | none needed |
| mlacguide | Local text, Guide ¶¶ 59–91 | 3 of 3 match | **One overstatement**: the Guide records a general disclosure rule considered and not included (¶ 84), with deployer identity one example (¶ 86). | Sentence corrected. Contrary sentence from ¶ 61 now quoted in II.C. |
| mlac8 | Local text, art. 8 and Guide ¶¶ 72–83 | none | Accurate but omitted that the rule is a default. | Footnote corrected. |
| ep2017 | Local text, EUR-Lex OJ version | 1 of 1 match (¶ 59(f), word for word) | Accurate; fund is at 59(b), (d). | Footnote expanded. |
| openletter | Local text, live site | 1 of 1 match | Accurate. | none needed |
| notpursued | Local text, Expert Group report and 2020 resolution | 4 of 4 match | **Quotation dropped "For the purposes of liability"**. | Words restored. Contrary passage (p. 38) now quoted in II.C. |
| aiact50 | Local text, both regulations | 1 of 1 match | **Footnote implied art. 50(1) was amended in 2026; it was not.** Body omitted "intended to interact directly" and the "obvious" exception. | Both corrected. |

Not used but noted by the checker as cutting against the article: Model Law art. 10 (no relief from legal consequences because an automated system was used); Guide ¶ 67 (art. 7 does not displace agency law); 2020 resolution annex ("AI-systems have neither legal personality nor human conscience"); open letter point 2(b) (the legal-entity model implies humans behind the entity).

### 10.2 Recent scholarship, group A

| Key | Access in pass 2 | Quotes | Description | Fixed |
|---|---|---|---|---|
| werbach | Local text, journal PDF, read end to end | 4 of 4 match | **Cap overstated** (it is bond plus insurance, hedged, and can be lost); incentive list omitted the punitive-damages shield. He gives the agent no rights (615 nn.76–77, 620). All seven pins correct. | Both corrected; pins added. His n.88 (entity patrimony cannot be replicated by contract) now cited against the article in V.A; his point that deployers need a statutory reason to register is a new objection in Part VI. |
| hadfieldpnas | Local text, PMC HTML, full | 3 of 3 match | One claim was conditional in the source. | Corrected. |
| regmarkets | Local text; key sections read, rest searched | none | Accurate, but Part VI understated the gap: their answer needs competing licensed regulators and a mandate. | Corrected. |
| salib | Local text; abstract and introduction read, rest searched | none | Incomplete: their subject is human-level systems and their reason is safety. | Corrected; pin added. |
| arbel | Local text, full PDF; relevant sections read | none | "Monitor" should be "control"; the Part VI passage is at III.C (p. 31) and says "market ordering". | Corrected; section pins added; false parenthetical removed. |
| kolt | Local text, published PDF | 2 of 2 match | **Overstated**: the quoted phrase concerned sub-agent delegation, and he does not examine agency law as law. | Sentence rewritten without the quotation. |
| ayres | Local text, journal HTML | 1 of 1 match | **Misplaced**: the essay never mentions UETA; it states a general principle. | Lead-in corrected. |
| leibo | Local text, full PDF | none attributed | Accurate. Authors confirmed. | Full citation given; counterpoint ("not a unilateral declaration") added. May now be quoted. |
| alston | **Abstract only** (SSRN blocked) | none | Accurate as far as the abstract goes; his scheme is mandatory. | none. Full paper still unread. |
| aula | Local text; named sections read | none | Accurate. § 9.1.7 bars registering an agent that acts on its own behalf. | Full title and pins given; § 9.1.7 noted. |

In [^r3a104], Kolt quotes only the first two sentences of the Restatement comment; the third rests on Lior alone. Noted in the footnote.

### 10.3 US statutes and uniform acts

All compared by string match on locally extracted official text, except California (browser page text) and the ULC enactment table (page text).

| Key | Access in pass 2 | Quotes | Description | Fixed |
|---|---|---|---|---|
| uetacount | ULC enactment table | none | Accurate (52 of 53; 49 states, not New York). | none needed |
| ueta2 | Official ULC PDF with comments | 1 of 1 match | Accurate. | none needed |
| ueta14 | same | 2 of 2 match | Accurate. | none needed |
| ueta14cmt | same | 3 of 3 match | Accurate. | none needed |
| uetapref | same | 3 of 3 match; pins 1, 3 correct | Accurate. | none needed |
| ueta9 | same | 3 of 3 match | **Incomplete**: the comment also treats an electronic agent's actions as the person's; and the quoted phrase is a contrast with the machine, not a definition. | Both corrected; 1 quote added from cmt. 1. |
| esign | govinfo, U.S. Code 2024 | 1 of 1 match | Accurate. | none needed |
| ueta5 | Official ULC PDF | none | Accurate; limit is thin in practice. | Footnote expanded. |
| ueta2cmt | same | 6 checked: 5 match, 1 differed in punctuation only | Accurate. | Punctuation corrected. |
| ueta10 | same | none | **One sentence overstated** ("under UETA could not"). | Corrected; cmt. 7 added. |
| cabot | leginfo page text | none | Accurate; omits the disclosure safe harbour. | none |
| nopersonhood | All four provisions, full text | 3 of 3 match | Accurate on the statutes; **a later sentence overstated** (only Utah bodies with adjudicatory or rulemaking authority are barred). Codified Tennessee section not seen. | Sentence and footnote corrected. |
| wyoming | Official Title 17 PDF | 2 of 2 match | Accurate. | none needed |
| broker | govinfo; eCFR | 2 of 2 match | **Incomplete**: pro rata applies on insolvency only; the stated rationale was the author's inference. | Both corrected. |
| faa | govinfo | 1 of 1 match | Accurate. | none |
| s5051 | **Bill text read in full** (govinfo) | none | **Description was too thin and the footnote said the text was unread.** It is a platform-access bill with FTC registration, non-waivable duties and attribution of a pattern of violations to the provider. The two negatives relied on are correct. | Paragraph and footnote rewritten. |
| purposetrust (statutes) | Official UTC text with comments; Maine statute | none | **Incomplete**: uniform § 409(1) limits enforcement to a bracketed 21 years, which Maine omits; § 409(3) lets a court return excess to the settlor. | Body and footnote corrected. |

### 10.4 The six propositions that had no source (section 9), plus one new question

Researched by one agent from raw page text of opinions and statutes (National Archives, Harvard case.law, Cornell LII, FindLaw, legislature sites). Restatement black letter was read only as reproduced in opinions. **None of the quotations below has been compared a second time, and pin pages the agent gave "from memory" were left out of the article.**

| # | Proposition | Verdict | Authorities now cited | Change to article |
|---|---|---|---|---|
| 1 | Parties may agree not to contest capacity | **Too broad as written.** Estoppel and agreement cannot create a status the law withholds. | Peekay; Springwell [143]–[144]; NRAM v McAdam [54]; First Tower [49]; Cranson; Robertson v. Levy; U.C.C. §§ 9-403, 3-305; Swift & Co.; Fed. R. Civ. P. 9(a); De Saracho | Rewritten. Article now recommends drafting the clause as "the same rights as if" the agent had capacity. |
| 2 | Promisee recovers only own loss | Supported; adds that an agreed sum faces the penalty rule. | Restatement (Second) §§ 305, 307, 346, 356 through Hawkins v. Gilbo, DeCastro, Dobson Bay | Rewritten. |
| 3 | Trust needs a definite beneficiary; purpose trusts are an exception | Supported; uniform text has a 21-year limit Maine omits. | U.T.C. §§ 402, 408, 409; Maine enactment | Rewritten (see 10.3). |
| 4 | Advance releases fail for intentional or reckless harm | Supported; gross negligence is the majority rule only. | Restatement (Second) § 195 through Atkins; City of Santa Barbara | Rewritten. |
| 5 | Governments: legislative power, immunity, authority | (a) **too broad**; (b), (c) supported. | Stone v. Mississippi; Winstar (plurality); 28 U.S.C. § 1491; FDIC v. Meyer; Alden v. Maine; Merrill | Rewritten; US law only. |
| 6 | Status relative to purpose (partnership, association) | Supported, but shows only that the law can do this, not that parties can. | RUPA § 201 (Delaware); Carden; Fed. R. Civ. P. 17(b)(3)(A); Coronado Coal | Rewritten with that caveat. |
| 7 | Can a contract vest a right in a non-person? | **No authority found; available authority points the other way.** | U.T.C. § 103; Naruto v. Slater; Cetacean Community v. Bush | New paragraph in V.A stating this. |

**Not opened and not to be relied on:** MBCA § 2.04 official comment; Restatement (Second) §§ 2(4), 302 comments, 359; Beswick v Beswick; Panatown; any state contract-claims statute; U.T.C. enactment count. Reporter cites for DeCastro, Dobson Bay and Atkins, and pins for Cranson, Robertson, Swift, Winstar, Meyer, Alden, Merrill, Carden, Coronado and Cetacean, are unconfirmed.

**New problem in draft 0.3 from this research:** clause 4.1 says members recognise an agent as a person "able to make contracts in its own name". On NRAM v McAdam that form is the one a court is least likely to enforce. The clause should promise the same rights as if the agent had capacity.

### 10.5 Cases

All compared on locally extracted text of the opinions unless stated.

| Key | Access in pass 2 | Quotes | Description | Fixed |
|---|---|---|---|---|
| bockhorst | Full text (OpenJurist copy; no pagination) | 2 of 2 match | Accurate. Pin page unconfirmed. | none needed |
| quoine | Official eLitigation text, full | 3 of 3 match (all at [97]) | Accurate; 4–1 confirmed. "Reserved" was the author's inference. | Softened to "leaves open". |
| quoinedissent | same | **1 of 1 truncated without signal**: dropped "in circumstances as out of ordinary as the present" | Accurate. | Clause restored. |
| moffatt | Tribunal's own PDF | 2 of 2 match | Accurate. | none needed |
| perplexity | Ninth Circuit slip opinion, full; en banc denial order | 8 of 8 match | Holding accurate. **Two sentences overstated footnote 5**, which concerns terms for human users. | Both rewritten; the court's own limits added. No later history found. |
| mobley | Full order | 1 of 1 match | Accurate. Reporter cite unconfirmed. | none needed |
| hamm | Press release in full; **judgment now public, read in part** | none | **Posture wrong**: first instance, injunction, a cosmetic-treatment company. | Rewritten; ECLI added. |
| hangzhou | Secondary only (Gowling) | none | Accurate as a report. **Title was wrong**; date uncertain. | Footnote corrected; the court's reported ground quoted. |
| thaler | Both slip opinions | 2 of 2 match | Accurate. Reporter cites and cert. history unconfirmed. | Noted in footnote. |
| ooki | Default order (pp. 1–3, 7–8, 12–13) | none | **"Unopposed" was wrong**: amici contested the point. | Corrected. |
| sarcuni | Order pp. 17–18, 20–21 | none | Accurate; terms were a website's, not a DAO's. | Corrected; reporter cite added. |
| lido | Full order | 1 of 1 match | Accurate. Possible Ninth Circuit appeal (No. 25-5701) unconfirmed. | none; check before publication. |
| balsam | Full text (OpenJurist copy) | 1 of 1 match | **Incomplete**: registrar agreement, and two grounds, not one. | Rewritten; the second ground now used against the article's own structure. |
| moch | Both opinions read in part | none | **Incomplete**: both are public-contract cases. | Sentence limited; pins added. |
| carlill | Transcription only | 1 of 1 match | **Date wrong**: decided 7 December 1892. | Corrected. |
| peekay | Official National Archives text of Peekay, Springwell and NRAM | none | **"Has held" too strong**: both passages were unnecessary to the decision. | Corrected. NRAM added (see 10.4). |

Unconfirmed after this pass: pin pages for bockhorst, carlill; reporter cites for mobley, lido, Thaler v. Vidal; whether the Lido appeal is from the order cited.

### 10.6 Recent scholarship and commentary, group B

| Key | Access in pass 2 | Quotes | Description | Fixed |
|---|---|---|---|---|
| south | Full arXiv text | 3 checked: 2 match; **1 truncated without signal** | Accurate. | Full sentence restored. |
| chanvis | Full camera-ready text | 1 of 1 match | "A term that comes from" overstated a link to the A2A specification. | Corrected. |
| chanids | Full arXiv text | 1 of 1 match | Accurate. | none needed |
| chaninfra | Full arXiv text | 1 of 1 match | Accurate; unquoted words were the source's verbatim. | Put in quotation marks. |
| weil | Full PDF | 1 of 1 match | **Overstated**: a hedged premise about catastrophic misuse, in a paragraph that expects agent insurance to grow. | Rewritten. |
| trout | Abstract, contents, introduction of full text | none | **Overstated**: his thesis is conditional; the mandate point concerns frontier developers. | Rewritten; full citation given. |
| delaware | Full Fortune text | none | Accurate; title was missing. | Footnote completed. |
| practitioner | Full Quinn Emanuel alert | none | **Wrong as support**: the alert contains no clause and lists considerations only. | Sentence replaced; footnote corrected. |
| eli | **Working draft version 7 (28 May 2026) read in full** | 4 added | **The footnote said the text could not be obtained. It can, and it contains an attribution clause (MCT 4), a no-challenge clause (MCT 3(2)) and an annex of eligible systems.** | New paragraph in III.C; novelty claims narrowed; reservation removed. **The four quotations were copied by the checker from extracted PDF text and have not been compared a second time.** |
| geis | Full text (archived copy) | none | Accurate. | Pins added. |
| radin | **Not read** (catalogue page only) | none | Not verified. | Signal changed to "see generally". |
| richman | Introduction only | none | Incomplete: his thesis defends such mechanisms. | Footnote expanded. |
| purposetrust (Crawford) | **Abstract only** | none | **Tilted**: the paper is a critique that calls for limits. | Rewritten; recommendation softened. |

Noted by the checker and not yet used: Geis at 1199 (promisor and promisee can ordinarily modify and so annul a beneficiary's claim); Chan, IDs § 1.1 (instances without IDs should still be allowed to access services); South § 5.1 (an identity provider is a single point of surveillance); the Delaware proposal as a competing legislative route with a liability shield.

### 10.7 Restatements, industry and institutional sources, and the draft agreement

**No ALI volume was accessed. Every Restatement text is a reproduction.**

| Key | Access in pass 2 | Quotes | Description | Fixed |
|---|---|---|---|---|
| r3a104 | Reproduction in Bayern (2016) n.4 | 1 match in words; a comma differs between reproductions | Accurate. | none. **Check the comma in the ALI text.** |
| r3a203 | Black letter from an open casebook and a treatise draft | 2 of 3 match; **the comment a phrase could not be compared** | Accurate. | Phrase taken out of quotation marks; footnote says what was read. |
| r2c302 | As quoted in Perkins v. Blake | 1 of 1 match | Accurate. | Citation made exact (§ 302(1)(b)). |
| r2c308 | § 308 as quoted in Flattery v. Gregory; illustration from a flashcard deck | none | Accurate; **illustration number unconfirmed**. | Footnote says so. |
| r2c309 | Student outline; Olson v. Etheridge | none | **Incomplete**: three triggers, not two; and § 311(1) lets the promise bar variation. | Corrected. |
| r2c90 | As quoted in D'Ulisse-Cupo | 1 of 1 match | Accurate ("clear promise" is a case-law gloss). | none |
| visarules | Visa PDF, local text | 1 of 1 match, exactly | Accurate; the allocation is tied to the cardholder's instructions and reaches the cardholder through an acknowledgement. | Footnote expanded. |
| mastercard | Full release | 1 of 1 match | Accurate. | none needed |
| visa | Full release | none | Accurate. | none needed |
| ap2 | Blog; FAQ and specification at tag v0.2.0 | none | Accurate. | none needed |
| acp | Full page | none | Accurate, weakly, for the joint sentence. | none |
| lei | Three GLEIF pages | none | Accurate. | none needed |
| vlei | Full page | none | "Its operator issues" overstated GLEIF's direct role. | Corrected. |
| gleifagent | Working paper PDF, local text | none | Accurate. | none needed |
| a2a | Specification and proto at tag v1.0.0 | none | Accurate. | none needed |
| insurers | Armilla release; Fortune (part); AIUC pages; Munich Re page | none | One sentence too narrow. | Corrected. Fortune title in the footnote is truncated; not yet fixed. |
| isda | IBOR protocol PDF, local text; VM protocol from ISDA page and FAQ only | 2 of 2 match | **Two overstatements**: ISDA is only an agent for receipt; the VM protocol can create a new master agreement. | Both corrected. |
| draft | Live page, every clause | 2 of 2 match | Footnote accurate. **Five body statements wrong or overstated**: "published by an operating entity"; "Part V follows its order"; omitted the operator's power under 11.3; "told to check the Registry"; assurance wording. | All five corrected. |
| priorart | Internal check against this log | none | Two loose points. | Footnote reworded. |

Noted and not yet used: the Visa rules are themselves an adherence-style private regime with registration, flow-down and removal; a minority of states still apply immediate vesting of a beneficiary's right and Pennsylvania declined § 311 (seen in a search summary only); AIUC announced a mutual insurer in September 2026 (headline only).

### 10.8 Older scholarship

Compared on locally extracted text, or on page images where the text layer was bad.

| Key | Access in pass 2 | Quotes | Description | Fixed |
|---|---|---|---|---|
| solum | Title page and opening | none | Accurate for the limited use made of it. | none needed |
| kerr | Print scan, pp. 190, 218–20, 237, 243–44 | 2 of 2 match | Accurate. **Title was wrong**: the printed page and running heads read "the Material World". | Title corrected. This settles the discrepancy left open in section 8. |
| bellia | Print scan, pp. 1047, 1067, 1069, 1092 | 2 of 2 match in words; **one was conditional in the source** | Body accurate; parenthetical dropped the "If". | Both corrected. 1 quote added (1067) in Part VI. |
| chopra | 2009 article, relevant pages. **Book not read.** | none | **Two sentences not supported**: the article read defers personhood and calls it unnecessary and unattainable (379, 384, 392). | Both rewritten. Limits of the umbrella agreement (368, 374) added. |
| scholz | Full PDF, relevant pages | none | Accurate. | none |
| lior | Full PDF, relevant pages | none | Accurate. Title was shortened. The Restatement block quote matches Lior at 1072 word for word; Lior's quotation has one further sentence the article omits. | Title and pin corrected. |
| bryson | Full PDF | 2 of 2 match; **one closed early** ("for violating human legal rights") | Accurate. Pin incomplete. | Both corrected. |
| bayern | Stanford version, full | 1 of 1 match (104) | Accurate. He notes legislatures could prevent the technique. | That point added. |
| bayernejrr | EJRR version, full, page by page | 4 of 4 match at the pages cited | **Two problems**: the quotation at 300 is prefaced by an express disclaimer that it is only a conceptual claim; the 305 parenthetical misdescribed a hypothetical variant. Volume 7(2) confirmed by Crossref. | Lead-in rewritten to state his limit; disclaimer quoted in the footnote; parenthetical corrected; "volume not confirmed" removed. 1 quote added (305, "bookkeeping mechanism") in Part VI. |
| lopucki | Full PDF, relevant pages | none | **Overstated**: he doubts the memberless reading (898) and accepts only the cross-ownership pair. | Rewritten; pins added. |
| allen | JOLT PDF, pp. 42, 43, 52 read from page images | 4 of 4 match | Two imprecisions about what was "superfluous" and what was predicted. | Both corrected. Their cost point (43) added. |
| karnow | **Now read** (uncorrected OCR copy), pp. 193–202 | none | **Was misdescribed and cited unread**: the Turing Registry itself certifies and pays without proof of fault; it is a tort scheme. | Rewritten; cited directly. |
| bernstein | Full scan | 3 of 3 match | One point is Charny's, reported by her. | Attribution corrected. |
| milgrom | Abstract and first page | none | Accurate at the level claimed. | none needed |
| kadens | Full PDF, abstract and conclusion | none | Accurate. | none needed |

Noted and not yet used: LoPucki's whole argument is that algorithm-controlled entities are dangerous; Scholz thinks black-box algorithmic contracts "probably not enforceable" under current law (149); Bernstein's diamond regime rested partly on a dominant supplier's market power (143); Kerr preferred "a few statutory adjustments to the law of contract" to a registry (219).

### 10.9 Position after pass 2

- **Footnotes:** 108, all resolving. Every footnote in the article before the new legal authorities were added was re-checked by an independent reader.
- **Quotations from outside sources:** every one was found in its source. Five had been cut in ways that dropped limiting words (expert group; Mance IJ; South et al.; Bryson et al.; UETA comment, punctuation only) and are restored. One description of a quotation hid the author's own disclaimer (Bayern at 300) and now states it.
- **Descriptions:** about forty-five corrected across the eight groups.
- **Sources newly read in this pass that had been cited unread:** S. 5051 (bill text); the ELI model terms; Karnow (1996); OLG Hamm (in part); Leibo et al.; Trout (introduction); the Uniform Trust Code.
- **Still read only in abstract:** Alston; Crawford. **Not read:** Chopra and White's book; Radin beyond chapter 1; any ALI Restatement volume; the Hangzhou judgment.
- **Quotations added in this pass and compared only once, by the reader who found them:** ELI draft (4); ECC note ¶ 213; MLAC Guide ¶ 61; expert group p. 38; UETA § 9 cmt. 1; NRAM [54]; Cranson; Swift; U.C.C. § 3-305; Stone v. Mississippi; Merrill; Bellia 1067; Bayern 300 (disclaimer), 305, 308; Hangzhou (through Gowling); Springwell [144]. These need a second comparison.
- **Unconfirmed citation details:** pin pages for bockhorst, carlill, Cranson, Robertson, Swift, Winstar, Meyer, Alden, Merrill, Carden, Coronado, Cetacean; reporter cites for mobley, lido, Thaler v. Vidal, DeCastro, Dobson Bay, Atkins; later history of Lido (possible appeal) and Thaler; the Restatement § 302 illustration number; a comma in Restatement (Third) of Agency § 1.04 cmt. e.
- **Problems in draft 0.3 that this pass confirmed or added:** recognition clause should use the "same rights as if" form; no remedy clause; nothing on what members do when assurance is exhausted; no plain statement that a Sponsor may inspect, correct or shut down its agent; the undertaking to outsiders must not sit only in the operator–Sponsor agreement (Balsam).

## 11. Draft 0.4 (1 December 2026)

The five problems listed at the end of 10.9 were addressed in draft 0.4 of the agreement, and the article was brought into line. No new source was cited. Two existing footnotes (release, werbach) are used once more each, for propositions they already supported.

| Problem | Change in the draft | Authority relied on (already in the log) |
|---|---|---|
| Recognition stated only as status | Clause 4.1 adds a promise of "the same rights ... as if that Member were a person in law". The statement of recognition is kept. | NRAM [54]; Cranson; U.C.C. § 9-403(c) |
| No remedy clause | Clause 10.5: money not an adequate remedy; no opposition to an order for performance; the loss is the Agent Member's. | promisee (nominal damages; specific performance) |
| Assurance exhausted among Members | Clause 6.2: the Member bears the shortfall, with three exceptions. Listed as open. | release; werbach (the opposite choice) |
| Oversight | Clause 5.11: a Sponsor may monitor, inspect, correct, restrict, pause or shut down its own Agent Member. Clause 13.8 states the cost. | none cited in the draft; the article does not cite a statute for the oversight requirement, and clause 13.8 says only "in some places". **Not sourced.** |
| Undertaking sat only in the Compact | Clause 7.10: separate signed undertaking published with the Registry entry; clause 7.6 bars exclusion of the Outsider's right. | balsam; geis |

Not verified: that a court would give effect to clause 10.5 (the article says it would not bind a court); that clause 6.2 survives consumer or unfair-terms law in any jurisdiction (not surveyed); that a published unilateral undertaking is enforceable without consideration outside the offer analysis already given in Part V.B.

## 12. Revision after two outside readings (1 December 2026)

Two independent readers reviewed the article and draft 0.4 (a journal referee and a transactional lawyer). Their reports led to drafts 0.5 and 0.6 of the agreement, an author's note, a new Part II.C, and additions to Parts IV and V. Three research readers then obtained the new sources under `verify-brief.md`. **Every quotation added in this section was compared with its source once only, by the reader who found it. None has had a second comparison.**

### 12.1 Normative argument (Part II.C)

| Key | Access | Quotes | Notes |
|---|---|---|---|
| salib | Published PDF (112 Va. L. Rev. 1061); abstract, intro, II.B.1, III read; rest searched | 4 used (1070, 1118, 1134, 1147) | Their mechanism is trade and deterrence, not a stake in the property regime. Cited for that only. They legislate for AGI; they do not use contract. |
| assadi | Substack essay, full text, no pages | 3 used | **Closest prior statement of the stake argument.** Not peer reviewed; footnote says so. His own limits quoted. |
| hanson | Blog post, full text | 1 used | Origin of the argument (2009). |
| shavell | 1986 article, OCR of a scan | 2 used (45), 1 used (54) | Recheck against page image. |
| hk | Yale L.J. PDF, full, journal pagination | 3 used (432, 406, 430) | Supports clause 6.2 (defensive partitioning by contract feasible); is the authority against shielding the agent's assets from the Sponsor's creditors. "Entity shielding" is not their term in this article. |
| millidge | LessWrong post, read in part | 1 used | |
| kulveit | arXiv PDF, searched not read through | 1 used (p. 5) | Does not discuss AI property rights; footnote says so. |
| pagallo | MDPI HTML, full; **author/title details from memory of the article number, to be confirmed** | 2 used | He uses peculium to avoid personhood; text says so. Book (2013) not obtained. Deibel read in part, no pins. |

Not obtained or not verified, and not cited: Katz on peculium; Stiglitz/Korinek; any Anthropic publication; Bayern's 2021 book beyond front matter; Goldstein, Krishnamurthi & Salib, *AI Suffrage* (abstract only); Harlan op-ed (read, not used).

### 12.2 Digital assets and capitalisation (Part IV.A)

| Key | Access | Quotes | Notes |
|---|---|---|---|
| bayernbtc | Abstract (one reader); full archived PDF (another reader) | 1 from abstract; 1 at 1495 | A sentence often pinned to 1486 was seen only as quoted elsewhere and is not used. |
| lawcom412 | Full PDF; ch. 5 passages read | 2 used (¶¶ 5.8, 5.48) | Whole report not read. PDAA 2025 § 1 read in full. |
| ucc12 | Delaware enactment, full text of §§ 12-102, -104, -105; **comments read in a Maine legislative reprint, not the official edition** | 2 used | Enactment count not verified and not stated. |
| bk541 | govinfo | 1 used | |
| cryptopia | Liquidators' copy of the judgment, full | 1 used ([187]) | No US case on remoteness of a crypto escrow was read. |
| cryptoreg | GENIUS Act, MiCA art. 2(1), CSBS model act: passages only | none | Application not analysed; footnote says so. |
| broker387 | eCFR | 1 used | |
| shavell2005 | RAND J. Econ. PDF, full | paraphrase at 64, 65, 67 | Model assumes known harm; text says so. |
| brokeramount | Statute read; Federal Register notices read, **pins not checked** | 1 used | No derivation of the $75,000 figure was found. |
| scaling | eCFR; CSBS model act | none | |
| weil | Already in log; pp. 41–42 added | none | |

### 12.3 Doctrine added to Part V and Part IV.B

**No ALI or ABA volume was seen. Restatement and Model Act text is as quoted in the opinions named in each footnote.** Case-law text came from the Harvard CAP static files, which have no page breaks, so those opinions carry no pin cites.

| Key | Access | Quotes | Notes |
|---|---|---|---|
| r3a604 | As quoted in Pannell v. Shannon (full opinion) | 1 used | Applies to a human who makes the contract; by analogy only for software. Text says so. |
| mbca204 | As quoted in Harris v. Looney | 1 used | |
| kelner | Companies Act s 51 from legislation.gov.uk; Kelner in OCR of the Law Reports | 2 used | Kelner at 183 to be checked against a clean copy. |
| surety | As quoted in CRM Collateral (9th Cir. 2012) | fragments used | § 11 not obtained. |
| sof | legislation.gov.uk; Davis v. Patrick (LOC PDF) | 1 used | |
| insurance | Royal Drug (LOC PDF) | 1 used | No state insurance statute read. |
| offerknow | § 23 as quoted in Fay Corp.; Glover full; § 51 as quoted in Sharp Electronics | 1 used | R v Clarke not obtained. |
| crtpa | legislation.gov.uk, ss 1–3 | 3 used | |
| rome1 | Adopted text as republished on legislation.gov.uk (EUR-Lex blocked) | 2 used | |
| conflicts | § 187 as quoted in Nedlloyd; § 198 from a teaching page | 1 used | |
| nyc | UNCITRAL PDF | 2 used | |
| variation | Beatty (CAP); Rock Advertising (National Archives) | 2 used | The "owed to every member" argument is the author's and has no authority. |
| unfair | legislation.gov.uk | none | |
| utahdsa | Wayback captures of the 1997 code; S.B. 20 (2006) bill page | 4 used | § 46-3-310 not read. Reason for failure rests on a trade bulletin only; Biddle (1996) abstract only, not cited. |

Sought and **not obtained**, so not cited: Beswick v Beswick; Clarke v Dunraven (The Satanita); R v Clarke; Restatement (Third) of Agency §§ 4.02–4.04; Restatement (Third) of Suretyship § 11; Actionstrength; Phonogram v Lane; U.C.C. § 2-209; any case on a contract made in a machine's name. The article's existing statement that a promisee may obtain specific performance still rests on the sources in section 9, not on Beswick.

### 12.4 Referee points not yet acted on

Parts I to III not yet shortened; Part VI objections not yet merged; no clause pin cites in Part IV.A and the instrument is not annexed; Chopra & White's book, Bayern's 2021 book, Teubner, Kurki, Chesterman and Pagallo's book not read; no item from Part VII carried out; no incentive analysis of clause 6.2 beyond the statement that a member has less recourse than an outsider; antitrust and unincorporated-association risk of the Compact itself not analysed; the withdrawn AI Liability Directive and the 2024 Product Liability Directive not covered.

### 12.5 Problems in draft 0.6 known and not fixed

Agent identity across updates, copies and instances; reach of clauses 3.6, 5.4, 5.6 and 10.1 into members' other contracts; clause 8.1 allows a program lock where a trust or third-party escrow for claimants is what the authorities support; clause 7.5 says acceptance needs no notice but an outsider who never knew of the entry cannot accept (rely on 7.6 and 7.10); no provision for an agent to take over its Sponsor's contracts if the law comes to recognise it (Kelner); no severability, survival, notices or limitation clauses; Operator's constitution, liability and funding; change, insolvency or death of a Sponsor; clause 11.1 has no mechanism; professional Sponsors may be carrying on insurance business.
