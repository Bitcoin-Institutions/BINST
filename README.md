# BINST: Bitcoin Institutions

BINST is a metaprotocol for recording institutions and their procedures on Bitcoin. An institution and each of its process definitions are Ordinals inscriptions. The execution of a process is recorded by a smart contract on a layer-2 network, currently the Citrea testnet, that cites the definition it executes.

The implementation is a pilot on test networks. It has not been audited. This repository contains the overview; the [book](https://bitcoin-institutions.github.io/binst-pilot-docs/) is the technical description.

## Question

An institution, for the purposes of this project, is a named entity that some party controls, that publishes procedures, and that keeps a record of carrying them out. BINST examines which of these functions can be anchored to Bitcoin without changing its consensus rules, and what each costs in trust.

## Method

| Record | Placed on | Reason |
|---|---|---|
| Institution | Bitcoin, as an inscription | Must persist, and must have one controller at a time |
| Process definition | Bitcoin, as a child inscription | Must be attributable to the institution |
| Execution of a process | L2 contract | Frequent, and requires programmable state |
| Roles | Signed Nostr events, bound to the institution's holder | Must be revocable. Experimental |

The institution is controlled by whoever can spend the output that carries its inscription. Replacing the L2 does not affect it.

## Results

As of 23 December 2026. The [status page](https://bitcoin-institutions.github.io/binst-pilot-docs/protocol/status.html) gives the evidence and the definitions of the terms.

| Property | Result | Enforced by |
|---|---|---|
| Persistent identity | Met | Bitcoin |
| Attribution of definitions to the holder | Met | The Ordinals indexing rule, over a Bitcoin signature |
| Exclusive and transferable control | Met | Bitcoin |
| Availability of definitions | Met | Bitcoin block data |
| Discovery without a designated indexer | In part | The reader's own index. The application uses a third party by default |
| Verifiable membership | Experimental | Signatures |
| Only authorised parties execute steps | **Not met** | Nothing. Any address can execute any step |
| Verifiable execution | In part | The L2 and its full nodes. No BINST tool verifies validity proofs |
| Independence from the L2 | In part | Identity and definitions are independent; execution state is not |
| Resistance to quantum adversaries | Not met | Nothing |

## Repositories

| Repository | Contents |
|---|---|
| [binst-next](https://github.com/Bitcoin-Institutions/binst-next) | Web application |
| [BINST-protocol](https://github.com/Bitcoin-Institutions/BINST-protocol) | Metaprotocol schema, Rust parsers, command-line tool |
| [binst-pilot](https://github.com/Bitcoin-Institutions/binst-pilot) | Smart contracts and scripts |
| [binst-pilot-docs](https://github.com/Bitcoin-Institutions/binst-pilot-docs) | Source of the book |

## Work ahead

The order reflects dependence, and not a schedule.

1. **Authorisation of execution.** A contract that accepts a step only from a party authorised by the institution. Without it, an execution record has no authority.
2. **Agreement between instance and definition.** Comparison of the steps in a contract with those in the inscription.
3. **Independent verification of execution.** Decoding of the current contracts from Bitcoin data, and verification of proofs.
4. **Recovery from loss of the holder's key.** A spending policy for the institution's output, whose costs are set out in the book.
5. **Independent review.**

The full list is in [Limitations and Open Questions](https://bitcoin-institutions.github.io/binst-pilot-docs/protocol/open-questions.html).

## Research directions

These subjects may bear on the protocol in the longer term. None is implemented, and the design depends on none of them.

| Subject | Possible use | Dependency |
|---|---|---|
| Covenants, for example [BIP 119](https://github.com/bitcoin/bips/blob/master/bip-0119.mediawiki), [BIP 347](https://github.com/bitcoin/bips/blob/master/bip-0347.mediawiki) or [BIP 443](https://github.com/bitcoin/bips/blob/master/bip-0443.mediawiki) | A withdrawal that can be announced and cancelled | A soft fork. None was active on 23 December 2026 |
| Verification of computation through challenges on Bitcoin, for example [BitVMX](https://bitvmx.org/) | Disputes about execution settled on Bitcoin | Integration work; an honest challenger |
| Use of several L2s | Execution on more than one network | A rule that prevents a step from being executed twice |
| Post-quantum outputs, for example [BIP 360](https://github.com/bitcoin/bips/blob/master/bip-0360.mediawiki) | Protection of control | A soft fork |
| Computation on encrypted data | Procedures that cannot be public | Research. At present all records are public |

## Possible domains

Procedures with a fixed sequence, a public record, and third parties who wish to verify that the published procedure was followed: licensing, certification, the governance of associations, and grant-making. Procedures that involve personal data are unsuitable, because records are public and permanent. See [Application Domains](https://bitcoin-institutions.github.io/binst-pilot-docs/use-cases.html).

## Contributing

See [Contributing](https://bitcoin-institutions.github.io/binst-pilot-docs/contributing.html).

## Licence

MIT. See [LICENSE](LICENSE).
