# Akan LFG Grammar

A small **Lexical-Functional Grammar (LFG)** fragment for Akan (Twi), a Kwa language of Ghana, written for the [XLE](https://ling.sprachwiss.uni-konstanz.de/pages/xle/) grammar development platform.

It models three phenomena:

1. **Subject clitics** and pro-drop
2. **Tense, aspect and mood (TAM)** marking
3. **Serial verb constructions**

I am a native speaker of Akan, but I acquired it at home rather than through formal study. Writing the grammar was a way to turn my intuitive knowledge of the language into explicit linguistic analysis, and it was a learning curve in both LFG and Akan grammar.

It also showed me that these phenomena interact. For example, the ATR value of a verb stem decides which past-tense suffix is grammatical, so the analysis of vowel harmony has consequences for the tense system built on top of it. It also led me to analyse the subject prefix as a cliticised pronoun rather than as generic agreement.

## Files

| File | Contents |
|---|---|
| `akan.lfg` | The grammar: configuration, phrase-structure rules, templates and lexicon |
| `testsuite.lfg` | 15 grammatical and 5 ungrammatical test sentences |
| `xlerc` | XLE start-up script: loads the grammar and parses the test suite |

## Running it

With [XLE](https://ling.sprachwiss.uni-konstanz.de/pages/xle/) installed, run this from the repository folder:

```bash
xle
```

XLE reads `xlerc`, loads `akan.lfg` and parses every sentence in `testsuite.lfg`. To parse a single sentence:

```
parse {me- kɔ}
```

Morphemes are written as separate tokens with hyphens, e.g. `ɔ- re- kan sika no`.

## 1. Subject clitics

**In Akan.** A subject pronoun directly before the verb cliticises to it and appears as a bound prefix. A full subject NP and the clitic are in complementary distribution: they cannot both fill the subject position.

| | Example | |
|---|---|---|
| ✓ | `me- kɔ` | I go (clitic, no subject NP) |
| ✓ | `Kofi kɔ dan no akyi` | Kofi goes behind the house (NP, no clitic) |
| ✗ | `dua ɛ- hiri` | NP *and* clitic |

**In the grammar.**
- The subject NP is **optional** in the `S` rule. This is simpler than adding a separate subject category.
- When the NP is present, it supplies `SUBJ PRED`, `PERS` and `NUM`.
- When it is absent, the **`Pref` clitic** supplies them: each `Pref` entry sets `SUBJ PRED = 'pro'` with `PERS`, `NUM` and `ANIM`.
- The verb's f-structure is passed up through `VP: ^=!`, so these features reach `SUBJ` either way.
- **Imperatives** (`gyae!`, `sɔre!`) get their subject from the `IMPERATIVE` template instead: `SUBJ PRED = 'pro'`, `PERS = 2`, `ANIM = +`.

## 2. Tense, aspect and mood

**In Akan.** TAM is marked by a prefix and a past-tense suffix:

| Marker | Meaning | Example |
|---|---|---|
| `bɛ-` / `be-` | future | `ɔ- bɛ- hiri` |
| `re-` | progressive | `ɔ- re- kan sika no` |
| `a-` | perfect | |
| `-ee` / `-ɛɛ` | past (choice set by vowel harmony) | `yɛ- kɔ -ɛɛ` |

In a serial verb construction the whole chain is one clause, so it has **one** TAM value. Morphology on a later verb is read relative to the TAM set by the first verb.

**In the grammar.**
- TAM features use **parameterised templates**, e.g. `ASPECT(A) = (^ ASPECT) = A`. A prefix like `bɛ-` simply calls `@FUTURE` and `@INDICATIVE`.
- The `VP` rule marks a verb inside a serial chain with `(^ CONTEXT) = serial`.
- The perfect `a-` and the past suffixes check this with constraining equations (`=c`):
  - **outside** a serial chain, they contribute their normal TAM value;
  - **inside** one, they add no new value and only check that the chain's existing TAM is compatible.
- `-ee` and `-ɛɛ` are separate lexical entries with **identical f-structures**. The difference between them is phonological (vowel harmony), not syntactic.

## 3. Serial verb constructions

**In Akan.** Two or more verbs form a single clause with no connective, roughly "X take Y go Z" = "X takes Y to Z". The verbs share a subject, often share an object, and have one TAM value.

| | Example |
|---|---|
| ✓ | `wo kum akokɔ no noa -ɛɛ` (shared object) |

**In the grammar.** Coordinating two VPs would let each one bring its own subject, object and TAM. Instead, a `VP` can contain an embedded `VP`, with equations that link the two:

| Equation | Effect |
|---|---|
| `(! SUBJ) = (^ SUBJ)`, `(! OBJ) = (^ OBJ)` | The verbs share their subject and object |
| `{ (! ASPECT) (! ASPECT) = (^ ASPECT) \| (! TENSE) (! TENSE) = (^ TENSE) }` | The verbs share tense or aspect |
| `(! CONTEXT) = serial` | Lets the TAM morphology on the embedded verb check, rather than assert, a value |
| `! $ (^ ADJUNCT)` | Stops the embedded VP from being parsed as an ordinary adjunct |
| `(NP: (! OBJ) = !)` | Lets the second verb take its own object, as in "take knife kill chicken" |

Each branch of the tense/aspect disjunction first requires the embedded verb to carry that feature. Without this check, a branch with nothing to share was satisfied vacuously, which produced spurious extra parses.

## Test suite

`testsuite.lfg` has **15 grammatical** sentences covering clitics, pro-drop, determiners, ditransitives, imperatives, TAM and serial verbs. It also has **5 ungrammatical** ones, which the grammar should reject.

**Result (XLE, March 2017 release): all 15 grammatical sentences get exactly one parse, and all 5 ungrammatical sentences get none.**

The ungrammatical sentences:

| Sentence | Why it is ruled out |
|---|---|
| `me- no pɛ` | object before the verb |
| `me- pɛ kɔ` | `pɛ` 'like' needs an object and takes no verb complement |
| `ɔ- kum` | transitive verb with no object |
| `anoma bi ɛ- da dua no ase` | full subject NP *and* subject clitic |
| `dua ɛ- hiri` | full subject NP *and* subject clitic |

## Limitations and next steps

- Some features are declared but not yet used. I added them so the grammar can be extended later.
- **Vowel harmony** is handled by listing `-ee` and `-ɛɛ` separately. A cleaner design would use one shared past-tense entry with an `(^ ATR) =c` check, the same way `CONTEXT =c serial` selects behaviour in the TAM entries.
- **Object drop** is not modelled. Akan allows it in some contexts, but the grammar does not track whether an object is recoverable, so objects are always overt.
