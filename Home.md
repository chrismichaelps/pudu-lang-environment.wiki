<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Pudu Environment

pudu-lang-environment is a package for Pudu, written in Pudu, that loads `.env` files. A program's secrets stay in files kept out of version control; the package reads them, layers them over the process environment, and answers typed values. No problem, description, or rendering the package produces ever contains a value it read, and nothing is thrown: every refusal is a `Problem` the caller can match on.

This wiki documents the 0.1.0 API. Every program in it was checked with `pudu check` and run with `pudu run` against `@chrismichaelps/pudu-lang-environment@0.1.0` on Pudu 0.1.3, and every output shown is what it printed. The versioned design notes live in the repository [`wiki/`](https://github.com/chrismichaelps/pudu-lang-environment/tree/main/wiki) directory.

## Reading the book

The chapters follow the order in which you meet the API. New readers should begin with [Getting Started](Getting-Started), then continue through Parts I–III. The [Reference Index](Reference-Index) lists every module and function on one page.

### Part I — Reading files

1. [Getting Started](Getting-Started)
2. [The File Format](The-File-Format)
3. [Variable Expansion](Variable-Expansion)

### Part II — Loading

4. [Options And Discovery](Options-And-Discovery)
5. [Problems And Strictness](Problems-And-Strictness)
6. [Sources And Encodings](Sources-And-Encodings)

### Part III — Using the values

7. [Variables And Secrets](Variables-And-Secrets)
8. [Child Processes](Child-Processes)
9. [Typed Settings](Typed-Settings)
10. [Application Configuration](Application-Configuration)

The [Worked Programs](Worked-Programs) appendix lists the runnable programs shipped in the repository.

## Repository

- [Source](https://github.com/chrismichaelps/pudu-lang-environment)
- [Release 0.1.0](https://github.com/chrismichaelps/pudu-lang-environment/releases/tag/v0.1.0)
- [Pudu language](https://github.com/chrismichaelps/pudu-lang)
