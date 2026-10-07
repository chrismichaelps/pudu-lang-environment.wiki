<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Worked Programs

The repository's [`examples/`](https://github.com/chrismichaelps/pudu-lang-environment/tree/main/examples) directory holds complete programs, each answering 0 when it behaves as described. CI runs every one.

| Program | Shows |
| --- | --- |
| `QuickStart` | loading `.env`, typed reads, required keys, a description without values |
| `Layered` | the environment cascade, expansion across layers, and both overwrite rules |
| `TypedSettings` | a derived settings record with a secret, a default, an optional field, and a validator |
| `Configured` | loaded variables layered over `Std.App.Config` settings |
| `ChildProcess` | handing loaded values to an isolated child process |
| `InMemory` | text and byte sources, export syntax, expansion with fallbacks, trimming, and an encoding |

```sh
git clone https://github.com/chrismichaelps/pudu-lang-environment
cd pudu-lang-environment
pudu install --locked
pudu run examples/QuickStart.pudu
```

The programs in this book are listed in full in their chapters:

| Program | Chapter |
| --- | --- |
| `Ex01First` | [Getting Started](Getting-Started) |
| `Ex02Format` | [The File Format](The-File-Format) |
| `Ex03Expansion` | [Variable Expansion](Variable-Expansion) |
| `Ex04Cascade` | [Options And Discovery](Options-And-Discovery) |
| `Ex05Strict` | [Problems And Strictness](Problems-And-Strictness) |
| `Ex09Encodings` | [Sources And Encodings](Sources-And-Encodings) |
| `Ex06Variables` | [Variables And Secrets](Variables-And-Secrets) |
| `Ex07Child` | [Child Processes](Child-Processes) |
| `Ex08Settings` | [Typed Settings](Typed-Settings) |
| `Ex10Configuration` | [Application Configuration](Application-Configuration) |
