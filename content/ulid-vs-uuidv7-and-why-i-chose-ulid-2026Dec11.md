---
title: "ULID, UUIDv7, and Why I Chose ULID"
date: 2026-12-11
excerpt: "A simple guide to ULIDs, UUIDv7, their trade-offs, and why I value ULID’s compact, time-sortable format."
tags: [Software Engineering, Identifiers]
disabled: false
aiAssisted: true
---

**I chose ULID because I wanted an ID I could generate in my application and sort roughly by creation time.** It is also short enough to pass around easily.

ULID and UUIDv7 are two different identifiers. They both put a timestamp first, but UUIDv7 is version 7 of the UUID format.

## What is a ULID?

A ULID is a 128-bit identifier. The first 48 bits hold a Unix timestamp in milliseconds. The remaining 80 bits are random. Written as text, a ULID uses 26 characters from Crockford’s Base32 alphabet.

Here is an example ULID:

```text
01ARZ3NDEKTSV4RRFFQ69G5FAV
```

The ULID’s components look like this:

```text
128 bits: |<-------- timestamp: 48 bits -------->|<---------- randomness: 80 bits ---------->|
Text:     |<---- timestamp: 10 Base32 chars ---->|<------ randomness: 16 Base32 chars ------>|
```

The 26-character Base32 encoding has 130 bit positions; the first character is limited to `0`–`7` so the value fits in 128 bits.

The timestamp comes first, which gives me two practical benefits:

- ULID strings sort roughly by creation time, which is useful when I am looking through records or logs.
- I can generate IDs in my application without asking a database for the next number.

An organization ID is another identifier attribute that can use a ULID; it does not have to be limited to a table’s primary key.

There is a limit to that ordering:

- The timestamp has millisecond precision, so separate ULIDs created in the same millisecond are not guaranteed to sort in the order they were generated.
- Some libraries offer a monotonic mode to help order IDs created by the same generator in that millisecond.
- Clock differences between machines can still affect the order, so I would not use ULIDs as an exact event sequence.

## What is UUIDv7?

UUIDv7 is version 7 of the UUID format, defined in [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html). Like ULID, it starts with a 48-bit Unix timestamp in milliseconds. The other bits include the UUID version and variant; the remaining 74 bits can hold random data, a counter, or finer-grained time, depending on the implementation.

Here is an example UUIDv7:

```text
017F22E2-79B0-7CC3-98C4-DC0C0C07398F
```

UUIDv7’s 128-bit layout is:

```text
|<------ unix_ts_ms: 48 bits ------>|ver: 4 bits (0111)|<-- rand_a: 12 bits -->|var: 2 bits (10)|<---------- rand_b: 62 bits ---------->|
```

The version and variant bits are set to `0111` and `10`, respectively. The `rand_a` and `rand_b` fields make up the remaining 74 bits. They are normally random, but RFC 9562 allows implementations to use some of them for a sub-millisecond timestamp or a counter to improve ordering within the same millisecond.

A UUID is usually written as 36 characters with hyphens. UUIDv7 often has better database support in systems with a native UUID type because it uses the standard UUID representation. For example, [PostgreSQL's native `uuid` type](https://www.postgresql.org/docs/current/datatype-uuid.html) can store any UUID version, though whether a database can generate UUIDv7 or enforce its version depends on the system.

I can validate that an incoming ID is specifically UUIDv7, but seeded rows in a general UUID column may still use UUIDv4 unless I add a constraint that requires version 7.

## Why I chose ULID

ULID fits what I wanted:

- A short, URL-safe ID.
- Sorting roughly by time.
- The ability to generate IDs in my application.

Both formats reveal roughly when an ID was created. I would not use either as a password or access token. For authentication, I use a separate secret designed to be unpredictable.

Thank you for reading, and thanks to everyone maintaining these open specifications and libraries. I hope this helps you choose an ID format that fits your system.

## References

- [Crockford’s Base32](https://www.crockford.com/base32.html)
- [ULID specification](https://github.com/ulid/spec)
- [UUID version 7 — RFC 9562](https://www.rfc-editor.org/rfc/rfc9562.html#name-uuid-version-7)
- [PostgreSQL `uuid` type](https://www.postgresql.org/docs/current/datatype-uuid.html)
- [ulid-creator](https://github.com/f4b6a3/ulid-creator), a Java library for generating ULIDs
