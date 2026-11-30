# Manual de operação — Estoque Fácil

## Instalação inicial no macOS

Pré-requisitos: Python 3.14 e uma cópia deste repositório. SQLite é utilizado pelo módulo sqlite3 do Python; não é necessário instalar um servidor de banco.

Abra o Terminal na pasta do projeto e execute, uma linha por vez:

```bash
python3.14 -m venv .venv314
source .venv314/bin/activate
python -m pip install -r requirements.txt
```

## Iniciar

No computador do autor, a pasta está em Downloads:

```bash
cd "$HOME/Downloads/estoque-facil"
source .venv314/bin/activate
python app.py
```

Se o projeto estiver em outra pasta, ajuste o primeiro comando. Mantenha o Terminal aberto e acesse http://127.0.0.1:5000 no navegador.

## Parar e reiniciar

No Terminal em que o servidor está rodando, pressione **Control + C**. Para iniciar novamente, repita os comandos de início. O encerramento do servidor preserva os dados em `instance/estoque.db`.

Para copiar o banco como backup, pare o servidor e copie o arquivo `instance/estoque.db` para um local seguro. Não apague esse arquivo para reiniciar a aplicação.

## Produtos

Em **Produtos**, escolha **Novo produto**, preencha código, descrição, unidade, grupo e mínimo, e salve. Utilize a busca por código ou descrição. A ação de edição permite alterar os dados; a unidade de um produto já utilizado em notas possui restrição.

## Entradas

No **Portal de Compras**, crie uma nota, selecione parceiro e operação **1100 — Compra com entrada**, informe datas e itens com quantidade e valor e salve. Abra a nota e confirme. A confirmação aumenta o estoque. A operação **1000 — Pedido de compra** não altera o saldo.

## Saídas

No **Portal de Vendas**, utilize **2100 — Venda com baixa**, inclua os itens, salve e confirme. O sistema impede a confirmação se faltar saldo. A operação **2000 — Pedido de venda** não altera o saldo.

## Saldo e estoque baixo

Em **Consulta de Produtos**, pesquise o produto ou selecione um grupo. O saldo aparece junto ao mínimo. O filtro de estoque baixo seleciona apenas produtos cujo saldo é menor que o mínimo.

## Histórico

Os portais permitem pesquisar documentos e filtrar status, datas, produto, movimento, operação e parceiro. Na **Gerência de Grupos**, utilize o extrato para visualizar entradas e saídas confirmadas com efeito no estoque e os saldos calculados.

## Exclusões

Excluir uma nota confirmada reverte seu efeito no saldo. A exclusão é recusada quando causaria saldo negativo. Produtos vinculados a notas ou com saldo não podem ser excluídos. Grupos, parceiros e operações em uso também possuem proteção de vínculos.

## DBExplorer

A tela permite inspecionar tabelas e executar consultas de leitura. Exemplos:

```sql
SELECT CODPROD, DESCRPROD, ESTMIN FROM TGFPRO ORDER BY CODPROD;
```

```sql
SELECT CODPROD, ESTOQUE FROM TGFEST ORDER BY CODPROD;
```

```sql
SELECT NUNOTA, TIPMOV, STATUSNOTA, VLRNOTA FROM TGFCAB ORDER BY NUNOTA;
```

A execução é limitada a 500 linhas e aproximadamente 2 segundos. Comandos de alteração não são permitidos.
