# Changelog

All notable changes to `osmpbf` (`Blood-Libs/osmpbf`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- Complete pure-Blood (`caps: []`, `0 unsafe`, zero external dependencies) OpenStreetMap PBF (`*.osm.pbf`) binary reader, zero-allocation streaming decoder, and canonical writer targeting Blood `v0.0.26` (native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown`).
- **Wire & Framing (`proto.blood`, `blob.blood`):** `ProtoReader`, `PackedVarintIter`, `BlobIter` with strict spec bounds (`<= 64 KiB` header, `<= 32 MiB` blob), `next_header_skip_blob`, `read_blob_at`, zero-copy `blob_raw_slice`, and reusable-scratch `decode_blob_into`.
- **Pure-Blood ZLIB (`zlib.blood`):** RFC 1950 ZLIB + RFC 1951 DEFLATE (stored, fixed Huffman, dynamic Huffman) inflate/deflate + Adler-32 checksum with anti-zip-bomb `OsmLimits` and zero-allocation `zlib_decompress_into_slice`.
- **`OSMHeader` (`header.blood`):** `HeaderBBox`, zero-alloc `HeaderBlockView` + `HeaderFeatureIter`, and owned `HeaderBlock`.
- **`OSMData` (`primitive.blood`):** zero-copy `StringTableView`, O(1) stack-indexed `StringTableIndex`, `OwnedStringTable`, `PrimitiveBlockView`, and zero-allocation iterators for all 5 `PrimitiveGroup` element types (`Node`, `DenseNodes` + `DenseInfo`, `Way` + `LocationsOnWays`, `Relation`, `ChangeSet`), plus `PrimitiveBlockElementIter`, `OsmRawElementIter`, and `OsmReader`.
- **Canonical Writer (`writer.blood`):** `OsmPbfWriter` and `PrimitiveBlockBuilder` with deduplicated `StringTable` (index `0` reserved for `""`), delta encoding, and `Raw` / `Zlib` framing.
- **Test & Verification Suite:** 34 BIR VM tests including `@budget(max_heap_allocs: 0)` proofs across `BlobIter`, `DenseNodeIter`, `WayRefIter`, `RelationMemberIter`, `OsmRawElementIter`, and ZLIB `decode_blob_into`, Node.js `zlib.deflateSync` dynamic Huffman interop vectors, `std.Tape` property round-trips, and zero-trap fuzz tests.
