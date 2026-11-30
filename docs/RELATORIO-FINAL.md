# Relatório final — Estoque Fácil

**Disciplina:** PDS  
**Autor:** Vinicius Reis dos Santos  
**Projeto:** Grupo 10  
**Data da documentação:** 30 de novembro de 2026

## 1. Objetivo e contexto

O Estoque Fácil é uma aplicação web local para organizar produtos e controlar entradas, saídas e saldos de estoque. O projeto reúne o cadastro de produtos, documentos de compra e venda e consultas gerenciais em uma interface única.

A solução foi desenvolvida para demonstração acadêmica, com banco de dados relacional e execução sem custo de hospedagem. O navegador acessa um servidor Flask executado no próprio computador.

## 2. Escopo e rastreabilidade

| Sprint | Ticket | Funcionalidade | Tela e resultado |
|---|---|---|---|
| 2 | [SCRUM-5](https://pds20262-g10.atlassian.net/browse/SCRUM-5) | Cadastrar produtos | Produtos: código, descrição, unidade, grupo e estoque mínimo |
| 2 | [SCRUM-6](https://pds20262-g10.atlassian.net/browse/SCRUM-6) | Pesquisar produtos | Produtos e Consulta de Produtos: busca por código ou descrição |
| 2 | [SCRUM-7](https://pds20262-g10.atlassian.net/browse/SCRUM-7) | Editar produtos | Produtos: alteração dos dados com validação |
| 3 | [SCRUM-8](https://pds20262-g10.atlassian.net/browse/SCRUM-8) | Registrar entradas | Portal de Compras: confirmação de compra com entrada no estoque |
| 3 | [SCRUM-9](https://pds20262-g10.atlassian.net/browse/SCRUM-9) | Registrar saídas | Portal de Vendas: confirmação de venda com baixa no estoque |
| 3 | [SCRUM-10](https://pds20262-g10.atlassian.net/browse/SCRUM-10) | Consultar saldo | Consulta de Produtos: saldo atual por produto |
| 4 | [SCRUM-11](https://pds20262-g10.atlassian.net/browse/SCRUM-11) | Consultar estoque baixo | Consulta de Produtos: filtro de saldo menor que o mínimo |
| 4 | [SCRUM-12](https://pds20262-g10.atlassian.net/browse/SCRUM-12) | Consultar movimentações | Portais e Gerência de Grupos: documentos e extrato com filtros |

A Sprint 1 reuniu requisitos, organização do Jira e estrutura técnica. A implementação foi adiantada em relação às entregas parciais; a divisão acima organiza a apresentação e a validação das funcionalidades. Datas de atualização no Jira não representam necessariamente a data de implementação do código.

O sistema também possui cadastros de parceiros, grupos e tipos de operação, exclusão controlada de registros e um DBExplorer somente de leitura.

## 3. Tecnologias

| Tecnologia | Aplicação |
|---|---|
| Python 3.14 | Ambiente utilizado pelo autor |
| Flask 3.1.2 | Rotas HTTP, processamento de formulários e renderização |
| SQLite | Persistência relacional em arquivo local |
| Jinja2 e HTML | Templates das telas |
| CSS e JavaScript | Apresentação e interações da interface |
| unittest | Testes automatizados |
| Git e GitHub | Versionamento e disponibilização do código |
| Jira | Backlog, histórias, subtarefas e sprints |

## 4. Arquitetura e orientação a objetos

A aplicação é um monólito organizado por responsabilidades:

- `app.py`: criação da aplicação, rotas, formulários, mensagens e proteção CSRF.
- `domain.py`: entidades, validações, serviços e persistência.
- `explorer.py`: consultas SQL em conexão de leitura.
- `schema.sql`: tabelas, chaves, relacionamentos e restrições.
- `templates/` e `static/`: interface.
- `tests/`: testes automatizados.

`Produto` representa os dados de cadastro e `ItemNota` representa um item e calcula seu total. `ProdutoRepository` centraliza conexões e operações de dados. `ProdutoService`, `CadastroService`, `NotaService` e `GerenciamentoService` organizam as regras de negócio. `DatabaseExplorer` isola a consulta ao banco.

As confirmações e reversões utilizam transações. Se um item não puder ser processado, a operação inteira é desfeita, preservando a consistência do documento e do saldo.

## 5. Modelo relacional

| Tabela | Chave primária | Responsabilidade |
|---|---|---|
| TGFPRO | CODPROD | Produtos |
| TGFVOL | CODVOL | Unidades |
| TGFGRU | CODGRUPOPROD | Grupos de produtos |
| TGFPAR | CODPARC | Parceiros |
| TGFTOP | CODTIPOPER + DHALTER | Versões de tipos de operação |
| TGFCAB | NUNOTA | Cabeçalhos das notas |
| TGFITE | NUNOTA + SEQUENCIA | Itens das notas |
| TGFEST | CODEMP + CODLOCAL + CODPROD + CONTROLE + TIPO + CODPARC | Saldos de estoque |
| TSIEMP | CODEMP | Empresa |
| TGFLOC | CODLOCAL | Local de estoque |

Produtos referenciam grupo e unidade. Notas referenciam parceiro, empresa e uma versão da operação. Itens relacionam notas a produtos. O estoque identifica o saldo de cada chave de produto, empresa, local e demais dimensões.

A configuração acadêmica utiliza empresa 1, local 1 e estoque próprio. O banco é criado automaticamente em `instance/estoque.db`. As restrições completas estão em [schema.sql](../schema.sql) e o detalhamento em [Dicionário de dados](DICIONARIO.md).

## 6. Regras de negócio

1. Produtos possuem código único, descrição obrigatória, unidade válida, grupo existente e estoque mínimo não negativo.
2. A busca por descrição normaliza maiúsculas, minúsculas e acentos.
3. Uma nota pendente não altera o saldo.
4. Confirmar uma nota aplica o efeito da sua operação: entrada, baixa ou nenhuma atualização.
5. Repetir a confirmação não duplica a movimentação.
6. A baixa é bloqueada quando não existe saldo suficiente; nenhum item da nota é movimentado parcialmente.
7. Cada nota mantém vínculo com a versão da operação utilizada. Alterações posteriores na operação não mudam o efeito histórico.
8. Estoque baixo significa saldo estritamente menor que o mínimo. Saldo igual ao mínimo não é classificado como baixo.
9. A exclusão de nota confirmada reverte seu efeito e é bloqueada se provocar saldo negativo.
10. Produtos e outros cadastros vinculados possuem restrições de exclusão. Notas excluídas deixam de compor o extrato: ele não é um registro permanente de auditoria.

### Operações iniciais

| Código | Operação | TIPMOV | ATUALEST |
|---|---|---|---|
| 1100 | Compra com entrada | C | E |
| 2100 | Venda com baixa | V | B |
| 1000 | Pedido de compra | O | N |
| 2000 | Pedido de venda | P | N |

Para movimentar o estoque, utilize uma operação de entrada ou baixa e confirme a nota. Confirmar um pedido não movimenta estoque.

## 7. Uso e execução

O [Manual de operação](MANUAL.md) contém instalação, início, parada e utilização das telas. A aplicação abre em http://127.0.0.1:5000 enquanto o processo Python estiver em execução.

No fluxo principal, o usuário cadastra um produto, confirma uma entrada no Portal de Compras e depois uma saída no Portal de Vendas. A Consulta de Produtos apresenta o saldo resultante. A Gerência de Grupos permite analisar o extrato por período, grupo, produto, tipo de movimento e operação.

## 8. Testes e critérios de validação

O repositório inclui testes de cadastro, pesquisa, edição, persistência, validação de campos, confirmação, saldo, filtros, exclusões e consultas SQL.

| Área | Verificação automatizada presente |
|---|---|
| Produtos | Código duplicado, campos inválidos, pesquisa, edição e persistência |
| Movimentação | Entrada seguida de saída, repetição de confirmação e saldo insuficiente |
| Transações | Reversão integral em falha de múltiplos itens e disputa concorrente pelo saldo |
| Operações | Pedidos sem movimentação e preservação da versão da TOP |
| Consultas | Estoque baixo e filtros do extrato e dos portais |
| Exclusões | Reversão de nota e bloqueio de vínculos ou saldo negativo |
| DBExplorer | SELECT/WITH, bloqueio de escrita, limite de linhas e tempo |
| Interface HTTP | Renderização de rotas e proteção CSRF |

Para executar a suíte, com as dependências instaladas:

```bash
python -m unittest discover -s tests -v
```

A descrição acima registra a cobertura presente no código; não constitui uma medição percentual de cobertura. Testes HTTP não substituem a conferência visual das telas. Resultados de uma execução devem ser lidos no terminal, sem deduzir aprovação apenas pela existência dos arquivos.

### Resultado da execução de 30/11/2026

A suíte foi executada sobre o código do repositório em Linux, Python 3.12 e Flask 3.1.2, usando bancos temporários. Resultado: **55 execuções, sem falhas, em 2,830 segundos**. A contagem inclui repetições decorrentes de herança/importação de testes; não corresponde a 55 cenários únicos. Essa execução é distinta do ambiente macOS/Python 3.14 utilizado pelo autor.

### Cenário reproduzível da Sprint 4

Em um banco de demonstração, cadastre um produto com mínimo 5, confirme entrada de 10 e saída de 7. O saldo esperado é 3, com indicação de estoque baixo. O extrato deve mostrar a entrada e a saída, com saldo final 3. Uma nova entrada de 2 leva o saldo a 5 e retira o produto do filtro de estoque baixo. Esses valores são um cenário de validação, não registros inseridos automaticamente.

## 9. Limitações e continuidade

O escopo é acadêmico e local: não inclui emissão fiscal, autenticação por usuário, perfis de acesso, implantação pública ou operação de múltiplas empresas e depósitos pela interface. Valores são persistidos como REAL no SQLite, com cálculos de serviço usando Decimal; o sistema não se destina a escrituração contábil.

Evoluções possíveis incluem autenticação, auditoria permanente das exclusões, exportação de relatórios e rotina de backup. Elas não são apresentadas como funcionalidades já entregues.

## 10. Resultado

O projeto reúne as oito funcionalidades do backlog em uma aplicação local com persistência relacional, regras transacionais de movimentação e consultas gerenciais. O código, os testes e a documentação permitem executar e examinar o funcionamento do sistema sem contratar hospedagem.

## Referências do projeto

- [Código-fonte e README](https://github.com/ReisSantos7/estoque-facil)
- [Arquitetura](ARQUITETURA.md)
- [Dicionário de dados](DICIONARIO.md)
- [Manual de operação](MANUAL.md)
- [Backlog Jira](https://pds20262-g10.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog)
