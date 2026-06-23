# Desafio Técnico Full Stack - Gerenciador de Tarefas

## Objetivo

Desenvolver uma aplicação Full Stack para gerenciamento de tarefas utilizando **React** no frontend e **MySQL** como banco de dados.

A tecnologia utilizada no backend é de livre escolha do candidato.

---

## Requisitos Funcionais

### Tarefas

O sistema deve permitir:

* Criar uma tarefa
* Listar todas as tarefas
* Editar uma tarefa
* Excluir uma tarefa
* Marcar uma tarefa como concluída
* Marcar uma tarefa como pendente

### Campos da Tarefa

| Campo       | Tipo                 | Obrigatório |
| ----------- | -------------------- | ----------- |
| id          | Número               | Sim         |
| titulo      | Texto                | Sim         |
| descricao   | Texto                | Não         |
| status      | Pendente / Concluída | Sim         |
| dataCriacao | Data/Hora            | Sim         |

---

## Frontend

### Obrigatório

* React
* Consumo da API desenvolvida
* Listagem de tarefas
* Cadastro de tarefas
* Edição de tarefas
* Exclusão de tarefas
* Feedback visual para ações realizadas
* Interface responsiva

### Diferenciais

* TypeScript
* Gerenciamento de estado
* Componentização
* Testes
* Design moderno

---

## Backend

### Livre escolha

O candidato pode utilizar qualquer tecnologia, por exemplo:

* Java / Spring Boot
* Node.js / Express
* NestJS
* Laravel
* Symfony
* .NET
* Go
* Python

### Obrigatório

* API REST
* Integração com MySQL
* Validação de dados
* Tratamento de erros
* Estrutura organizada

---

## Banco de Dados

Utilizar MySQL.

Exemplo de estrutura:

```sql
CREATE TABLE tarefas (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(255) NOT NULL,
    descricao TEXT,
    status ENUM('PENDENTE', 'CONCLUIDA') DEFAULT 'PENDENTE',
    data_criacao DATETIME NOT NULL
);
```

---

## Entrega

O projeto deve ser disponibilizado em um repositório Git contendo:

* Código fonte completo
* README com instruções de execução
* Script de criação do banco de dados
* Arquivo `.env.example`
* Histórico de commits

---

## Critérios de Avaliação

* Organização do código
* Qualidade da arquitetura
* Boas práticas de desenvolvimento
* Clareza da documentação
* Integração Frontend ↔ Backend
* Tratamento de erros
* Estrutura do banco de dados
* Experiência do usuário

---

## Diferenciais Avaliados

* Docker
* Testes automatizados
* Deploy da aplicação
* TypeScript
* Autenticação
* Paginação
* Filtros e busca

---
