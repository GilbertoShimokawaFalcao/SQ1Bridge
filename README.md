# SQ1 Bridge

**SQLite local, diretamente em JavaScript.**

SQ1 Bridge é uma biblioteca standalone que simplifica a integração de aplicações JavaScript com bancos SQLite. Oferece uma API de acesso a dados com CRUD, filtros, paginação, introspecção de schema e execução de SQL, sem exigir servidor ou instalação de dependências para uso no navegador.

**Versão da biblioteca:** 0.2

[Manual técnico em PDF](Manual_SQ1Bridge.pdf) · [Biblioteca JavaScript](SQ1Bridge.js)

## Recursos

- Arquivo único `SQ1Bridge.js`, com SQL.js e WebAssembly incorporados.
- Funcionamento offline, sem CDN ou backend obrigatório.
- Abertura de bancos SQLite, scripts SQL e contêineres criptografados compatíveis com SQ1.
- CRUD com parâmetros SQL, filtros e paginação.
- Mapeamento de tabelas, views, triggers, índices e relacionamentos.
- Exportação de metadados em JSON e Markdown.
- Exportação do banco em memória, preservando a proteção quando existente.

## Sumário

- [Instalação](#instalação)
- [Primeiros passos](#primeiros-passos)
- [Conexões](#conexões)
- [Consultas e CRUD](#consultas-e-crud)
- [Mapeamento do banco](#mapeamento-do-banco)
- [Execução de SQL](#execução-de-sql)
- [Persistência](#persistência)
- [Referência da API](#referência-da-api)
- [Segurança e limitações](#segurança-e-limitações)
- [Solução de problemas](#solução-de-problemas)
- [Créditos e licenciamento](#créditos-e-licenciamento)

## Instalação

Copie `SQ1Bridge.js` para seu projeto:

```text
MeuProjeto/
├── index.html
└── Shared/
    └── SQ1Bridge.js
```

Carregue a biblioteca antes do código da aplicação:

```html
<script src="Shared/SQ1Bridge.js"></script>
```

Se estiver na mesma pasta do HTML, use `src="SQ1Bridge.js"`. Não é necessário instalar o SQ1 para utilizar a biblioteca.

O nome global recomendado é `SQ1Bridge`. O alias `SQBridge` continua disponível para integrações já existentes. O formato de metadados `sqbridge.schema` e a criptografia SQCENC01 permanecem inalterados.

## Primeiros passos

Exemplo completo de HTML para abrir um banco e listar suas tabelas:

```html
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <title>SQ1Bridge - Exemplo</title>
</head>
<body>
  <input id="arquivo" type="file" accept=".sqlite,.sqlite3,.db,.sql,.sq1,.sqc">
  <input id="senha" type="password" placeholder="Senha (se necessário)">
  <button id="abrir">Abrir</button>
  <pre id="saida"></pre>
  <script src="Shared/SQ1Bridge.js"></script>
  <script>
    document.getElementById("abrir").onclick = async () => {
      const arquivo = document.getElementById("arquivo").files[0];
      const campo = document.getElementById("senha");
      const saida = document.getElementById("saida");
      const senha = campo.value;
      campo.value = "";
      if (!arquivo) {
        saida.textContent = "Selecione um arquivo.";
        return;
      }
      let banco;
      try {
        banco = await SQ1Bridge.abrir(arquivo, { senha });
        saida.textContent = JSON.stringify(
          banco.mapear().tabelas.map(t => t.nome), null, 2
        );
      } catch (erro) {
        saida.textContent = erro.message;
      } finally {
        banco?.fechar();
      }
    };
  </script>
</body>
</html>
```

## Conexões

```javascript
const banco = await SQ1Bridge.abrir(arquivo);
const protegido = await SQ1Bridge.abrir(arquivoProtegido, { senha });
```

| Entrada | Descrição |
| --- | --- |
| `.sqlite`, `.sqlite3`, `.db` | Banco SQLite binário |
| `.sq1`, `.sqc` | Contêiner protegido compatível com SQCENC01; exige senha |
| `.sql` | Script SQLite UTF-8 |
| `Uint8Array`, `ArrayBuffer` | Bytes do arquivo |
| String SQL | Requer `{ formato: "sql" }` |

O reconhecimento do contêiner protegido é feito pelo conteúdo, não pela extensão.

| Opção de `abrir` | Padrão | Descrição |
| --- | --- | --- |
| `senha` | `""` | Senha do contêiner protegido |
| `nome` | `""` | Nome da origem; pode ser obtido do File |
| `formato` | `"auto"` | `auto`, `sql` ou `sqlite` |

Cada chamada cria uma conexão independente em memória. No navegador, forneça um arquivo autorizado ou seus bytes; um caminho local como `C:\dados\banco.sqlite` não abre o arquivo diretamente.

## Consultas e CRUD

Os exemplos seguintes utilizam uma tabela fictícia `Produtos`. Execute-os em uma função assíncrona após carregar a biblioteca.

```javascript
const banco = await SQ1Bridge.abrir(`
  CREATE TABLE Produtos (
    Id INTEGER PRIMARY KEY,
    Nome TEXT NOT NULL,
    Valor REAL NOT NULL,
    Status TEXT DEFAULT 'Ativo'
  );
`, { formato: "sql" });

const produtos = banco.tabela("Produtos");
produtos.inserir({ Nome: "Monitor", Valor: 1500.90 });
```

### Consultar

```javascript
const lista = produtos.listar({
  filtro: { Status: "Ativo" },
  limite: 10,
  offset: 0,
  ordenarPor: "Id",
  desc: false
});
const produto = produtos.buscar({ Id: 1 }); // objeto ou null
```

| Opção de `listar` | Padrão | Descrição |
| --- | --- | --- |
| `filtro` | `{}` | Igualdade combinada com AND; null usa IS NULL |
| `limite` | `10` | Inteiro de 0 a 1000 |
| `offset` | `0` | Inteiro não negativo seguro |
| `ordenarPor` | Primeira coluna da PK, se existir | Coluna válida |
| `desc` | `false` | Ordem decrescente quando true |

Use uma ordenação estável para paginação. `listar` retorna um array de objetos e também permite consultar views.

### Atualizar e excluir

```javascript
const atualizacao = produtos.atualizar({ Id: 1 }, { Valor: 1400.90 });
const exclusao = produtos.excluir({ Id: 1 });
console.log(atualizacao.alteracoes, exclusao.alteracoes);
```

Inserção, atualização e exclusão retornam `{ alteracoes: número }`. Atualização e exclusão exigem filtro não vazio, mas podem afetar várias linhas. Use a chave primária para atingir um único registro.

Os valores são parametrizados. Tipos aceitos: string, número finito (inteiro seguro quando aplicável), booleano, null e Uint8Array. O CRUD de escrita é restrito a tabelas comuns; colunas geradas ou ocultas não aceitam escrita.

## Mapeamento do banco

```javascript
const schema = banco.mapear();
const json = JSON.stringify(schema, null, 2);
const markdown = banco.receitaMarkdown();
```

A receita `sqbridge.schema` versão 1 contém metadados de tabelas, colunas, afinidades SQLite, chaves primárias e estrangeiras, índices, defaults, views, triggers e definições SQL.

É útil para documentação, integração de módulos e ferramentas de desenvolvimento assistido por IA. Não inclui registros das tabelas, mas definições SQL e defaults podem conter informações sensíveis. Revise antes de compartilhar.

## Execução de SQL

```javascript
const resultado = banco.executar("SELECT * FROM Produtos LIMIT 10;");
console.log(resultado.resultados[0].colunas);
console.log(resultado.resultados[0].linhas);

banco.executar("CREATE TABLE Historico (Id INTEGER PRIMARY KEY);", {
  alterar: true
});
```

O retorno é `{ resultados, alterado }`. Cada resultado contém `colunas`, `linhas` (arrays de valores), `total` e `truncado`.

Por padrão, alterações não são aceitas. Use `{ alterar: true }` para DDL/DML na cópia em memória. A opção `limite` tem padrão 100 e máximo 1000; limita as linhas retornadas, não necessariamente o trabalho do motor. Use `LIMIT` no SQL quando apropriado.

O terminal executa o lote em uma cópia de trabalho e verifica a integridade e referências estrangeiras antes de adotar alterações. Não suporta ATTACH. Não execute SQL de origem desconhecida.

## Persistência

> **Importante:** alterações não são gravadas automaticamente no arquivo original. A aplicação é responsável por persistir os bytes exportados.

```javascript
async function baixarCopia(banco) {
  const bytes = await banco.exportar();
  const url = URL.createObjectURL(new Blob([bytes]));
  const link = document.createElement("a");
  link.href = url;
  link.download = banco.protegido ? "MinhaCopia.sq1" : "MinhaCopia.sqlite";
  document.body.append(link);
  link.click();
  link.remove();
  setTimeout(() => URL.revokeObjectURL(url), 3000);
}
```

`exportar()` retorna uma Promise de `Uint8Array`. Bancos comuns são exportados como SQLite; bancos protegidos mantêm o formato criptografado. O download não confirma a gravação no disco. Verifique o arquivo antes de encerrar a conexão:

```javascript
banco.fechar();
```

## Referência da API

| Método ou propriedade | Retorno / finalidade |
| --- | --- |
| `SQ1Bridge.abrir(source, options)` | Promise de conexão |
| `banco.nome` | Nome da origem |
| `banco.protegido` | Booleano de proteção |
| `banco.tabela(nome)` | Interface CRUD |
| `tabela.listar(options)` | Array de objetos |
| `tabela.buscar(filtro)` | Objeto ou null |
| `tabela.inserir(dados)` | `{ alteracoes }` |
| `tabela.atualizar(filtro, dados)` | `{ alteracoes }` |
| `tabela.excluir(filtro)` | `{ alteracoes }` |
| `banco.mapear()` | Objeto de metadados |
| `banco.receitaMarkdown()` | String Markdown |
| `banco.executar(sql, options)` | `{ resultados, alterado }` |
| `banco.exportar()` | Promise de Uint8Array |
| `banco.fechar()` | Encerra a conexão; idempotente |
| `SQ1Bridge.configurar(SQL)` | Injeção do motor para testes ou uso avançado |

## Segurança e limitações

- Contêiner SQCENC01: AES-GCM com chave derivada por PBKDF2. Requer Web Crypto em contexto seguro para operações criptográficas.
- Não é SQLCipher e não abre bancos SQLCipher.
- A biblioteca não persiste bancos, senhas ou chaves no armazenamento do navegador. A conexão e a chave permanecem em memória durante a sessão.
- `fechar()` libera a conexão, mas não garante apagamento forense da memória.
- Limite de entrada de 128 MiB; o consumo de memória pode ser superior ao tamanho do arquivo.
- Sem autosave, API HTTP ou acesso direto arbitrário ao disco. A aplicação deve implementar persistência e coordenação entre conexões, se necessário.
- Compatível com sintaxe SQLite, não SQL Server.

## Solução de problemas

| Sintoma | Verificação |
| --- | --- |
| `SQ1Bridge is not defined` | Caminho e ordem dos scripts |
| Tabela ou campo inexistente | Nome exato; consulte `mapear()` |
| Erro ao abrir arquivo protegido | Senha, integridade do arquivo e Web Crypto |
| `SELECT TOP 1` falha | Use `SELECT ... LIMIT 1` |
| Alterações não aparecem no disco | Exporte e confirme o salvamento |

## Créditos e licenciamento

SQ1 Bridge utiliza [SQL.js](https://github.com/sql-js/sql.js), distribuído sob licença MIT, para disponibilizar o [SQLite](https://www.sqlite.org/) em JavaScript via WebAssembly.

SQLite está em [domínio público](https://www.sqlite.org/copyright.html). Preserve os avisos de copyright e a licença MIT do SQL.js presentes na biblioteca ao redistribuí-la.

A licença das dependências não determina automaticamente a licença do código próprio do SQ1 Bridge; consulte os termos de distribuição definidos pelo mantenedor.
