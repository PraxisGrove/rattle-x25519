# rattle-x25519

Standalone RFC 7748 `X25519` constant-time Montgomery ladder ECDH with low-order rejection (RFC 7748 §5.2 verified) — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_x25519`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_x25519_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
