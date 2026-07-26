# 🛒 Projeto Conceitual de Banco de Dados - E-commerce

Projeto desenvolvido como atividade prática da **Formação SQL Database Specialist** da **Digital Innovation One (DIO)**.

## 📖 Objetivo

Desenvolver o modelo conceitual de um banco de dados para um sistema de **E-commerce**, aplicando conceitos de modelagem utilizando o modelo Entidade-Relacionamento (ER) e realizando os refinamentos propostos durante o desafio.

---

## 🚀 Desafio

O objetivo desta atividade foi refinar um modelo conceitual de um sistema de E-commerce adicionando novos requisitos de negócio.

Foram implementados os seguintes refinamentos:

### ✔ Cliente Pessoa Física e Pessoa Jurídica

O cliente pode ser:

- Pessoa Física (CPF)
- Pessoa Jurídica (CNPJ)

Uma conta pode pertencer **apenas a um dos tipos**, caracterizando uma especialização **Disjoint (Exclusiva)**.

---

### ✔ Pagamentos

Um pedido pode possuir **uma ou mais formas de pagamento**.

Foi criada a entidade **Pagamento**, permitindo registrar:

- Forma de pagamento
- Valor
- Status
- Data do pagamento

Relacionamento:

```
Pedido 1:N Pagamento
```

---

### ✔ Entrega

Cada pedido possui informações referentes à entrega.

Foi criada a entidade **Entrega** contendo:

- Status da entrega
- Código de rastreio
- Transportadora
- Data de envio
- Previsão de entrega

Relacionamento:

```
Pedido 1:1 Entrega
```

---

## 🗂 Modelo Conceitual

O projeto contempla as seguintes entidades:

- Cliente
- ClientePF
- ClientePJ
- Pedido
- Produto
- Relação Produto x Pedido
- Estoque
- Quantidade de Produto
- Fornecedor
- Disponibilidade do Produto
- Produtos de Terceiros
- Vendedor Terceiro
- Pagamento
- Entrega

---

## 🛠 Tecnologias

- MySQL Workbench
- Modelagem Entidade-Relacionamento (ER)
- Modelo Conceitual
- SQL

---

## 📚 Conceitos aplicados

- Entidades
- Atributos
- Relacionamentos
- Cardinalidade
- Chaves Primárias (PK)
- Chaves Estrangeiras (FK)
- Especialização (Pessoa Física e Pessoa Jurídica)
- Relacionamentos 1:1
- Relacionamentos 1:N
- Relacionamentos N:N

---

## 📷 Modelo do Banco

> Adicione aqui a imagem do diagrama.

Exemplo:

```markdown
![Modelo Conceitual](./images/modelo-ecommerce.png)
```

---

## 🎯 Aprendizados

Durante este desafio foram praticados conceitos importantes de modelagem de banco de dados, como:

- Refinamento de modelos ER
- Especialização de entidades
- Normalização da estrutura
- Definição correta de relacionamentos
- Representação de regras de negócio

---

## 👨‍💻 Autor

**João Melo**

Projeto desenvolvido durante a **Formação SQL Database Specialist** da **Digital Innovation One (DIO)**.