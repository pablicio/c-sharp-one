# C# One — companion source code

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v1"><img src="../docs/covers/c-sharp-one-v1-en.png" alt="Cover C# One Volume 1: C# Fundamentals" width="180"></a>
  <a href="https://www.pensarbem.com.br/c-sharp-one-v2"><img src="../docs/covers/c-sharp-one-v2-en.png" alt="Cover C# One Volume 2: Real-World .NET" width="180"></a>
</p>

**C# fundamentals and real-world .NET — the city hall that has to go live on June 1st.**

Official examples, Docker images and final projects for the **C# One** series from [Editora Pensar Bem](https://www.pensarbem.com.br/tecnologia). The e-book is not in this repository. What you get here is the code the book builds, chapter by chapter, so you can run it, break it and fix it.

<p align="center">
  [![Preview and buy](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v1)
  [![Portuguese edition](https://img.shields.io/badge/Edição-português-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v1)
</p>
<p align="center">
  [![Preview and buy](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v2)
  [![Portuguese edition](https://img.shields.io/badge/Edição-português-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v2)
</p>

## Why this repository exists

Every Pensar Bem programming book teaches by building a real system. This repository is the lab bench: one folder per chapter, the file as it stood at that point in the story, a Dockerfile with pinned versions, and a final project when the volume ships a full system.

Search terms this archive is built to answer: source code C# .NET ASP.NET Core Entity Framework PostgreSQL xUnit.

## Volumes in this repository

| Book | Folder | Page |
|---|---|---|
| C# One · Volume 1: C# Fundamentals | [../pt/v1/](../pt/v1/) | [https://www.pensarbem.com.br/c-sharp-one-v1](https://www.pensarbem.com.br/c-sharp-one-v1) |
| C# One · Volume 2: Real-World .NET | [../pt/v2/](../pt/v2/) | [https://www.pensarbem.com.br/c-sharp-one-v2](https://www.pensarbem.com.br/c-sharp-one-v2) |

## How to run it

1. Clone this repository.
2. Open the volume folder. English trees live under `en/v1` when the English edition has its own filenames; otherwise use `pt/v1` (chapter slugs match the Portuguese edition, which the English book also uses).
3. Follow that folder's README for the Docker command.

```bash
git clone <this-repo-url> c-sharp-one
cd c-sharp-one/pt/v1
```

In PowerShell the Docker volume is `"${PWD}:/projeto"`.

## The book, not the zip

PDF and EPUB — story, commented failures and a free preview — live at [pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia). If a file appears in more than one chapter, each chapter folder keeps the version from that point in the book.

### C# One — Volume 1: C# Fundamentals

C# from scratch, before any web framework: types, null, strings, decisions, loops, methods, exceptions, classes, encapsulation, enums, records, collections, lambdas, LINQ, files, dates, interfaces, and composition. One project follows Maple Junction's city government as it replaces a 2004 system with a unified platform in six months. Volume 1 lays the foundation for the .NET work in Volume 2.

Code: `pt/v1/` (Portuguese filenames, same programs). Book: [https://www.pensarbem.com.br/c-sharp-one-v1](https://www.pensarbem.com.br/c-sharp-one-v1).
### C# One — Volume 2: Real-World .NET

Maple Junction's city platform, from its first HTTP request to launch: ASP.NET Core, dependency injection, configuration, logging, EF Core with PostgreSQL, migrations, DTOs, validation, async, standardized errors, authentication, testing, architecture, Docker, and CI. The second volume of C# One.

Code: `pt/v2/` (Portuguese filenames, same programs). Book: [https://www.pensarbem.com.br/c-sharp-one-v2](https://www.pensarbem.com.br/c-sharp-one-v2).


## Languages

- **Português:** [../README.md](../README.md) and code under `pt/`.
- **English:** this page. English-named sources, when they exist, live under `en/`.

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher and are not in this repository.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
