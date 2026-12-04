---
layout: post
title: "Should crypto owners fear AI?"
date: 2026-12-04
---

On December 2, the White House cyber office, the National Security Agency (NSA) and the US cybersecurity agency (CISA) published [a joint statement](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf). It says that "American SI companies have disclosed discoveries that impact the security of some cryptography currently in use." In the statement, "SI" means "Super Intelligence." Cryptography is the math that keeps data and money safe online. The statement doesn't say which cryptography it means. It also says the discoveries "do not present an immediate and widespread threat."

The next day, December 3, Bitcoin fell from more than $59,000 to about $51,000, a drop of about 14%. That was its lowest price in two years ([CBS News](https://www.cbsnews.com/news/bitcoin-cryptography-ai-nsa-warning/), with CoinDesk data). Most reports tie the fall to the statement. [Some](https://www.euronews.com/2026/12/03/bitcoin-plunges-to-two-year-low-after-nsa-warns-ai-discoveries-threaten-cryptography) also point to expectations of a US interest rate rise, so the statement may not be the only cause.

If you own crypto, should you fear AI? The answer has two parts. Don't fear that AI will break the math that protects your coins. No public result shows that today. But do watch the software around the math. In 2025 and 2026, AI tools found mistakes in that software, and mistakes of this kind have already cost people real money. No loss on Bitcoin, Ethereum or BNB Chain is confirmed to come from a mistake that AI found.

## Your coins are in a box with one key

Think of a metal box with a lock. Your coins are inside. One key opens the lock, and only you have that key. Everyone can see the box.

Bitcoin, Ethereum and BNB Chain work in a similar way. Each is a network of computers that keeps a public record of who owns which coins. People call it a chain. Your secret key is a very long number. In a normal wallet, whoever knows that number controls your coins.

When you send coins, your wallet signs the payment with your key. A wallet is an app or device that helps you manage your keys. A signature shows that the matching key signed the payment. Anyone can check a signature. Without the key, making a valid one takes far too long. The chain checks the signature, plus a few other rules.

So the key decides who owns the coins. An attacker has two paths. One goes through the lock: a shortcut that opens it without the key. The other goes around the lock and uses a mistake somewhere else, like a weak door or a badly made key. AI could help with either one.

## Why attacking the lock takes too long

The lock is public. Anyone can study it, so it has to stay strong even if the attacker knows exactly how it works. Its strength comes from math. Finding the key from the lock is a very hard problem.

An attacker who goes through the lock has two options. One is to guess keys. The other is to find a shortcut, a smarter attack that needs far less work than guessing. Here, "breaking the math" means finding a shortcut that works in practice.

All three chains use the same main lock for payments. It's a kind of math called an elliptic curve, and its name is secp256k1. We measure the strength of a lock in "bits." Each extra bit doubles the work for an attacker. The best known attack needs about 128 bits of work. That means starting with one step and doubling it 128 times.

Suppose a computer does 1,000,000,000 steps every second. It would still need about 10,000,000,000,000,000,000,000 years: a 1 followed by 22 zeros. Nobody has published a shortcut that works on this lock in practice.

## The lock is math, and everything else is code

A lock alone doesn't protect a box. The box also has a door. A shop made your key, and a building holds the box. In a real chain, all of these parts are code, which means software. The door is the code that checks signatures and other rules. The key shop is the code that makes keys. The building is the code that runs the chain. People call mistakes in code "bugs."

From here on, the math is the lock: the hard problem that protects your key. The code is everything else, the software built around the math.

![An attacker can go through the lock, which is the math, or around it, to the key shop, the door or the building, which are code](/assets/img/posts/should-crypto-owners-fear-ai/lock-and-code.png)
_The lock is the math. The code is everything else: the door checks signatures and rules, the key shop makes keys, and the building runs the chain._

The two fail in different ways. A general, practical shortcut in the math could threaten every key made with that lock. A bug is in one piece of code, but many programs can share that code. A fix helps only after people install it.

Here's a real key shop bug. The firmware of the Coldcard wallet, the software inside the device, [made keys that weren't random enough](https://engineering.block.xyz/blog/predictable-rng-fallback-and-32-bit-reseed-in-coldcard-firmware). That left far fewer possible keys than there should be, so an attacker could search through them. The lock wasn't the problem. [Decrypt reports](https://decrypt.co/374916/coldcard-bitcoin-exploit-explained-entropy-keys-bits) more than 1,596 bitcoins stolen in three waves by August 3. Did AI help the attackers? Coinkite, the company behind Coldcard, [said](https://blog.coinkite.com/entropy-technical-backgrounder/) it must "assume that someone used AI." That isn't confirmed.

## AI found bugs, but no practical break

AI tools found real bugs in the building and in the doors. In each case, defenders (the people who protect these systems) found the bug.

Some bugs are in the building. An AI scan found four bugs in Bitcoin Core ([one](https://bitcoincore.org/en/2026/10/28/disclose-tcp-oom/), [two](https://bitcoincore.org/en/2026/10/28/disclose-fpausesend-oom/), [three](https://bitcoincore.org/en/2026/10/28/disclose-undo-overflow/), [four](https://bitcoincore.org/en/2026/11/20/disclose-orphan-inv-stall/)), the software that runs a Bitcoin node. A node is a computer that runs the chain and checks payments. Each bug could stop a node or pause it for a while. None was in the code that checks signatures.

Others are in doors. A contract is a small program on the chain that can hold money. It acts like a door, because it releases the money only under its own rules.

In December 2025, Anthropic, an AI company, [published a study](https://www.anthropic.com/research/smart-contracts) of contracts on BNB Chain. Its AI tools tested copies of 2,849 contracts already in use, in a simulator. They found two bugs that nobody had reported before. Later, someone outside the study used one of them to take about $1,000. Nothing confirms that this person used AI.

A proof check is a door too. A proof is a short piece of data that shows a long calculation is correct. Some contracts release money only when a proof is valid. An AI tool found a missing check in the proof-checking code of OpenVM ([report](https://blog.zksecurity.xyz/posts/openvm-bugs/), [advisory](https://github.com/openvm-org/openvm/security/advisories/GHSA-76mq-v757-53gr)). A program that used that code could accept a fake proof. I found no public report that anyone used this bug to steal money.

The lock is a harder target. Three 2026 papers study locks like the ones these chains use. None gives a practical break.

Two preprints (papers shared before formal publication) claim a faster attack on some elliptic curves, the math behind the main lock ([one](https://github.com/bochum-crypto/subexponential-ecdl), [two](https://opencryptology.org/2026/3020)). Both depend on an unconfirmed math result from an OpenAI model. Neither shows a faster attack at the key sizes that chains use. Steven Galbraith, a researcher, says the first paper has ["no impact on real-world systems"](https://ellipticnews.wordpress.com/2026/10/29/subexponential-time-elliptic-curve-discrete-logarithms/).

A different paper, [Twisted Towers](https://opencryptology.org/2026/2831), lowers the estimated work to attack two weaker locks that Ethereum and BNB Chain also use. AI coding agents helped build it. It has not passed formal review by other experts, and its estimates depend on assumptions that still need checking. Its author did not run the attack at full size and says neither lock faces a practical break today. The main Bitcoin network doesn't use these two locks.

AI had a part in all three papers. Even so, no public AI result gives a practical way through these locks. AI did find mistakes in the doors and the building.

## Quantum computers are a separate fear

A quantum computer is a different kind of machine, and it would attack the lock itself. [Google estimates](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf) that a future one could break the main lock in 18 to 23 minutes. That assumes it is fast enough and fixes its own errors. That would be far faster than any known attack on today's computers. But no such machine exists.

A logical qubit is a unit of a quantum computer that fixes its own errors. In September, [one study](https://arxiv.org/abs/2609.12146) tested a machine with up to 8 logical qubits. Google's attack designs use about 1,200 to 1,500 of them. No source I used gives a confirmed date for a machine that big. All three chains have plans to replace the vulnerable locks, but none has finished on its main network.

Not everyone thinks quantum is the bigger fear. The Ethereum Foundation [wrote](https://blog.ethereum.org/2026/11/23/pqai-0) that "recently AI emerged as a more urgent risk." It names software bugs and possible advances against the math. This fits the rest of this post: so far, AI has found bugs in the code, not a way through the lock.

## The real risks, ranked

Here are the five risks I'd watch, ranked by how likely they are and how much they could cost. The order is my guess. "Demonstrated" means AI found this kind of bug in the named software or similar software. "Plausible" means it could happen, but I don't know of AI doing it. Risk 2 gets its own label, because money was lost but nobody knows if AI helped. Risks 1 and 4 are doors. Risk 2 is the key shop, and risk 5 is the building. Risk 3 can affect any part of the code.

| Risk | What goes wrong | When it can happen | Label |
|---|---|---|---|
| 1. Missing check in proof code | A contract accepts a fake proof and releases its money | The contract trusts the faulty code, and an attacker can submit proofs | Demonstrated |
| 2. Wallets that make weak keys (all three chains) | An attacker finds your key and takes your coins | The firmware makes weak keys, and someone finds the bug before the maker does | Money lost; AI role not confirmed |
| 3. A public fix that people haven't installed (all three chains) | The fix can reveal what was wrong, so old software stays exposed | A fix is public, and the people who run the software haven't updated | Plausible |
| 4. Bridge code that checks data from another chain | A contract accepts false data and releases money | The check misses a case | Plausible |
| 5. Crash bugs in node software (for example, Bitcoin Core) | A node stops working | Another computer, or one payment, makes the node crash or run out of memory | Demonstrated |

A bridge is code that moves coins between two chains. Risk 4 happened to BNB Chain in 2022. [A fake proof](https://www.beosin.com/resources/how-did-the-bnb-chain-exploiter-pass-iavl-proof-verification) fooled its bridge code. The attacker created 2 million BNB, the chain's coin, worth about $570 million. The attacker moved about $100 million to other chains before the chain [halted](https://www.bnbchain.org/en/blog/bnb-chain-a-decentralized-response). That bridge [shut down](https://docs.bnbchain.org/announce/final-sunset-bc-mainnet/) in 2024, but other bridges work in a similar way.

## What I would do

Today the evidence points at the code around the lock, not at the lock. These steps are my own reasoning from the risks above.

- Keep your software up to date. Install updates for your wallet and its firmware. A published fix can reveal what was wrong in older software.
- Watch the key shop. If your wallet maker reports a bug in how it makes keys, read the notice and act on it. An update doesn't fix a weak key that the wallet already made. You may need to move your coins to a new key.
- Know your doors. If a service keeps your coins in a contract, you depend on that contract's code and its proof checks. Risks 1 and 4 are about that code.

## What would change my answer

Two things would change it. One is the December 2 discoveries. The statement gives no details, so I can't tell whether they affect the locks these chains use. If they do, my answer changes. The other is a public AI-assisted attack that works in practice on a lock these chains use.

---

_Facts are current as of December 4, 2026. I used AI models to find the sources._
