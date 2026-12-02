# Demeter Specs

Shared interface definitions among different components.

## Registration and claim

`ProvisionalService` (`proto/demeter/ops/v1alpha/provisional.proto`) and the
`ProjectService.FetchClaim` / `ClaimProject` RPCs implement the protocol through
which a coding agent with no Demeter account registers a provisional testnet
project, and a person later claims it. Their behaviour, authentication and
status codes are described by the registration-and-claim contract
(`solution/devex/contracts/registration-and-claim.md` in the Demeter domain),
section "gRPC in fabric", which is normative for field names and status codes.

## Contributing

To run the project will need to have the [buf CLI](https://buf.build/docs/installation) installed. The buf will generate the code from the proto files.

### Required plugins

Buf will require some plugins to generate the rust code. Execute the commands below to install them.
The versions are pinned: newer releases generate different code, so `buf generate` would rewrite
files whose protos did not change.

```sh
cargo install --locked protoc-gen-prost --version 0.3.1
cargo install --locked protoc-gen-prost-serde --version 0.3.0
cargo install --locked protoc-gen-tonic --version 0.4.0
cargo install --locked protoc-gen-prost-crate --version 0.4.1
```

`gen/rust/Cargo.toml` is also the template the `prost-crate` plugin regenerates the crate manifest
from, so dependency and feature changes are made there and survive `buf generate`.

### Generate code

After the requirements are installed, use the buf to generate the code. The buf will use the `buf.gen.yaml` configuration.

```sh
buf generate
```
