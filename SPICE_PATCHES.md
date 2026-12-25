# Spice patches

The changes this fork carries over [sjrusso8/spark-connect-rs](https://github.com/sjrusso8/spark-connect-rs) on the line Spice builds from. Check every row when the fork moves to a new base.

A guard is a test in [spiceai/spiceai](https://github.com/spiceai/spiceai) that the merge gate runs and that fails when the patch is missing; a test in this fork does not count ([definition](https://github.com/spiceai/spiceai/blob/trunk/docs/dev/fork_patches.md#what-counts-as-a-guard)).

Upstream base: [`1db643c`](https://github.com/sjrusso8/spark-connect-rs/commit/1db643c), the last upstream commit in this line's history.

**Loss** says how a missing patch would show: `silent` builds and behaves differently, `build` fails to compile in spiceai/spiceai, `none` changes nothing Spice ships.

| Patch | Commits | Loss | Guard in spiceai/spiceai | Upstream |
|---|---|---|---|---|
| Changes from Edmondo's fork: sessions are shared as `Arc<SparkSession>`, with `setCatalog` and `setDatabase`; `SparkError` is marked `Send` and `Sync` | `b5c0a50`, `df57379`, `4e40007`, `d937df5` | build | compiler | not proposed |
| An endpoint with `use_ssl` false is dialled over `http`, and a transport failure is returned as an error | `29b0634` | silent (connection failure); build for `SparkError::TonicTransportError`, which Spice matches | `a_non_tls_spark_endpoint_is_dialled_in_plaintext` and `a_non_tls_connection_string_resolves_to_an_http_endpoint` in `crates/data_components/src/spark_connect.rs`; compiler for the error variant | not proposed |
| An endpoint with `use_ssl` true is dialled with TLS using the native root certificates, and `use_ssl` is readable | `81b159c` | silent (connection failure); build for the `use_ssl` accessor | `a_tls_spark_endpoint_is_dialled_with_a_tls_handshake` in `crates/data_components/src/spark_connect.rs`; compiler for the accessor | not proposed |
| A session's bearer token can be replaced without rebuilding the session (`set_token`) | `e4ebb95` | build | compiler (`crates/data_components/src/spark_connect.rs` calls `set_token`) | not proposed |
| `user_agent` from the connection string replaces the library's default | `3dc74fe`, `8f04732` | silent (attribution); build for the four-part result of `parse_connection_string`, which Spice destructures | `a_connection_string_user_agent_replaces_the_client_default` in `crates/data_components/src/spark_connect.rs`; compiler for the parser result. The test covers reading the option; by reading, it would still pass if only `8f04732` were lost (unverified) | proposed, closed unmerged ([#95](https://github.com/sjrusso8/spark-connect-rs/pull/95)) |
| A connection string that fails to parse returns an error from `SparkSessionBuilder::remote` instead of panicking | `b594f2e` | build (unverified, by reading) | GAP: no ledger row | not proposed |
| Dependency version moves, mainly Arrow, DataFusion, `tonic` and `prost`; the `tls` feature is on by default | `ed91894`, `bf6309f`, `f6e0719`, `3044f81`, `8b5495f`, `75badc1`, `5f7c245`, `a6e8c21` | build (unverified, by reading) | GAP: no ledger row | not proposed |
| Lock file update and fork test fixes | `1d56998`, `18ae9bd` | none | not needed: nothing Spice builds changes | not proposed |
