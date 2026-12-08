# C# One

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v1"><img src="docs/covers/c-sharp-one-v1.png" alt="Capa C# One volume 1" width="180"></a>
  <a href="https://www.pensarbem.com.br/c-sharp-one-v2"><img src="docs/covers/c-sharp-one-v2.png" alt="Capa C# One volume 2" width="180"></a>
</p>


A Prefeitura de Nova Esperança precisa ir ao ar em 1º de junho. O volume 1 ensina a linguagem: tipos, null, records, o domínio do protocolo. O volume 2 é .NET de verdade: ASP.NET Core, EF Core, PostgreSQL, autenticação, teste e Docker. Os snapshots em `pt/v2/estados/` são a API **naquele capítulo** — para você ver o sistema crescer, não só o final.

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v1)
</p>
<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v2)
</p>

## O sistema que os dois volumes constroem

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


## Como acompanhar o livro

O e-book ensina; esta pasta deixa o programa rodando. Entre em `pt/v1`, construa a imagem e abra um terminal nela. Cada capítulo do livro tem uma pasta de exemplos — a versão do arquivo **naquele ponto da história**, não a versão final.

```bash
cd pt/v1
docker build -t livro .
docker run --rm -it -v "${PWD}:/projeto" livro bash
```

No PowerShell o volume é `"${PWD}:/projeto"`. O projeto final, quando existe, é o sistema inteiro no estado do último capítulo — útil para ver o desenho completo depois de ter construído as peças.


No volume 2, o projeto final está em `pt/v2/prefeitura/`.

## Com quem este livro conversa

- **[C# One · volume 2](pt/v2/)** — a prefeitura sai do console e vira API, banco e usuário de verdade
- **[SQL One](../sql-one/)** — o SQL que o EF Core gera — e o que você escreve quando ele não basta
- **[Docker One](../docker-one/)** — o container da API e do PostgreSQL
- **[Java One](../java-one/)** — o mesmo desenho de API (rota, serviço, repositório) noutra plataforma

## Licença

O código é MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
