# rattle-wireguard

WireGuard `Noise_IKpsk2_25519_ChaChaPoly_BLAKE2s` handshake state machine, TAI64N, RFC 6479 2048-bit anti-replay window & transport framing — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_wireguard`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_wireguard_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
