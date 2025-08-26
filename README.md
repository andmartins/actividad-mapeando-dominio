# 🗺️ Desafio Rocketseat: Mapeando o Domínio

> **Análise de domínio para um sistema de gerenciamento de estoque** com base em uma entrevista entre um especialista do domínio e um desenvolvedor.

📌 *Leia a conversa completa no arquivo [`entrevista.md`](entrevista.md) para entender o contexto completo.*

---

## 🎯 Objetivo

Identificar as **entidades de domínio** e os **casos de uso** a partir de uma entrevista com um especialista, com o intuito de modelar um sistema de gerenciamento de estoque eficiente e alinhado às regras de negócio.

---

## 🧩 Entidades de Domínio

As principais entidades identificadas no domínio do problema:

| Entidade               | Descrição |
|------------------------|---------|
| 📦 **Produto**          | Item físico no estoque, com quantidade, nome, preço e limite mínimo. |
| 📢 **Mensagem de Alerta** | Notificação disparada quando o estoque atinge o limite mínimo. |
| 💵 **Venda**             | Registro de uma venda realizada, com produtos e quantidade. |
| 🛒 **Ordem de Compra**   | Solicitação automática ou manual para repor estoque de produtos. |

---

## 🔄 Casos de Uso

A aplicação deve suportar as seguintes funcionalidades principais:

- 🔍 Rastrear produto por identificador único
- ✉️ Enviar alertas por e-mail automaticamente
- 📥 Atualizar quantidade em estoque de um produto
- ⚙️ Definir ou alterar o limite mínimo de estoque por produto
- 📊 Gerar histórico de vendas
- 📅 Buscar histórico de vendas por período
- 🤖 Criar ordens de compra automaticamente com base no limite de estoque
- 🧾 Criar uma nova ordem de compra manualmente
- 🛍️ Registrar uma nova venda
- ➕ Cadastrar um novo produto com limite mínimo configurável

---

## ✅ Requisitos Funcionais

| Requisito | Status |
|---------|--------|
| Deve ser possível criar um novo produto | ✅ |
| Deve ser possível rastrear cada produto individual