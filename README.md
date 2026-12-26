# Creative work, AI and the law: two case studies

Two **fictional** scenarios, from fashion and visual effects, that map the rights at stake before training a model or publishing an image.

> Study notes, not legal advice. French and EU law. "CPI" is the French Intellectual Property Code.

## Case 1: a fashion house trains a model on its archives

*A house wants to fine-tune an image model on 40 years of sketches, runway photos and campaigns.*

| Material | Law involved | Question to ask |
|---|---|---|
| Designers' sketches | Copyright (CPI, Art. L. 111-1, L. 131-3) | Do the assignments cover this use? |
| Garments | Copyright (CPI, Art. L. 112-2, 14°), design rights (Art. L. 511-1 ff.) | Is the piece original? Is there a registered or unregistered design right? |
| Photographs | Photographer's copyright | Was the contract limited to one campaign? |
| Models | Image rights (developed by the courts from Civil Code, Art. 9), GDPR | Does their consent cover training? |
| Logos | Trade mark law | Does the model reproduce third-party signs? |

**Analysis.** Owning an archive does not mean owning every right in it. An assignment must set out each right transferred, with its extent, purpose, place and duration (Art. L. 131-3). A 1995 contract is unlikely to mention AI training.

For garments, originality is the deciding question. See the note on *Cofemel* below.

**Suggested approach**
1. Sort the archive by rights holder, not by season.
2. Start with pieces whose chain of title is complete.
3. Leave faces out, or get specific consent.
4. Check the licence of the base model.

## Case 2: a VFX studio de-ages an actor

*A studio uses a generative model to make an actor look younger in several shots.*

| Material | Law involved | Question to ask |
|---|---|---|
| Performance | Performers' moral right to respect for the performance (CPI, Art. L. 212-2); written authorisation for fixing, reproducing and communicating it (Art. L. 212-3) | Does the authorisation cover this use, and does the alteration respect the performance? |
| Face and voice | Image rights, GDPR | Who keeps the scans, and for how long? |
| Reference footage | Producer's rights | Can earlier films be used? |
| Release | AI Act, Art. 50(4) | Must the deepfake be disclosed? |

**Analysis.** Article 50(4) requires deployers to disclose deepfakes. For evidently artistic, creative, satirical or fictional works, the duty is limited to disclosing that such content exists, in a way that does not hamper the display or enjoyment of the work. It does not disappear.

**Clauses to include**
- use limited to the named film;
- no reuse of the scans to train another model;
- retention period and deletion;
- the actor's approval of the final result.

## Note: *Cofemel* and the protection of garments

**The ruling.** In *Cofemel* (CJEU, 12 September 2019, C-683/17), about G-Star jeans, sweatshirts and T-shirts, the Court held that:
- a "work" needs two things: an original subject matter that is its author's own intellectual creation, and the expression of that creation (para. 29);
- originality means free and creative choices that reflect the author's personality (paras 30-31);
- an aesthetic effect is subjective and does not, in itself, make a design a work (paras 53-55);
- design right and copyright can both apply, but only in certain situations (para. 52).

**What came next.** *Mio/konektra* (CJEU, 4 December 2025, C-580/23 and C-795/23) confirmed that applied art meets the same originality test as any other work. The French Cour de cassation applied it on 9 April 2026 (Civ. 1re, no. 25-11.711, unpublished): creativity cannot be presumed, and an aesthetic choice is not enough unless the court explains how it reflects the author's personality.

**What scholars say**

| Author | Position |
|---|---|
| E. Derclaye (2019), on the Advocate General's opinion | Welcomes the attention to utilitarian objects, but disputes that copyright and design law are truly separate |
| J. Cabay, N. Berthold and S. Starc (2022) | Originality should be assessed much more strictly than novelty and individual character, which limits overlap |
| L. Bently, E. Derclaye, C. Sganga and others (2025) | Same test for all works, but applied rigorously; caution about full cumulation |
| A. Trapova (2026), on *Mio/konektra* | Criticises the "recognisability" test for infringement, borrowed from phonogram law |
| S. Sipetas (2026), on fashion after *Mio/konektra* | Brands must identify the specific combination of features that shows their creative choices |

**My reading for the archive case.** The house should document, piece by piece, the choices that are neither technical nor dictated by trend. "It is beautiful" or "it is iconic" will not be enough.

## Text and data mining: the basic rule

Article 4 of Directive (EU) 2019/790, implemented in Article L. 122-5-3, III CPI, allows anyone to mine lawfully accessed works, for any purpose, **unless the author has opted out** in an appropriate manner. Copies must be destroyed once the mining is over.

In French law, the opt-out needs no reasons and can be expressed by any means. For online content, that includes machine-readable means such as metadata, and the terms of use of a website or service (Art. R. 122-28). In practice, a studio should do both: terms of use for the legal position, metadata so that crawlers can detect it.

## GDPR: dataset check

- [ ] Purpose defined before collection (Art. 5(1)(b))
- [ ] Legal basis identified and justified (Art. 6)
- [ ] Special category data flagged (Art. 9)
- [ ] People informed, even when data is collected indirectly (Art. 14)
- [ ] Retention period set (Art. 5(1)(e))
- [ ] Access, erasure and objection workable in practice (Art. 15, 17 and 21)
- [ ] Impact assessment done where the risk is high (Art. 35)

## Sources

- [French Intellectual Property Code](https://www.legifrance.gouv.fr/codes/texte_lc/LEGITEXT000006069414/)
- [Civil Code, Art. 9](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000006419288)
- [*Cofemel*, C-683/17: CJEU press release](https://curia.europa.eu/jcms/jcms/p1_2381011/lt/)
- [*Mio/konektra*, C-580/23 and C-795/23: CJEU press release](https://curia.europa.eu/jcms/jcms/p1_5266973/pl)
- [Cass. 1re civ., 9 April 2026, no. 25-11.711](https://www.legifrance.gouv.fr/juri/id/JURITEXT000053915695)
- E. Derclaye, [Kluwer Copyright Blog, 3 May 2019](https://legalblogs.wolterskluwer.com/copyright-blog/member-states-can-no-longer-require-a-higher-level-of-originality-for-works-of-applied-artdesigns-says-ag-szpunar-in-cofemel/)
- J. Cabay, N. Berthold and S. Starc, [D.A.O.R. 2022/1, no. 141, p. 57](https://orbi.uliege.be/bitstream/2268/322949/1/DAOR2022p57.pdf)
- L. Bently, E. Derclaye, C. Sganga and others, [IIC 2025, vol. 56, p. 798](https://link.springer.com/10.1007/s40319-025-01579-4)
- A. Trapova, [Kluwer Copyright Blog, 17 March 2026](https://legalblogs.wolterskluwer.com/copyright-blog/authors-own-personality-reflected-in-works-of-applied-art-cjeu-rules-on-subsistence-and-infringement-in-miokonektra/)
- S. Sipetas, [JIPLP 2026, vol. 21, no. 5, p. 312](https://academic.oup.com/jiplp/article/21/5/312/8665720)
- [Directive (EU) 2019/790](https://eur-lex.europa.eu/eli/dir/2019/790/oj)
- [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
