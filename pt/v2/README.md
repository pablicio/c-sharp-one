# C# One · volume 2

<p align="center">
  <a href="../../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="../v1/"><img src="https://img.shields.io/badge/v1-Linguagem-6b7280?style=for-the-badge" alt="Volume 1 · Fundamentos"></a>
  <a href="../v2/"><img src="https://img.shields.io/badge/v2-ASPNET-009739?style=for-the-badge" alt="Volume 2 · ASP.NET Core"></a>
</p>
<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v2"><img src="../../docs/covers/c-sharp-one-v2.png" alt="Capa C# One volume 2" width="220"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v2"><img src="https://img.shields.io/badge/Prévia-Pensar_Bem-009739?style=for-the-badge" alt="Prévia e compra"></a>
</p>

A prefeitura vira API. `prefeitura/` é o sistema; `estados/` guarda o recorte de cada capítulo. EF Core sobre o SQL que você já sabe escrever à mão.

```mermaid
flowchart LR
  HTTP[HTTP] --> API[ASP.NET Core]
  API --> EF[EF Core]
  EF --> PG[(PostgreSQL)]
```


## Rodar

O livro está em pensarbem.com.br. Aqui é o laboratório: o código da página, na ordem dos capítulos. Nesta pasta, monte a imagem e abra um terminal.

```bash
cd .
docker build -t livro .
docker run --rm -it -v "${PWD}:/projeto" livro bash
```

No PowerShell o volume fica `"${PWD}:/projeto"`. Quando tem `projeto-final/` (ou `projeto/`), é o sistema no último capítulo.


## Com quem este livro conversa

- **[Volume 1](../v1/)** — o domínio que esta API serve
- **[SQL One](../../../sql-one/)** — o SQL por trás do EF Core
