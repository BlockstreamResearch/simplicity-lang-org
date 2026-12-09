---
paths:
  - "docs/**/*.md"
---

# Bitcoin and Liquid capitalization

Simplicity docs frequently mention Bitcoin and Liquid as networks, protocols, and
assets. Keep the two senses distinguished by capitalization:

- **Capital "Bitcoin"** when it modifies a noun, or refers to the network, protocol, or
  ecosystem itself: "a Bitcoin transaction," "the Bitcoin network," "Bitcoin's security
  model," "built on Bitcoin".
- **Lowercase "bitcoin"** when referring to the asset as a unit of value: "send 0.5
  bitcoin," "the covenant locks bitcoin," "your bitcoin".
- **Quick test:** if "money" or "funds" can substitute for the word and the sentence
  still reads correctly, use lowercase. If "the network" or "the protocol" can
  substitute, use uppercase.

The same logic applies to Liquid Bitcoin:

- **"Liquid Bitcoin"** (capital B) for the protocol-level concept: "Liquid Bitcoin is
  pegged 1:1 to bitcoin on the mainchain".
- **"Liquid bitcoin"** (lowercase b) for the asset being held, moved, or covenant-locked:
  "swap bitcoin for Liquid bitcoin".
- Introduce the abbreviation on first mention per page — "Liquid bitcoin (LBTC)" — then
  use "LBTC" alone afterward. Write "LBTC," never "L-BTC".
- We also have an asset called "test Liquid bitcoin (tLBTC)".

# Taproot terms

Write "Taproot", capitalized, for the system as a whole, and "tapbranch" and "tapleaf" as lowercase single words in prose: "a tapleaf hash", "the program's tapleaf". Avoid "TapLeaf", "tap leaf" and "Taproot leaf". For the tree, write "Taproot tree" (BIP 371's term), not "taptree". Keep the camel-case forms only where they're literal, such as the tag strings `TapLeaf` and `TapBranch/elements` or a type name in code.

# Link unfamiliar terms to the glossary

`docs/glossary.md` defines terms likely to be unfamiliar to at least part of this site's audience, and glossary links render as a mouseover preview rather than a plain jump-away link. Whenever documentation uses a term defined there — especially an acronym (CMR, PSET, UTXO, and similar) — link the glossary entry on first use of that term per page: `[CMR](../glossary.md#cmr)` (adjust the relative path to the page's depth).

Link the first use *in the sense the glossary defines*. Many entries are ordinary words with a technical meaning, such as address, height, node, output and transaction. A use in another sense isn't a use of the term, so don't link it, and link the next use that has the defined sense. Quoted error text and other literal output stay unlinked even when they contain the term: in `Address already in use`, "address" refers to a network port, not a blockchain address.

Figure captions (`<figcaption>`), Mermaid diagram labels and code don't count as a first use, because links don't render in them. Headings don't count either. Link the first use in body text instead.

Because the glossary link already carries the full expansion and definition, there's no need to also spell an acronym out inline before using it — the glossary link does that job. Don't re-link the same term on later uses within the same page, unless the page is very long, in which case it can be relinked on first use within each section.

The glossary (`docs/glossary.md`) applies the same rule per entry rather than per page, because the glossary plugin shows each entry on its own in a mouseover preview and readers usually see one entry without the rest of the page. Within each entry, link the first use of every other term the glossary defines, even if an earlier entry already linked it. Don't link an entry's own term within that entry.

Automatically generated pages, which carry a `<!-- Generated ... -->` comment under the title (such as `docs/documentation/jets.md` and `docs/documentation/stdlib.md`), are exempt from the first-use rule. Their entries come from upstream sources that can't track first uses, and readers look up single entries rather than reading from the top. On those pages, link glossary terms in the hand-written section introductions instead, at most once per term per section, and don't add links inside the generated entries.
