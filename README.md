# The Joule Standard

An open protocol for energy-backed currencies — designed to resist inflation, speculation, and capture. The reference currency built on this protocol is the **joulemark**.

**Money you can redeem for a kilowatt-hour.**

📄 **[Read the specification (SPEC.md)](SPEC.md)** — the engineering document. Eight parts, four appendices: why fiat and Bitcoin both fail, how the coin works, financing without debt, stability without a printing press, an anti-capture constitution, a deployment playbook, values without a ministry, and a list of what's still unsolved.

🔥 **[Read the manifesto (MANIFESTO.md)](MANIFESTO.md)** — the companion essay, "Energy Is Honest." The spec argues in the register of engineering; this is where the argument's anger lives, attributed and sourced.

---

## The one-paragraph version

Every joulemark is a burnable claim on one kilowatt-hour of firm, delivered energy. Coins mint only when a certified meter proves energy was injected into a grid, and burn when energy is delivered against them — so supply always equals deliverable capacity. On top of that sit a financing layer (energy forwards and mutual credit, replacing most debt), a stability layer (a small physically-justified holding fee funding a rule-bound energy reserve), an anti-capture constitution (transparency by physics, separation of powers, and the right to fork), and a values layer that lets communities reward the energy sources they believe in — through markets, never through the mint.

## Why this exists

Fiat money dilutes savers by decree. Bitcoin over-corrected into a fixed-supply speculative vault that burns nation-scale electricity to manufacture trust among strangers it doesn't need to trust. The Joule Standard tries a third way: a currency anchored to something universal, measurable, and physically impossible to counterfeit — energy — with elastic supply, no speculative ceiling, and a written constitution designed to make capture unprofitable rather than merely forbidden.

Nothing in this specification requires new physics or unproven technology. Every component — certified smart meters, nodal electricity pricing, power purchase agreements, mutual-credit clearing, proof-of-stake ledgers — already operates at scale somewhere in the world. What's new is the assembly.

## Status

**v0.3.1 — draft for public comment.** This is a first complete draft, not a finished standard. Appendix D of the spec lists what's genuinely unsolved. Attacks, corrections, and forks are the point — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Repository structure

```
SPEC.md                    the protocol specification, v0.1.0
MANIFESTO.md                "Energy Is Honest" — the companion essay
assets/figures/              six standalone SVG diagrams referenced in SPEC.md
CONTRIBUTING.md              how to fork, critique, and extend this
LICENSE                       CC BY-SA 4.0
```

## Naming and forking

**The Joule Standard** is the protocol. Currencies built on it belong to the communities that deploy them, and each should name its own — *Waiheke Watts, a Joule Standard currency*; *Bayern-Joule, konform mit dem Joule Standard*. Forking is not tolerated here — it is the propagation mechanism. See Part V, §5.4 of the spec.

The only mark this project asks anyone to respect is a conformance mark — "Joule Standard–conformant" — reserved for implementations that pass the reconciliation audit described in Part V. Nobody owns the name; the audit is what's earned.

## No issuance interest, ever

The authors and maintainers of this specification hold no founder allocation, no pre-mine, no percentage of minting, and no token sale — in this protocol or in any conformant currency, now or ever. See Appendix D of the spec. Any implementation calling itself the Joule Standard while granting its creators an issuance interest is non-conformant by that fact alone.

## Licence

This work is released under [CC BY-SA 4.0](LICENSE). Fork it, translate it, deploy it, attack it — attribution and share-alike are the only conditions.
