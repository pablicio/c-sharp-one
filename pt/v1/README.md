# C# One — Volume 1 · Fundamentos de C#

<p align="center">
  <a href="../../README.md"><img src="https://img.shields.io/badge/PT-Português-009739?style=for-the-badge" alt="Português"></a>
  &nbsp;
  <a href="../../en/README.md"><img src="https://img.shields.io/badge/EN-English-6b7280?style=for-the-badge" alt="English"></a>
</p>


<p align="center">
  <a href="https://www.pensarbem.com.br/c-sharp-one-v1">
    <img src="../../docs/covers/c-sharp-one-v1.png" alt="Capa do livro C# One Volume 1 · Fundamentos de C#, Editora Pensar Bem" width="260">
  </a>
</p>


<p align="center">
  [![Prévia e compra](https://img.shields.io/badge/Pensar_Bem-prévia_e_compra-009739?style=for-the-badge)](https://www.pensarbem.com.br/c-sharp-one-v1)
</p>

Código-fonte oficial para acompanhar o livro **C# One: Volume 1 · Fundamentos de C#**. Exemplos por capítulo, ambiente Docker e o projeto que o livro constrói. O e-book (PDF/EPUB) fica em [https://www.pensarbem.com.br/c-sharp-one-v1](https://www.pensarbem.com.br/c-sharp-one-v1).

C# do zero, antes de qualquer framework web: tipos, null, strings, decisões, laços, métodos, exceções, classes, encapsulamento, enums, records, coleções, lambdas, LINQ, arquivos, datas, interfaces e composição. Tudo para resolver os problemas da Prefeitura de Nova Esperança, que tem seis meses para trocar um sistema de 2004 por uma plataforma única. O primeiro volume de C# One — o chão sobre o qual o .NET do volume 2 é construído.

## Como executar

Abra esta pasta no terminal. Com o Docker instalado e aberto:

```bash
docker build -t csharp-one-v1 .
docker run --rm -it -v "${PWD}:/projeto" csharp-one-v1 bash
```

No PowerShell o volume é `"${PWD}:/projeto"`.

Cada capítulo do livro tem uma pasta em `capitulos/` (ou o equivalente deste volume). Entre na pasta do capítulo que está lendo e rode o arquivo. O primeiro é:

`capitulos/00-antes-de-comecar/Program.cs`

## O que tem neste volume

- `capitulos/` — um arquivo por exemplo, na ordem do livro
- `Dockerfile` — versões fixadas para repetir a saída da página
- projeto final, quando o volume fecha um sistema (`projeto-final/`, `projeto/` ou equivalente)

### Arquivos por capítulo

| Capítulo | Arquivos |
|---|---|
| `00-antes-de-comecar` | `Program.cs` |
| `03-afinal-o-que-e-csharp` | `global.json` |
| `04-o-primeiro-programa` | `Protocolo.csproj`, `Program.cs` |
| `05-variaveis` | `Program.cs` |
| `06-tipos` | `Program.cs` |
| `07-null` | `Program.cs` |
| `08-strings` | `Program.cs` |
| `09-decisoes` | `Program.cs` |
| `10-repeticao` | `Program.cs` |
| `11-metodos` | `Program.cs` |
| `12-excecoes` | `Program.cs` |
| `13-o-cidadao-vira-um-objeto` | `Cidadao.cs`, `Program.cs` |
| `14-encapsulamento` | `Solicitacao.cs`, `Program.cs` |
| `15-enums` | `StatusSolicitacao.cs`, `Csv.cs`, `Solicitacao.cs` |
| `16-records` | `Protocolo.cs`, `Program.cs` |
| `17-criando-o-dominio` | `Secretaria.cs`, `Servidor.cs`, `Atendimento.cs`, `Solicitacao.cs`, `Program.cs` |
| `18-colecoes` | `Program.cs`, `Importacao.cs` |
| `19-lambdas` | `Filtros.cs`, `Program.cs` |
| `20-encontrando-cidadaos` | `Program.cs`, `Balcao.cs` |
| `21-relatorios` | `Relatorio.cs`, `LinhaRelatorio.cs` |
| `22-o-csv-de-2004` | `Importacao.cs`, `Relatorio.cs`, `Program.cs` |
| `23-datas-e-prazos` | `Csv.cs`, `Prazos.cs`, `Program.cs` |
| `24-a-reuniao-que-deu-errado` | `DIVIDA.md`, `Program.cs`, `Numerador.cs`, `Comprovante.cs`, `Balcao.cs` |
| `25-interfaces` | `INotificador.cs`, `NotificadorConsole.cs`, `NotificadorEmail.cs`, `Balcao.cs`, `Program.cs`, `NotificadorMultiplo.cs`, `NotificadorQueAnota.cs`, `Conferencia.cs` |
| `26-heranca-e-composicao` | `Pessoa.cs`, `Servidor.cs`, `Cidadao.cs`, `SolicitacaoEncerradaException.cs` |
| `27-da-pasta-a-solucao` | `Prefeitura.Dominio/Cidadao.cs`, `Protocolo/Program.cs` |


Se um arquivo aparece em mais de um capítulo, a pasta de cada capítulo guarda a versão daquele ponto do livro.

## Comprar o livro

- Página e prévia: [https://www.pensarbem.com.br/c-sharp-one-v1](https://www.pensarbem.com.br/c-sharp-one-v1)
- Catálogo de tecnologia: [https://www.pensarbem.com.br/tecnologia](https://www.pensarbem.com.br/tecnologia)


Série completa: [README da série](../../README.md).

Fonte: Editora Pensar Bem · https://www.pensarbem.com.br
