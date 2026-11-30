# Arquitetura — Estoque Fácil

Aplicação web monolítica local, com backend orientado a objetos e persistência relacional. As rotas HTTP ficam em app.py, as entidades/regras/acesso ao banco em domain.py, as páginas Jinja em templates e os recursos locais em static.

| Classe | Responsabilidade |
|---|---|
| Produto | Dados do produto |
| ItemNota | Dados do item e cálculo do total com Decimal |
| ProdutoRepository | Conexões, migração, consultas, persistência de produtos e tabelas de apoio |
| ProdutoService | Validação do cadastro e edição de produtos |
| CadastroService | Criação de grupos, parceiros e versões de TOP |
| NotaService | Lançamento, edição, confirmação transacional, exclusão com reversão, consulta das notas e extrato |
| GerenciamentoService | Exclusão de cadastros com proteção de vínculos e saldos |
| DatabaseExplorer | Consultas SQL somente de leitura, com limites de tempo e linhas |

## Confirmação de nota

1. Abre transação com BEGIN IMMEDIATE para serializar gravações concorrentes.
2. Lê a nota e sua versão da TOP; uma nota já confirmada retorna sem reaplicar efeitos.
3. Percorre os itens e aplica entrada/baixa sobre o saldo da chave de estoque.
4. Se faltar saldo em qualquer item, lança erro e desfaz todas as alterações.
5. Atualiza STATUSNOTA para L e confirma a transação.

Os movimentos são reconstituídos por TGFCAB/TGFITE/TGFTOP. O saldo atual fica em TGFEST. TOPs históricas permanecem vinculadas por CODTIPOPER/DHTIPOPER.

## Cuidados de implementação

SQL parametrizado, validação no servidor, escape automático HTML, token CSRF, chaves estrangeiras e servidor limitado a 127.0.0.1. Recursos estáticos locais permitem operar sem internet depois da instalação. A aplicação é demonstrativa e não possui login, autorização por usuário ou infraestrutura de produção.

## Validação executada

Em 30/11/2026, a suíte do código publicado foi executada em Linux, Python 3.12 e Flask 3.1.2: `python -m unittest discover -s tests -v`. Resultado: **55 execuções, sem falhas, em 2,830 segundos**. A contagem inclui testes herdados/importados executados mais de uma vez; não representa 55 cenários únicos. O ambiente do autor utiliza Python 3.14 no macOS.

Os testes cobrem produtos, movimentações, transações, filtros, exclusões, DBExplorer e rotas HTTP. A execução utiliza bancos temporários e não altera o banco do autor. Os testes HTTP não substituem a conferência visual no navegador.
