# tett23

- [Golem](https://tett23.github.io/golem/) — コマンドラインと CI で動く組版システム。同じ入力から同じバイト列の PDF を組む。
- [Aleph](https://tett23.github.io/aleph/) — 本と PDF をつくることに特化した執筆・組版環境。
- [peg-hs](https://tett23.github.io/peg-hs/) — Haskell parsers from PEG grammars, with left recursion as written.
- [NablaSKK](https://tett23.github.io/nablaskk/) — AquaSKK の入力エンジンを Rust で再実装した macOS の SKK。

開発手順は [CONTRIBUTING](.github/CONTRIBUTING.md) を参照してください。CI は adr-guard v0.14.0 で ADR を検査します。

## 文書変更時の CI

ビルドやテストの入力に当たらない文書だけを変更したときは、CI でビルドとテストを省略する。文書、ADR、記録に必要な検査は実行する。コード、設定、ビルド・テストの入力を含む変更では、既存の検査を実行する。 [workflow](.github/workflows/ci.yml)
