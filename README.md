# `osmpbf` — Pure Blood Zero-Alloc OpenStreetMap PBF (`*.osm.pbf`) Binary Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/osmpbf/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/osmpbf/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/osmpbf@v0.1.0`
> **Docs & Benchmarks:** [blood-libs.github.io/osmpbf/](https://blood-libs.github.io/osmpbf/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Geospatial, Geometry & 3D

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.701 ms | 0.903 ms | **Blood 1.29× faster** |
| WASM32 `Oz` gz | 13.8 KiB | 37.4 KiB | -63% |
| Native ELF / RSS | 181.6 KiB / 2132 KiB | 380.1 KiB / 2664 KiB | -52% ELF |
| LLVM Tests | 34/34 passed (0.99s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-dependency binary reader, zero-allocation streaming decoder, pure-Blood RFC 1950 ZLIB/DEFLATE engine, and canonical writer for the **OpenStreetMap PBF (`*.osm.pbf`)** file format in pure **Blood `v0.0.26`**, inspired by `b-r-u/osmpbf` (`0.3.8`) and the official [OpenStreetMap PBF specification](https://wiki.openstreetmap.org/wiki/PBF_Format) (`fileformat.proto` & `osmformat.proto`).

## Supported Features

- **Protobuf Wire Layer & Fileblock Framing (`proto.blood`, `blob.blood`):**
  - Zero-alloc `@derive(Copy)` `ProtoReader`, `PackedVarintIter`, and `BlobIter` over `[u8]` with fast 1-byte varint paths and strict spec bounds (`BlobHeader <= 64 KiB`, `datasize <= 32 MiB`).
  - Full `BlobHeader` (`type`: `"OSMHeader"`, `"OSMData"`, or preserved `Unknown`; `indexdata`; `datasize`) and `Blob` (`raw`, `raw_size`, `zlib_data`, `lzma_data`, `OBSOLETE_bzip2_data`, `lz4_data`, `zstd_data`).
  - Fast header-only scanning (`BlobIter.next_header_skip_blob`) + random-access `read_blob_at(data, offset, limits)`.
  - Direct zero-copy slice access (`blob_raw_slice`) for `Blob.raw` and reusable caller-scratch `decode_blob_into(blob, mut scratch, limits)` for both `Raw` and `Zlib` blobs.
- **Pure-Blood RFC 1950 ZLIB + RFC 1951 DEFLATE + Adler-32 (`zlib.blood`):**
  - Inflates stored (`BTYPE=00`), fixed Huffman (`BTYPE=01`), and dynamic Huffman (`BTYPE=10`, verified against Node.js/C `zlib.deflateSync` streams) with big-endian Adler-32 verification and anti-zip-bomb `OsmLimits`.
  - Zero-allocation `zlib_decompress_into_slice` into caller-owned `[u8]` scratch buffers, plus LZ77 + fixed-Huffman `zlib_compress` / `zlib_compress_into` for writing.
- **`OSMHeader` (`header.blood`):**
  - Zero-alloc `HeaderBlockView` & `HeaderFeatureIter`, plus owned `HeaderBlock` (`HeaderBBox` in exact nanodegrees `sint64` and decimal degrees `f64`, `required_features`, `optional_features`, `writingprogram`, `source`, `osmosis_replication_timestamp`, `osmosis_replication_sequence_number`, `osmosis_replication_base_url`).
- **`OSMData` & All 5 `PrimitiveGroup` Types (`primitive.blood`):**
  - Zero-copy `StringTableView`, O(1) stack-indexed `StringTableIndex` (`index_string_table_into` / `index_string_table_utf8_into`), and compact 3-`Vec` `OwnedStringTable`.
  - Exact coordinate and timestamp scaling (`granularity`, `lat_offset`, `lon_offset`, `date_granularity`, `nano_lat`/`nano_lon`, `lat_deg`/`lon_deg`, `decimicro_lat`/`decimicro_lon`, `milli_timestamp`).
  - **`Node`:** `NodeView` + `RawTagIter` + `InfoView`.
  - **`DenseNodes`:** `DenseNodeIter` (`@budget(max_heap_allocs: 0)` proven!) streaming delta-encoded `id`/`lat`/`lon`, `0`-delimited `keys_vals` slices (`DenseRawTagIter`), and full `DenseInfo` (`version`, delta `timestamp`/`changeset`/`uid`/`user_sid`, optional `visible` defaulting to `true`).
  - **`Way`:** `WayView` + zero-alloc `WayRefIter` (delta `refs`) + `WayNodeLocationIter` (`LocationsOnWays` delta `lat`/`lon`) + `RawTagIter` + `InfoView`.
  - **`Relation`:** `RelationView` + zero-alloc `RelationMemberIter` (parallel `roles_sid`, delta `memids`, `MemberType` `Node`/`Way`/`Relation`) + `RawTagIter` + `InfoView`.
  - **`ChangeSet`:** `ChangeSetView` + `GroupChangeSetIter`.
  - Unified zero-alloc `PrimitiveBlockElementIter`, whole-file `OsmRawElementIter`, and reusable-scratch `OsmReader` for mixed `Raw`/`Zlib` files.
- **Canonical `.osm.pbf` Writer (`writer.blood`):**
  - `OsmPbfWriter` + `PrimitiveBlockBuilder` emitting valid `.osm.pbf` files with `OSMHeader`, multiple `OSMData` blocks, deduplicated `StringTable` (index `0` always `""`), delta-encoded `DenseNodes` + `DenseInfo`, `Way` + `LocationsOnWays`, `Relation`, `Node`, and `ChangeSet` in both `CompressionMode.Raw` and `CompressionMode.Zlib`.

## Installation

Add `osmpbf` to your `package.blood`:

```blood
Package {
    name: "my_osm_tool"
    src: "."
    deps: [
        Dep { name: "osmpbf", git: "https://github.com/Blood-Libs/osmpbf", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Streaming (`Blob.raw`, `@budget(max_heap_allocs: 0)`)

```blood
let lim: osmpbf.OsmLimits = osmpbf.OsmLimits.default()
let blobs: osmpbf.BlobIter = osmpbf.BlobIter.with_limits(pbf_bytes, lim)
let st_offs: [u32; 1024] = [0u32; 1024]
let st_lens: [u32; 1024] = [0u32; 1024]

loop {
    let .Some(blob) = blobs.next()? else { break }
    if blob.header.kind == .OsmData {
        let raw: [u8] = osmpbf.blob_raw_slice(blob, lim)?
        let bv: osmpbf.PrimitiveBlockView = osmpbf.PrimitiveBlockView.parse(raw, lim)?
        let st_n: u64 = osmpbf.index_string_table_utf8_into(bv.stringtable_raw, mut st_offs, mut st_lens, lim)?
        let st: osmpbf.StringTableIndex = osmpbf.StringTableIndex.from_slices(bv.stringtable_raw, st_offs, st_lens, st_n)

        let eit: osmpbf.PrimitiveBlockElementIter = bv.elements(lim)
        loop {
            let .Some(el) = eit.next()? else { break }
            match el {
                .DenseNode(dn) => {
                    let _ = (dn.id, dn.nano_lat(bv)?, dn.nano_lon(bv)?)
                }
                .Way(wy) => {
                    let rfit: osmpbf.WayRefIter = wy.refs()
                    loop {
                        let .Some(_ref_id) = rfit.next()? else { break }
                    }
                }
                .Relation(rl) => {
                    let mit: osmpbf.RelationMemberIter = rl.members()
                    loop {
                        let .Some(mem) = mit.next()? else { break }
                        let _role: [u8] = st.get_bytes_i32(mem.role_sid)?
                    }
                }
                _ => {}
            }
        }
    }
}
```

### Reading Compressed `.osm.pbf` Files (`Raw` & `Zlib`)

```blood
let reader: osmpbf.OsmReader = osmpbf.OsmReader.from_bytes(pbf_bytes, osmpbf.OsmLimits.default())
loop {
    let .Some(kind) = reader.next_block()? else { break }
    match kind {
        .OsmHeader => {
            let hv: osmpbf.HeaderBlockView = reader.header_view()?
            let _ = hv.has_required_feature("DenseNodes")?
        }
        .OsmData => {
            let bv: osmpbf.PrimitiveBlockView = reader.primitive_block_view()?
            let eit: osmpbf.PrimitiveBlockElementIter = bv.elements(osmpbf.OsmLimits.default())
            loop {
                let .Some(_el) = eit.next()? else { break }
            }
        }
        .Unknown => {}
    }
}
```

### Writing Canonical `.osm.pbf` Files

```blood
let w: osmpbf.OsmPbfWriter = osmpbf.OsmPbfWriter.new(.Zlib)
w.write_header(osmpbf.HeaderBlockInput.default())?

let b: osmpbf.PrimitiveBlockBuilder = osmpbf.PrimitiveBlockBuilder.new()
let dns: Vec<osmpbf.DenseNodeInput> = Vec.new()
let tags: Vec<osmpbf.TagInput> = Vec.new()
tags.push(osmpbf.TagInput.new("amenity", "cafe"))
dns.push(osmpbf.DenseNodeInput {
    id: 1001i64,
    raw_lat: -235_614_140i64,
    raw_lon: -466_558_810i64,
    tags: move tags,
    info: .None,
})
b.add_dense_nodes(dns.view_of())?
w.write_primitive_block(b)?

let bytes: Vec<u8> = w.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `error.blood` | Zero-alloc `@derive(Copy, Eq, Show)` `OsmError`, `OsmLimits`, spec limits, checked arithmetic, zigzag 32/64, coordinate conversions |
| `proto.blood` | Zero-alloc `ProtoReader`, `PackedVarintIter`, and Protobuf v2 wire writer helpers |
| `zlib.blood` | Pure-Blood RFC 1950 ZLIB + RFC 1951 DEFLATE (stored/fixed/dynamic inflate + LZ77 fixed deflate) + Adler-32 |
| `blob.blood` | `BlobHeaderView`, `BlobView`, `BlobIter`, `next_header_skip_blob`, `read_blob_at`, `blob_raw_slice`, `decode_blob_into` |
| `header.blood` | `HeaderBBox`, zero-alloc `HeaderBlockView` + `HeaderFeatureIter`, owned `HeaderBlock` |
| `primitive.blood` | `StringTableView`/`StringTableIndex`/`OwnedStringTable`, `PrimitiveBlockView`, `Node`, `DenseNodes` + `DenseInfo`, `Way` + `LocationsOnWays`, `Relation`, `ChangeSet`, `OsmRawElementIter`, `OsmReader` |
| `writer.blood` | Canonical `.osm.pbf` `OsmPbfWriter` & `PrimitiveBlockBuilder` (`Raw` and `Zlib`) |

## Coverage Parity vs `b-r-u/osmpbf` (`0.3.8`)

| Capability | `b-r-u/osmpbf 0.3.8` | `osmpbf` (Blood `v0.1.0`) |
|---|---|---|
| `BlobHeader` / `Blob` framing (`64 KiB` / `32 MiB` limits) | Yes | Yes (`BlobIter`, zero-alloc) |
| Fast header-skip index scan & offset seek | Yes (`BlobReader` / `MmapBlobReader`) | Yes (`next_header_skip_blob` / `read_blob_at`) |
| `Blob.raw` & `Blob.zlib_data` (RFC 1950 + DEFLATE + Adler-32) | Yes (`flate2`) | Yes (pure Blood, zero deps, zero-alloc slice path) |
| `HeaderBlock` & `HeaderBBox` + Osmosis replication fields | Yes | Yes (zero-alloc view + owned) |
| `PrimitiveBlock`, `StringTable`, custom granularity/offsets | Yes | Yes (`StringTableIndex` O(1) zero-alloc + `OwnedStringTable`) |
| `Node`, `DenseNodes` + `DenseInfo` (`visible`), `Way` + `LocationsOnWays`, `Relation` | Yes | Yes (all zero-alloc streaming iterators) |
| `ChangeSet` | Proto only | Yes (`ChangeSetView` + writer) |
| Canonical `.osm.pbf` Writer (`Raw` & `Zlib`) | No (reader-only) | Yes (`OsmPbfWriter`) |
| Disk file / `mmap` / `rayon` parallel reader | Yes (OS/threads) | Out of scope for pure `caps: []` core (compose at host layer) |

## Known Limitations

- Optional `Blob.lzma_data` (field 4), deprecated `OBSOLETE_bzip2_data` (field 5), `lz4_data` (field 6), and `zstd_data` (field 7) are parsed and classified in `BlobView.compression` and return `OsmError.UnsupportedCompression { kind }` when decoded (matching upstream `b-r-u/osmpbf 0.3.8`, which only decodes `raw` and `zlib_data`).
- Repeated scalar fields in `osmformat.proto` (`keys`, `vals`, `refs`, `id`, `lat`, `lon`, `keys_vals`, `roles_sid`, `memids`, `types`, `DenseInfo.*`) expect canonical `[packed = true]` wire encoding (`WIRE_LEN`).
- Disk I/O, `mmap`, and multi-threaded `rayon` dispatch are intentionally omitted so the library remains `caps: []`, `0 unsafe`, and freestanding `wasm32-unknown-unknown` compatible.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `osmpbf` 0.3.8 using identical fixtures, identical FNV-1a 64-bit output checksums (`8169825507091493097`), ABBA interleaving, and `5×` liveness gates. Full harness and all 206 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 202-osmpbf Benchmark Workload (OpenStreetMap PBF `*.osm.pbf` Binary Codec)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.701 ms/call | 0.903 ms/call | **Blood 1.29× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 2132 KiB | 2664 KiB | -20% |
| **Native ELF binary** (stripped release) | 181.6 KiB | 380.1 KiB | -52% |
| **Release build time** (cold) | 2.8s | 15.5s | 5.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.962 ms/call | 1.635 ms/call | **Blood 1.70× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 53.9 KiB / **17.3 KiB** | 113.2 KiB / 41.9 KiB | -59% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 37.2 KiB / **13.8 KiB** | 86.1 KiB / 37.4 KiB | -63% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=34 executed=34 passed=34 failed=0 skipped=0 refused=0` (0.99s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.29× faster natively** (`0.701 ms` vs `0.903 ms`) and **Blood is 1.70× faster in WASM32** (-63% `Oz` gz), with `0 unsafe`, `caps: []`, -52% native ELF, and -20% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

Inspired by `b-r-u/osmpbf` (`0.3.8`, Johannes Hofmann, MIT OR Apache-2.0) and the OpenStreetMap PBF format specification (`fileformat.proto` & `osmformat.proto`, Scott A. Crosby, MIT). See [`NOTICE.md`](NOTICE.md) and [`LICENSE`](LICENSE) (Apache License, Version 2.0).
