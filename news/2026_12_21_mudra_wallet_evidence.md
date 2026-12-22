---
tags: news, soft3, mudra
date: 2026-12-21
---
# mudra reads an EIP-191 wallet signature as a key, an address and a neuron

mudra #32 added wallet evidence, piece s1 of the apparatus's move onto soft3. a browser wallet's `personal_sign` (EIP-191) signature names one key three ways: the compressed public key, the EIP-55 address and the native neuron `Hemera(compressed key)`. the apparatus verifies every signed command, confirm and address book with this today in Python (`apparatus/scripts/sign.py`); the new Rust is what replaces it.

the profile is written in `specs/wallet-evidence.md`. `tests/eip191.rs` carries the vectors of the apparatus's `scripts/sign_test.py` unchanged, and `mudra eip191 <file> <sig>` is the command the gate, the executor and CI call. the change serves the apparatus project on soft3, accepted by the owner on 2026-12-21.

a review round closed the same day. `eip191::parse_hex` had decoded each byte with `u8::from_str_radix`, which accepts a leading plus, so one 65-byte signature had many textual spellings. it now decodes through `claim::from_hex`, which takes only pairs of ASCII hex digits, and a new test asserts that a plus-spelled byte at either end of the signature is `Err(Error::Length)`. that decoder is now the one hex decoder of the crate.

## sources

- https://github.com/cyberia-to/mudra/pull/32
- https://github.com/cyberia-to/mudra/commit/ad64845ea383eaac10a8495f445920597aec80f7
- https://github.com/cyberia-to/mudra/commit/3c7d57d4f440543cf7a630ef235d545b921bb5bb
