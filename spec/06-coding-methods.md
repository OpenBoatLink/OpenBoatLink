<p><a href="../README.md"><img src="../brand/img/header.svg" alt="OBL OpenBoatLink" width="100%"></a></p>

[OpenBoatLink](../README.md) › [Specification](README.md) › Coding methods

# Coding methods

`v0.7` &nbsp; `2026-11-21` &nbsp; `CC BY 4.0` &nbsp; <img src="../brand/img/tag-draft.svg" alt="Draft" height="20" align="absmiddle">

> **In short.** Two methods keep the packets small. Exponential encoding stores values with a large range, such as speed, in a few bits. Relative coordinate encoding sends a position in 40 bits instead of 64, because the receiver knows roughly where the sender is.

## Exponential encoding

Exponential encoding represents values with a large range in few bits. It works like a floating-point format but uses integer arithmetic only. The quantization step grows with the value, so the relative precision stays about constant: a boat drifting at 0.5 kn needs 0.1 kn resolution, a foiler at 45 kn does not. It is specified in the same form, including the sign convention, in EASA ADS-L 4 SRD-860, section G.1.6 (see [References](references.md)).

An exponentially encoded field has N code bits: Nm mantissa bits and Ne = N − Nm exponent bits. The code point `c = (e << Nm) | m` represents the value

```text
v = 2ᵉ · (2^Nm + m) − 2^Nm
```

with a linear scaling factor given per field in the message tables. Decoding needs only shift, add and mask operations. The encoder selects the smallest of the 2^Ne exponents that can represent the value and rounds to the nearest code point. Exception: pos_acc rounds up, so that the transmitted value is an upper bound (see Position accuracy). Reference implementations are given in Appendix C.

Signed values, such as rate of turn, use the most significant bit as sign bit; the remaining N − 1 bits hold the magnitude, encoded as an unsigned value. Both encodings of zero are valid; senders shall use +0.

## Relative coordinate encoding (RCE)

A raw WGS-84 position needs 2 × 32 bits; RCE needs 40 bits at 4.44 cm resolution. It uses the fact that sender and receiver are within radio range of each other. Coordinates are sent relative to a grid much larger than the radio range, and the receiver selects the grid cell closest to its own position. The principle is the local decoding of Compact Position Reporting (CPR) in ADS-B (RTCA DO-260B).

Latitude and longitude are compressed separately, with the resolution divider D and the modulus m (a power of two):

```text
c_comp = ⌊(c_raw + D/2) / D⌋ mod m
```

c_raw is in units of 1E-7 degrees. The division is floored, and mod is the mathematical modulo with non-negative result, as in Python (the C operator % differs for negative operands). The resolution is D × 1.11 cm and the grid width m × D × 1.11 cm, multiplied by cos(latitude) for longitude:

| Dimension | D | m | Resolution | Grid width |
| --- | --- | --- | --- | --- |
| Latitude | 4 | 2²⁰ | 4.44 cm | 46.6 km |
| Longitude, \|lat\| < 66° | 4 | 2²⁰ | 4.44 cm | 46.6 km × cos(lat) ≥ 18.9 km |
| Longitude, 66° ≤ \|lat\| < 79° | 8 | 2²⁰ | 8.9 cm | 93.2 km × cos(lat) ≥ 17.8 km |

One longitude divider covers all venues below 66° latitude; a single doubling covers higher latitudes. Latitudes of 79° and above are not supported.

### Decoding

The receiver (1) decodes the latitude, choosing the grid cell closest to its reference latitude, (2) selects the longitude divider (4 or 8) from the decoded latitude, and (3) decodes the longitude in the same way. The reference is the receiver's own position, or a configured venue position for fixed installations. Decoding is unambiguous if the encoded position and the reference are less than half a grid width apart: at least 8.9 km, relay hops included. Race courses are well within this limit.

Elevated receivers, such as shore gateway nodes, can occasionally receive boats beyond this limit, in particular with ducting over water. The decoded position is then off by a whole grid width, with no error indication and a smooth track. To detect this, part 0 of the information message carries coarse_lat and coarse_lon, bits 18-23 of the scaled coordinates ⌊(c_raw + D/2) / D⌋. If they differ from the same bits of the decoded position by more than 1 (modulo 64), the receiver shall correct the position by the multiple of the grid width that makes them agree, or discard it. LoRa packets reach farther and carry coarse_lat and coarse_lon in every packet (see LoRa tracking packet).

---

← [Conventions](04-conventions.md) &nbsp;·&nbsp; [FAQ](faq.md) →

Chapters named after "see" that are not listed in the [contents](README.md) are not published here yet.
