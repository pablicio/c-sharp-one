# C# One — código-fonte dos livros

<p align="center">
  <a href="README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v1"><img src="docs/covers/c-sharp-one-v1.png" alt="Capa C# One Volume 1 · Fundamentos de C#" width="180"></a>
  <a href="https://www.pensarbem.com.br/c-sharp-one-v2"><img src="docs/covers/c-sharp-one-v2.png" alt="Capa C# One Volume 2 · .NET de verdade" width="180"></a>
</p>

**Fundamentos de C# e .NET de verdade — a prefeitura que precisa ir ao ar em 1º de junho.**

Acervo oficial de exemplos, Docker e projetos finais da série **C# One**, da [Editora Pensar Bem](https://www.pensarbem.com.br/tecnologia). O e-book não entra neste repositório: aqui está o código que o livro constrói, capítulo a capítulo, para você rodar, quebrar e consertar.

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v1)
</p>

<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v2)
</p>

## Por que este repositório existe

Cada livro da Pensar Bem ensina construindo um sistema de verdade. Este repositório é o laboratório: pastas por capítulo, a versão do arquivo naquele ponto da história, o Dockerfile com as versões fixadas e, quando o volume fecha um sistema, o projeto final.

Palavras que o leitor busca e que este acervo cobre: código-fonte C# .NET ASP.NET Core Entity Framework PostgreSQL xUnit.

## Volumes neste repositório

| Livro | Pasta | Página |
|---|---|---|
| [C# One · Volume 1 · Fundamentos de C#](pt/v1/) | [`pt/v1/`](pt/v1/) | [https://www.pensarbem.com.br/c-sharp-one-v1](https://www.pensarbem.com.br/c-sharp-one-v1) |
| [C# One · Volume 2 · .NET de verdade](pt/v2/) | [`pt/v2/`](pt/v2/) | [https://www.pensarbem.com.br/c-sharp-one-v2](https://www.pensarbem.com.br/c-sharp-one-v2) |

## Como usar

1. Clone este repositório (ou baixe só o volume que está lendo).
2. Entre na pasta do volume, em português: `pt/v1`, `pt/v2`, …
3. Siga o `README.md` da pasta — o comando Docker está lá.
4. Abra a pasta `capitulos/` do capítulo que está lendo e rode o arquivo.

```bash
git clone <url-deste-repositorio> c-sharp-one
cd c-sharp-one/pt/v1
```

No PowerShell o volume do Docker é `"${PWD}:/projeto"`.

## O livro, não o zip

O PDF e o EPUB — com a história, os erros comentados e a prévia grátis — ficam em [pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia). Este código é o acompanhamento. Se um arquivo aparece em mais de um capítulo, a pasta de cada capítulo guarda a versão daquele ponto do livro.

### C# One — Volume 1 · Fundamentos de C#

C# do zero, antes de qualquer framework web: tipos, null, strings, decisões, laços, métodos, exceções, classes, encapsulamento, enums, records, coleções, lambdas, LINQ, arquivos, datas, interfaces e composição. Tudo para resolver os problemas da Prefeitura de Nova Esperança, que tem seis meses para trocar um sistema de 2004 por uma plataforma única. O primeiro volume de C# One — o chão sobre o qual o .NET do volume 2 é construído.

Código em [`pt/v1/`](pt/v1/). Livro: [https://www.pensarbem.com.br/c-sharp-one-v1](https://www.pensarbem.com.br/c-sharp-one-v1).
### C# One — Volume 2 · .NET de verdade

A plataforma da Prefeitura de Nova Esperança, da primeira requisição HTTP ao lançamento de 1º de junho: ASP.NET Core, injeção de dependência, configuração, logs, EF Core com PostgreSQL, migrations, DTOs, validação, async, erros padronizados, autenticação, testes, arquitetura, Docker e CI. O segundo volume de C# One.

Código em [`pt/v2/`](pt/v2/). Livro: [https://www.pensarbem.com.br/c-sharp-one-v2](https://www.pensarbem.com.br/c-sharp-one-v2).


## Idiomas

- **Português:** código em `pt/`, documentação neste README.
- **English:** [en/README.md](en/README.md). Quando a edição em inglês tem nomes de arquivo próprios, o código fica em `en/v1`, `en/v2`, …

## Licença

O código deste acervo está sob a licença MIT (Thiago Nogueira / Editora Pensar Bem). O texto, as capas e as artes dos livros são da editora e não entram neste repositório.

— [Editora Pensar Bem](https://www.pensarbem.com.br) · [catálogo de tecnologia](https://www.pensarbem.com.br/tecnologia)
