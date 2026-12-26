# rattle-wireguard

WireGuard `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s` handshake state machine, TAI64N, RFC 6479 2048-bit anti-replay window & transport framing — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_wireguard`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_wireguard_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## Receive window

Run `bazel test //:replay //:rattle_wireguard_test` with the Rattle toolchain.
The proved target uses the same `src/replay.rt` as `decrypt_packet`.

Starting empty and keeping one window per receive key, each successful
open admits a counter exactly when it is new and no previously admitted
counter exceeds it by 2048 or more. A failed open or a refusal leaves
the window unchanged. This covers all `u64` counters. The proof starts
at the supplied counter and open result. It assumes the caller keeps
the same window and does not cover parsing, authentication or key lifetime.

## License

Apache-2.0
