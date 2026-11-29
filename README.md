# Code Bundler CLI (.NET)

A **command-line tool in C# / .NET 8**, built with **System.CommandLine**. It bundles the code files in the current folder into one output file.

Built independently as part of a development training program, following a written specification.

## Commands

### `bundle`

Bundles the code files in the current folder into one file.

| Option | Alias | Description |
|---|---|---|
| `--output` | `-o` | Output file path and name |
| `--language` | `-lang` | **Required.** One or more languages: `c#`, `java`, `python`, `css`, `javaScript`, `typeScript`, `html`, `sql`, or `all` |
| `--note` | `-n` | `true` / `false`: write each file's name before its code |
| `--sort` | `-s` | `alphabet` (default) or `type`: sort files by name or by extension |
| `--remove-empty-lines` | `-rel` | `true` / `false`: remove empty lines |
| `--author` | `-a` | Author name, written at the top of the file |

Every option is validated. An invalid value shows an error message that lists the allowed values.

Example:

```bash
package bundle -o bundle.txt -lang c# javaScript -n true -s type -rel true -a "Tzahala"
```

### `create-rsp`

Asks for each option one by one and checks every answer. If an answer is invalid, it shows the allowed values and asks again. At the end it saves a response file (`File.rsp`) with the full `bundle` command and all the chosen options.

```bash
package create-rsp
```

## Tech stack

C# · .NET 8 · System.CommandLine · LINQ · File I/O

## Build

```bash
cd package
dotnet build
dotnet run -- bundle -o out.txt -lang all
```
