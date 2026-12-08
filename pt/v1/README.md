# C# One · volume 1

<p align="center">
  <a href="../../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="../v1/"><img src="https://img.shields.io/badge/v1-Linguagem-009739?style=for-the-badge" alt="Volume 1 · Fundamentos"></a>
  <a href="../v2/"><img src="https://img.shields.io/badge/v2-ASPNET-6b7280?style=for-the-badge" alt="Volume 2 · ASP.NET Core"></a>
</p>
<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v1"><img src="../../docs/covers/c-sharp-one-v1.png" alt="Capa C# One volume 1" width="220"></a>
</p>

<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v1"><img src="https://img.shields.io/badge/Prévia-Pensar_Bem-009739?style=for-the-badge" alt="Prévia e compra"></a>
</p>

Fundamentos de C# no balcão da prefeitura: o cidadão vira objeto, o protocolo vira record, o null deixa de fingir que é zero.

```mermaid
flowchart LR
  PROTO[Protocolo] --> DOM[Domínio]
  DOM --> TIPOS[Tipos / records / interfaces]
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

- **[Volume 2](../v2/)** — a API, o banco e o 1º de junho
