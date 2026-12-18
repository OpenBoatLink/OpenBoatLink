<p><a href="../README.md"><img src="../brand/img/header.svg" alt="OBL OpenBoatLink" width="100%"></a></p>

[OpenBoatLink](../README.md) › [Specification](README.md) › Conventions

# Conventions

`v0.7` &nbsp; `2026-12-16` &nbsp; `CC BY 4.0` &nbsp; <img src="../brand/img/tag-draft.svg" alt="Draft" height="20" align="absmiddle">

> **In short.** This page sets the terms and notation used in all other chapters: the words shall, should and may, node and device, directions, bit and byte order and the coordinate format. It ends with what OBL is not meant for.

## Requirement language

“Shall” marks a requirement, “should” a recommendation and “may” an option.

## Nodes and devices

A node is a participant in the protocol, named by its role: a boat node, or an infrastructure node, which is a committee, mark, relay, gateway, RTK base or land-station node. A device is the physical product that implements a node; one device is one node. This specification says node where it describes behaviour on the air, and device where hardware, certificates, performance tiers or conformance are concerned.

## Directions

All directions refer to true (geographic) north. Course over ground (COG) is the direction of movement over ground, from GNSS. Heading is the direction the bow points, from a magnetometer with IMU or from dual-antenna GNSS (see [OBL performance tiers](02-requirements-and-tiers.md#obl-performance-tiers)); the two differ with leeway, current and at low speed. Wind directions are the direction the wind comes from; true wind is ground-referenced, as opposed to apparent wind.

## Bit and byte order

- Hexadecimal numbers have the prefix 0x, binary numbers the prefix 0b.
- A byte has 8 bits. Bytes are numbered in transmission order; byte 0 is sent first.
- Within a byte, bit 0 is the least significant bit (weight 0x01) and bit 7 the most significant bit (weight 0x80).
- Multi-byte values and values that cross byte boundaries are little-endian: the least significant part is sent first.
- On air, each byte is sent most significant bit first. This is normally a transceiver setting.

Field positions in tables are bit offsets from the start of the block (header or payload).

## Coordinate datum

WGS-84 is used throughout. Latitude and longitude are signed integers in units of 1E-7 degrees (raw format), north and east positive. One raw unit is about 1.11 cm at the equator. Messages carry no altitude. If a later version adds it, altitude is the height above the WGS-84 ellipsoid, in metres.

## Text and library

All OBL devices run the official library (see Reference library). This document says what the library does and why; it does not repeat every detail. Where the released library and this text disagree, the library takes precedence, and the text is corrected.

## Code fragments

C and Python fragments are informative. They show the algorithms and are not production code.

## Limitations

- This document is a draft. All parts are subject to change.
- OBL is a sports and safety-support system. It is not a navigation or collision-avoidance system under COLREG and does not replace AIS. It shall not be the only means to locate a person or vessel in distress.
- Latitudes of 79° and above are not supported (see [Relative coordinate encoding](06-coding-methods.md#relative-coordinate-encoding-rce)).
- Payloads are sent in clear unless the event encrypts boat data (see Encryption). CRC and FEC protect against transmission errors only. Protection against forged, altered and replayed messages comes from authentication (see Authentication).

---

← [System overview](03-system-overview.md) &nbsp;·&nbsp; [Coding methods](06-coding-methods.md) →

Chapters named after "see" that are not listed in the [contents](README.md) are not published here yet.
