# C# One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="../pt/v1/"><img src="https://img.shields.io/badge/v1-Language-009739?style=for-the-badge" alt="Volume 1 · Fundamentals"></a>
  <a href="../pt/v2/"><img src="https://img.shields.io/badge/v2-ASPNET-009739?style=for-the-badge" alt="Volume 2 · ASP.NET Core"></a>
</p>
<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v1"><img src="../docs/covers/c-sharp-one-v1-en.png" alt="C# One volume 1 cover" width="180"></a>
  <a href="https://www.pensarbem.com.br/c-sharp-one-v2"><img src="../docs/covers/c-sharp-one-v2-en.png" alt="C# One volume 2 cover" width="180"></a>
</p>


Nova Esperança City Hall has to go live on June 1st. Volume 1 teaches the language: types, null, records, the protocol domain. Volume 2 is real-world .NET: ASP.NET Core, EF Core, PostgreSQL, authentication, tests and Docker. Snapshots under `pt/v2/estados/` are the API **at that chapter**.

| Volume | Code | Book |
|---|---|---|
| **1 · Fundamentals** | [open](../pt/v1/) | [preview](https://www.pensarbem.com.br/c-sharp-one-v1) |
| **2 · ASP.NET Core** | [open](../pt/v2/) | [preview](https://www.pensarbem.com.br/c-sharp-one-v2) |

## The system the two volumes build

```mermaid
flowchart TB
  subgraph v1 [Volume 1 · fundamentos]
    DOM[Domínio da prefeitura] --> TIPOS[Tipos, records, interfaces]
  end
  subgraph v2 [Volume 2 · .NET]
    HTTP[HTTP] --> API[ASP.NET Core]
    API --> DI[Injeção de dependência]
    API --> EF[EF Core]
    EF --> PG[(PostgreSQL)]
    API --> TEST[xUnit]
  end
  v1 --> v2
```


## Run this

The book is at pensarbem.com.br. This folder is the lab: code from each page, in chapter order. Open `pt/v1`, build the image, start a shell.

```bash
cd pt/v1
docker build -t book .
docker run --rm -it -v "${PWD}:/projeto" book bash
```

In PowerShell the volume is `"${PWD}:/projeto"`. If `projeto-final/` (or `projeto/`) is there, that is the system at the last chapter.


## How this book connects

- **[C# One · volume 2](../pt/v2/)** — city hall leaves the console and becomes a real API, database and users
- **[SQL One](../../sql-one/en/README.md)** — the SQL EF Core generates — and what you write when it is not enough
- **[Docker One](../../docker-one/en/README.md)** — the API and PostgreSQL containers
- **[Java One](../../java-one/en/README.md)** — the same API shape (route, service, repository) on another platform

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
