# C# One

<p align="center">
  <a href="../README.md"><img src="https://img.shields.io/badge/PT-Português-6b7280?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="README.md"><img src="https://img.shields.io/badge/EN-English-1D4ED8?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v1"><img src="../docs/covers/c-sharp-one-v1-en.png" alt="C# One volume 1 cover" width="180"></a>
  <a href="https://www.pensarbem.com.br/c-sharp-one-v2"><img src="../docs/covers/c-sharp-one-v2-en.png" alt="C# One volume 2 cover" width="180"></a>
</p>


Nova Esperança City Hall has to go live on June 1st. Volume 1 teaches the language: types, null, records, the protocol domain. Volume 2 is real-world .NET: ASP.NET Core, EF Core, PostgreSQL, authentication, tests and Docker. Snapshots under `pt/v2/estados/` are the API **at that chapter**.

<p align="center">
  [![Preview](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v1)
</p>
<p align="center">
  [![Preview](https://img.shields.io/badge/Pensar_Bem-preview-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v2)
</p>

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


## How to follow the book

The e-book teaches; this folder lets the program run. Open `pt/v1`, build the image and start a shell. Each chapter has an examples folder — the file **as it stood at that point in the story**, not the finished system.

```bash
cd pt/v1
docker build -t book .
docker run --rm -it -v "${PWD}:/projeto" book bash
```

In PowerShell the volume is `"${PWD}:/projeto"`. The final project, when present, is the whole system at the last chapter — useful once you have built the pieces.


## How this book connects

- **[C# One · volume 2](../pt/v2/)** — city hall leaves the console and becomes a real API, database and users
- **[SQL One](../../sql-one/en/README.md)** — the SQL EF Core generates — and what you write when it is not enough
- **[Docker One](../../docker-one/en/README.md)** — the API and PostgreSQL containers
- **[Java One](../../java-one/en/README.md)** — the same API shape (route, service, repository) on another platform

## License

Companion code is MIT (Thiago Nogueira / Editora Pensar Bem). Book text, covers and art belong to the publisher.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [technology catalog](https://www.pensarbem.com.br/tecnologia)
