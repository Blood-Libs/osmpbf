# NOTICE

`osmpbf` (`Blood-Libs/osmpbf`) is an independent, clean-room pure Blood implementation
of the OpenStreetMap PBF (`*.osm.pbf`) binary file format, featuring a zero-allocation
Protobuf v2 wire reader/writer and `BlobIter` framing layer, pure-Blood RFC 1950 ZLIB +
RFC 1951 DEFLATE (stored, fixed Huffman, dynamic Huffman) + Adler-32 compression codec
with anti-zip-bomb `OsmLimits`, `HeaderBlock` / `HeaderBBox`, zero-copy O(1) `StringTable`
indexing, zero-allocation streaming iterators for all 5 `PrimitiveGroup` element types
(`Node`, `DenseNodes` + `DenseInfo`, `Way` + `LocationsOnWays`, `Relation`, `ChangeSet`),
and a canonical `.osm.pbf` multi-block `OsmPbfWriter`.

## Upstream Reference Studied

- **Project:** `b-r-u/osmpbf` (crate `osmpbf` `0.3.8`)
  - **Repository:** <https://github.com/b-r-u/osmpbf>
  - **Commit SHA studied:** `4bc5ce41eedbbeb263c2fb7091dc48d28134df56` (Release `0.3.8`)
  - **Original Author:** Johannes Hofmann (`<mail@b-r-u.org>`)
  - **Original License:** Dual-licensed under MIT OR Apache-2.0

## Specifications Implemented

- **OpenStreetMap PBF Format (`fileformat.proto` & `osmformat.proto`):**
  <https://wiki.openstreetmap.org/wiki/PBF_Format>
  - Original `.proto` schema copyright: `Copyright (c) 2010 Scott A. Crosby <scott@sacrosby.com>` (MIT License)
  - Fileblock framing (`4-byte BE BlobHeader length <= 64 KiB`, `BlobHeader` `type`/`indexdata`/`datasize <= 32 MiB`, `Blob` `raw`/`raw_size`/`zlib_data`/`lzma_data`/`lz4_data`/`zstd_data`)
  - `HeaderBlock` & `HeaderBBox` (nanodegrees `sint64`, `required_features`, `optional_features`, `writingprogram`, `source`, Osmosis replication metadata)
  - `PrimitiveBlock` (`StringTable`, `granularity`, `lat_offset`, `lon_offset`, `date_granularity`) and all 5 `PrimitiveGroup` element types (`Node`, `DenseNodes` + `DenseInfo`, `Way` + `LocationsOnWays`, `Relation`, `ChangeSet`)
- **RFC 1950** (ZLIB Compressed Data Format Specification, Adler-32) & **RFC 1951** (DEFLATE Compressed Data Format Specification)

This repository contains no code copied verbatim from any upstream Rust crate or C/Java
library; all Blood source files are original clean-room implementations written in Blood
`v0.0.26` and licensed under the Apache License, Version 2.0 (see `LICENSE`).
