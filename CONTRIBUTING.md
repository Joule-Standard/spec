# Contributing to the Joule Standard

This document is meant to be attacked, forked, and improved. If you're here to poke a hole in it, you're using it correctly.

## The spirit of this project

The Joule Standard is designed so that no single party — including its authors — can ever control it. That principle applies to this repository too. There is no committee whose approval you need to fork this work; the [CC BY-SA 4.0 licence](LICENSE) exists precisely so you don't have to ask. If you disagree with a design decision strongly enough, the correct response is not to open a polite issue and wait — it's to fork the spec, build your version, and let the better design win by adoption. Section 5.3 of the spec calls this "the propagation mechanism," not a failure mode.

That said, most improvements don't need a fork — they need a conversation first. Here's how to have it.

## Ways to contribute

**Find a hole in the design.** The spec has an entire appendix (Appendix A, "Anticipated objections") devoted to attacks the authors already saw coming, and another (Appendix D... err, the open-problems section) listing what's genuinely unsolved. If you have a sharper attack than what's already there, or a fix for something in the open-problems list, open an issue with the tag `design-critique`. Strongest attacks earn a place in Appendix A, credited to you by name if you want it.

**Bring domain expertise the spec is missing.** This document was drafted by someone with a chemical/process engineering background working with an AI collaborator — which means it is confident about thermodynamics and conservation laws, and genuinely under-informed about certain things: securities law in jurisdictions outside New Zealand, grid operations outside the New Zealand/Australian market design, and the practical mechanics of running a metering-authority certification body. If you have that expertise, your review is worth more than most code contributions.

**Propose a federation charter.** Part VI of the spec describes federations writing their own admission rules for minting sources. If you represent (or want to start) an energy co-op, a challenger retailer, a microgrid, or a community energy trust, and you'd draft a charter for your context, open an issue with the tag `federation-charter`. Real charters, even hypothetical ones, stress-test the design faster than more prose does.

**Translate it.** An energy standard that only exists in English isn't a global protocol yet. Translations are enormously welcome — open an issue with the tag `translation` naming the language, so two people don't duplicate the effort.

**Point out where the language is a weapon.** Part of this project's discipline is writing so that no phrase can be quoted out of context to make the project look evasive, deceptive, or naïve. If a sentence anywhere in SPEC.md or MANIFESTO.md reads as a gift to a hostile reader — a regulator, a journalist, a critic — flag it. This is one of the most valuable and least glamorous forms of review.

**Build the reference implementation.** The spec deliberately stays implementation-agnostic on ledger technology (§2.7). If you want to build a working prototype — a permissioned BFT ledger, a proof-of-generation minting service, a wallet — start a new repository, link back here, and open an issue announcing it so it can be listed as a known implementation.

## How to submit a change

1. Open an issue before a pull request for anything substantive — a paragraph of context saves everyone time, and some proposals (anything touching the anti-capture constitution in Part V) need real discussion before a diff makes sense.
2. For wording fixes, typos, or broken links, a pull request directly is fine.
3. Keep SPEC.md and MANIFESTO.md in their separate registers. The spec argues like an engineering standard: precise, hedged, sourced. The manifesto argues like a manifesto. Don't let fire leak into the spec or dry caution leak into the manifesto — that separation is deliberate (see the spec's Part I framing) and protects both documents.
4. If you touch a figure, regenerate the SVG in `assets/figures/` rather than embedding a new image format — the figures are meant to stay lightweight, license-clean, and diffable.
5. Cite sources. This document treats citation as part of its legal and reputational armor (see Appendix A and C) — an uncited claim is a liability, not a rhetorical flourish.

## What we will not merge

- Anything that grants the authors, maintainers, or any single party an issuance interest, founder allocation, or discretionary control over minting. This is not negotiable — see Appendix D. A pull request proposing it will be closed regardless of how it's framed.
- Marketing language that promises price appreciation, "early adopter" advantage, or investment returns. This project is currency infrastructure, not an asset pitch.
- Unattributed claims of fact, especially historical or economic ones. If it's not sourced, it doesn't survive review.

## Code of conduct

Argue about the design as hard as you want. Don't be a jerk about it. The whole point of this project is that good governance survives disagreement without needing a strongman to enforce civility — model that in how you show up here.
