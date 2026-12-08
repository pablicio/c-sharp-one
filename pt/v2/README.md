# C# One · volume 2

<p align="center">
  <a href="../../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v2"><img src="../../docs/covers/c-sharp-one-v2.png" alt="Capa C# One volume 2" width="220"></a>
</p>

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v2)
</p>

A prefeitura vira API. `prefeitura/` é o sistema; `estados/` guarda o recorte de cada capítulo. EF Core sobre o SQL que você já sabe escrever à mão.

```mermaid
flowchart LR
  HTTP[HTTP] --> API[ASP.NET Core]
  API --> EF[EF Core]
  EF --> PG[(PostgreSQL)]
```


## Como acompanhar o livro

O e-book ensina; esta pasta deixa o programa rodando. Entre em `.`, construa a imagem e abra um terminal nela. Cada capítulo do livro tem uma pasta de exemplos — a versão do arquivo **naquele ponto da história**, não a versão final.

```bash
cd .
docker build -t livro .
docker run --rm -it -v "${PWD}:/projeto" livro bash
```

No PowerShell o volume é `"${PWD}:/projeto"`. O projeto final, quando existe, é o sistema inteiro no estado do último capítulo — útil para ver o desenho completo depois de ter construído as peças.


## Com quem este livro conversa

- **[Volume 1](../v1/)** — o domínio que esta API serve
- **[SQL One](../../../sql-one/)** — o SQL por trás do EF Core
