# Projetos em Python — Notas, Estoque e Simulação de Caixas

Repositório desenvolvido por **Lucas de Sousa** e **Ian Ferreira**, contendo exercícios práticos em Python voltados para lógica de programação, estruturas de dados, funções, validação de entradas e resolução de problemas do cotidiano.

Os programas são executados diretamente pelo terminal e foram organizados em três aplicações independentes.

---

## 📚 Projetos

### 🎓 1. Sistema de Análise de Notas — `Notas.py`

Programa para cadastro e análise do desempenho acadêmico de alunos.

Cada aluno possui **três notas**, e o sistema calcula automaticamente a média e determina sua situação acadêmica.

#### Funcionalidades

* Cadastro de alunos;
* Entrada de três notas por aluno;
* Validação das notas entre **0 e 10**;
* Cálculo automático da média;
* Classificação do aluno em:

  * **Aprovado:** média ≥ 7;
  * **Recuperação:** média entre 5 e 7;
  * **Reprovado:** média < 5;
* Exibição de tabela com alunos e notas;
* Cálculo da média geral da turma;
* Identificação da maior e da menor média;
* Quantidade de alunos aprovados, em recuperação e reprovados;
* Cálculo dos percentuais de cada situação.

#### Exemplo de saída

```text
NOME                 N1       N2       N3       MÉDIA    SITUAÇÃO
----------------------------------------------------------------
Lucas                8.00     7.50     9.00     8.17     Aprovado
Ian                  6.00     5.50     7.00     6.17     Recuperação
```

---

### 📦 2. Sistema de Controle de Estoque — `estoque.py`

Aplicação para gerenciamento simples do estoque de produtos.

O programa permite cadastrar produtos com quantidade inicial e preço unitário e, posteriormente, controlar as movimentações realizadas no estoque.

#### Funcionalidades

* Cadastro de produtos;
* Definição da quantidade inicial;
* Definição do preço unitário;
* Entrada de novas unidades no estoque;
* Retirada de unidades;
* Verificação de estoque insuficiente;
* Consulta individual de produtos;
* Listagem completa do estoque;
* Cálculo do valor total de cada produto;
* Cálculo do valor financeiro total armazenado.

#### Estrutura utilizada para representar um produto

```python
{
    "nome": "Arroz",
    "quantidade": 20,
    "preco": 25.90
}
```

#### Exemplo de relatório

```text
PRODUTO              QTD      PREÇO      TOTAL
------------------------------------------------------------
Arroz                 20       R$ 25.90   R$ 518.00
Feijão                15       R$ 8.50    R$ 127.50
------------------------------------------------------------
TOTAL GERAL                                R$ 645.50
```

---

### 🛒 3. Simulador de Caixas de Supermercado — `supermercado.py`

Programa que simula a distribuição de clientes entre diferentes caixas de um supermercado.

Cada cliente possui uma determinada quantidade de itens no carrinho. A partir dessa quantidade, o sistema estima seu tempo de atendimento e procura distribuir os clientes de maneira a equilibrar a carga entre os caixas.

O tempo de atendimento é calculado pela expressão:

```text
tempo = 2 + 0.5 × quantidade_de_itens
```

Ou seja, existe um tempo base de **2 minutos**, acrescido de **0,5 minuto por item**.

#### Estratégia de distribuição

Para cada novo cliente, o programa identifica o caixa que possui o **menor tempo de atendimento acumulado** e direciona o cliente para ele.

Exemplo:

```text
Caixa 1 → 12 minutos acumulados
Caixa 2 → 8 minutos acumulados
Caixa 3 → 15 minutos acumulados
```

Nesse caso, o próximo cliente será direcionado para o **Caixa 2**.

#### Funcionalidades

* Definição da quantidade de caixas;
* Definição da quantidade de clientes;
* Cadastro da quantidade de itens de cada cliente;
* Geração automática de códigos quando necessário;
* Cálculo do tempo estimado de atendimento;
* Distribuição dos clientes entre os caixas;
* Identificação do caixa menos carregado;
* Exibição das alocações realizadas;
* Tempo acumulado de cada caixa;
* Média de atendimento por cliente;
* Identificação do caixa mais e menos ocupado;
* Cálculo da eficiência relativa dos caixas.

---

## 📁 Estrutura do repositório

```text
Aleatorio/
│
├── Notas.py
│   └── Sistema de cadastro e análise de notas
│
├── estoque.py
│   └── Sistema de controle de estoque
│
├── supermercado.py
│   └── Simulador de distribuição de clientes entre caixas
│
└── README.md
    └── Documentação do projeto
```

---

## 🧠 Conceitos utilizados

Durante o desenvolvimento dos programas foram utilizados diferentes conceitos fundamentais da programação em Python:

* Funções;
* Listas;
* Dicionários;
* Estruturas condicionais;
* Estruturas de repetição;
* Entrada e saída de dados;
* Tratamento de exceções com `try` e `except`;
* Validação de dados;
* Formatação de strings;
* Operações matemáticas;
* Busca de valores mínimos e máximos;
* Agregação de informações;
* Organização do programa utilizando `main()`.

---

## ⚙️ Requisitos

Para executar os programas é necessário possuir:

```text
Python 3
```

Os projetos utilizam apenas recursos disponíveis no Python e não exigem a instalação de bibliotecas externas.

---

## 🚀 Como executar

Clone o repositório:

```bash
git clone https://github.com/lucasdesousa786-web/Aleatorio.git
```

Entre na pasta:

```bash
cd Aleatorio
```

Depois escolha o programa que deseja executar.

### Sistema de notas

```bash
python Notas.py
```

### Controle de estoque

```bash
python estoque.py
```

### Simulador de supermercado

```bash
python supermercado.py
```

Em alguns sistemas, o comando pode ser:

```bash
python3 Notas.py
python3 estoque.py
python3 supermercado.py
```

---

## 🎯 Objetivo do projeto

O objetivo deste repositório é aplicar conceitos fundamentais da linguagem **Python** na construção de pequenos sistemas capazes de resolver problemas práticos.

Os exercícios demonstram a aplicação da programação em diferentes contextos:

* **Educação:** análise de notas e desempenho de alunos;
* **Gestão:** controle e movimentação de estoque;
* **Operações:** distribuição e balanceamento de clientes entre caixas.

Dessa forma, o projeto combina conceitos básicos de programação com situações próximas de aplicações reais.

---

## 👨‍💻 Autores

**Lucas de Sousa**
**Ian Ferreira**
**Renato Milhomem - Exemplo**

Projeto desenvolvido como atividade prática de programação em Python.
