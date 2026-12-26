# Creative work, AI and the law: two case studies

Two **fictional** scenarios, from fashion and visual effects, that map the rights at stake before training a model or publishing an image.

> Study notes, not legal advice. French and EU law. "CPI" is the French Intellectual Property Code.

## Case 1: a fashion house trains a model on its archives

*A house wants to fine-tune an image model on 40 years of sketches, runway photos and campaigns.*

| Material | Law involved | Question to ask |
|---|---|---|
| Designers' sketches | Copyright (CPI, Art. L. 111-1, L. 131-3) | Do the assignments cover this use? |
| Garments | Copyright (CPI, Art. L. 112-2, 14°), design rights (Art. L. 511-1 ff.) | Is the piece original? Is it registered? |
| Photographs | Photographer's copyright | Was the contract limited to one campaign? |
| Models | Image rights (Civil Code, Art. 9), GDPR | Does their consent cover training? |
| Logos | Trade mark law | Does the model reproduce third-party signs? |

**Analysis.** Owning an archive does not mean owning every right in it. An assignment must set out each right transferred, with its extent, purpose, place and duration (Art. L. 131-3). A 1995 contract is unlikely to mention AI training.

For garments, *Cofemel* (CJEU, C-683/17, 2019) is central: a design is protected by copyright if it is original, and aesthetic effect alone is not enough.

**Suggested approach**
1. Sort the archive by rights holder, not by season.
2. Start with pieces whose chain of title is complete.
3. Leave faces out, or get specific consent.
4. Check the licence of the base model.

## Case 2: a VFX studio de-ages an actor

*A studio uses a generative model to make an actor look younger in several shots.*

| Material | Law involved | Question to ask |
|---|---|---|
| Performance | Performers' rights (CPI, Art. L. 212-2, L. 212-3) | Does the written authorisation cover alteration? |
| Face and voice | Image rights, GDPR | Who keeps the scans, and for how long? |
| Reference footage | Producer's rights | Can earlier films be used? |
| Release | AI Act, Art. 50(4) | Must the deepfake be disclosed? |

**Analysis.** Article 50 requires deepfakes to be disclosed. For evidently artistic or fictional works, the disclosure is lighter so that it does not hamper the work. It does not disappear.

**Clauses to include**
- use limited to the named film;
- no reuse of the scans to train another model;
- retention period and deletion;
- the actor's approval of the final result.

## Text and data mining: the basic rule

Article 4 of Directive (EU) 2019/790, implemented in Article L. 122-5-3 CPI, allows mining of lawfully accessible content **unless the rights holder opts out**. For online content, the opt-out must be machine-readable. A studio that wants to opt out should therefore do so technically, not only in its legal notice.

## GDPR: dataset check

- [ ] Purpose defined before collection (Art. 5)
- [ ] Legal basis identified and justified (Art. 6)
- [ ] Special category data flagged (Art. 9)
- [ ] People informed, even when data is collected indirectly (Art. 14)
- [ ] Retention period set
- [ ] Access, objection and erasure workable in practice
- [ ] Impact assessment done where the risk is high (Art. 35)

## Sources

- [French Intellectual Property Code](https://www.legifrance.gouv.fr/codes/texte_lc/LEGITEXT000006069414/)
- [Directive (EU) 2019/790](https://eur-lex.europa.eu/eli/dir/2019/790/oj)
- [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [Regulation (EU) 2024/1689](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
