# DFA project: even 0s and odd 1s

**Language:** all binary strings containing an even number of `0`s and an odd number of `1`s.

## State meaning

The first parity is the count of `0`s; the second is the count of `1`s. `E` means even and `O` means odd.

| State | Meaning | Final? |
|---|---|---|
| qEE | even 0s, even 1s | No |
| qOE | odd 0s, even 1s | No |
| qEO | even 0s, odd 1s | Yes |
| qOO | odd 0s, odd 1s | No |

Start in `qEE`. Reading `0` toggles the first parity; reading `1` toggles the second. Only `qEO` accepts.

## Demo examples

- Accepted: `1`, `001`, `010`, `111`
- Rejected: empty string, `0`, `11`, `01`

Open `parity_dfa.jff` in JFLAP. Select **Input → Multiple Run** to enter the examples and demonstrate which strings are accepted.
