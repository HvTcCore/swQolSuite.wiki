# [Unofficial] swQolSuite wiki. Original wiki (PieKing1215) [here](https://github.com/PieKing1215/swQolSuite/wiki)

To build/run the mod from source I think it should be as easy as
1) [Install Rust](https://www.rust-lang.org/tools/install)
2) `git clone https://github.com/HvTcCore/swQolSuite.git` // Or original source: `git clone https://github.com/PieKing1215/swQolSuite.git`
3) `cd swQolSuite`
2) Run `cargo build --release` to build exe & dll (they end up in `./target/x86_64-pc-windows-msvc/release/`)<br/>
OR do `cargo run --release` to build & run it directly

If you have trouble [open an issue](https://github.com/HvTcCore/swQolSuite/issues/new) and I can update these instructions.

[`src/main.rs`](https://github.com/HvTcCore/swQolSuite/blob/main/src/main.rs) has the entrypoint for the injector exe<br/>
[`src/lib.rs`](https://github.com/HvTcCore/swQolSuite/blob/main/src/lib.rs) has the entrypoint for the dll