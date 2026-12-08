# Aprendizagens Python

Códigos e projetos em Python para colocar em prática o que estudo: APIs, orientação a objetos, banco de dados e análise de dados.

Sou Edgar Viana Silva, estudante de Engenharia de Software (UNIASSELVI).
[LinkedIn](https://linkedin.com/in/edgarvianasilva) · [Projetos em Java](https://github.com/vianasilvaedgar050-dotcom/AprendizagemJava)

## Projetos

| Projeto | Descrição | Tecnologias |
|---------|-----------|-------------|
| [API de carteira de criptoativos](./API%20de%20carteira%20de%20criptoativos) | API REST para cadastrar ativos e consolidar a carteira com cotações da CoinGecko (lucro/prejuízo e variação) | Python, FastAPI, requests |
| [Análise de gastos públicos](./analise%20de%20gastos%20publicos) | Limpeza e análise de requisições públicas de materiais: gasto total e médio, unidades que mais gastam e evolução anual, com gráficos | pandas, Matplotlib, Seaborn |
| [Simulação de vendas de loja Mercedes](./SIMULATION%20SALES%20ANALYTICS%20FROM%20A%20MERCEDES%20STORE) | Registro e consulta de vendas de uma concessionária com POO (classes, herança, encapsulamento) e SQLite | Python, POO, SQLite |
| [Sistema de login](./LoginPython) | Login com novas tentativas (`while True`) e tratamento de exceções (`try/except`) | Python |

## Como executar os scripts

Os scripts de arquivo único não têm a extensão `.py`, então chame o Python passando o nome do arquivo entre aspas:

```bash
python "LoginPython"
python "SIMULATION SALES ANALYTICS FROM A MERCEDES STORE"
```

A análise de gastos públicos precisa do arquivo `requisicoes_materiais.csv` na mesma pasta e das bibliotecas `pandas`, `matplotlib` e `seaborn`:

```bash
pip install pandas matplotlib seaborn
python "analise de gastos publicos"
```
