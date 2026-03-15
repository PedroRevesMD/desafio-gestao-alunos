<h1 align="center">
  desafio-gestao-alunos
</h1>

<p align="center">
  API REST para gerenciamento de alunos e matrículas — simples, tipada e containerizada.
</p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-em%20desenvolvimento-yellow?style=flat-square" />
  <img alt="Python" src="https://img.shields.io/badge/Python-3.14-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-compose-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-database-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img alt="CI" src="https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
</p>

---

## 📋 Tabela de Conteúdos

- [Sobre](#-sobre)
- [Funcionalidades](#-funcionalidades)
- [Stack](#-stack)
- [Pré-requisitos](#-pré-requisitos)
- [Instalação e Uso](#-instalação-e-uso)
- [Variáveis de Ambiente](#-variáveis-de-ambiente)
- [Autor](#-autor)

---

## 📖 Sobre

O **desafio-gestao-alunos** é uma API REST desenvolvida como desafio técnico, com foco em boas práticas de desenvolvimento Python moderno. O projeto expõe endpoints para o gerenciamento completo de alunos e suas respectivas matrículas, utilizando validação de dados com Pydantic, persistência em PostgreSQL e toda a infraestrutura orquestrada via Docker Compose.

---

## ✨ Funcionalidades

- [x] Cadastrar um novo aluno
- [x] Cadastrar matrículas vinculadas a um aluno
- [x] Listar todos os alunos cadastrados
- [x] Listar as matrículas de um aluno pelo seu `id`
- [x] Atualizar informações de um aluno e suas matrículas
- [x] Remover um aluno e suas respectivas matrículas

---

## 🛠 Stack

| Camada | Tecnologia |
|---|---|
| Linguagem | Python 3.14 |
| Gerenciador de pacotes | [uv](https://github.com/astral-sh/uv) |
| Validação de dados | [Pydantic](https://docs.pydantic.dev/) |
| Banco de dados | PostgreSQL |
| Linter / Formatter | [Ruff](https://github.com/astral-sh/ruff) |
| Containerização | Docker + Docker Compose |
| CI/CD | GitHub Actions |

---

## ✅ Pré-requisitos

Antes de começar, você vai precisar ter instalado em sua máquina:

- [Docker](https://www.docker.com/get-started) (com Docker Compose incluído)

> Não é necessário instalar Python ou qualquer dependência localmente — tudo roda dentro dos containers.

---

## 🚀 Instalação e Uso

```bash
# 1. Clone o repositório
git clone https://github.com/PedroRevesMD/desafio-gestao-alunos.git

# 2. Acesse a pasta do projeto
cd desafio-gestao-alunos

# 3. Configure as variáveis de ambiente
cp .env-example .env
# Abra o arquivo .env e preencha com os seus próprios valores

# 4. Suba os containers
docker compose up -d
```

A API estará disponível em `http://localhost:<PORT>` (conforme definido no seu `.env`).

Para acompanhar os logs em tempo real:

```bash
docker compose logs -f
```

Para encerrar os containers:

```bash
docker compose down
```

---

## 🔐 Variáveis de Ambiente

Copie o arquivo de exemplo e preencha com as suas configurações:

```bash
cp .env-example .env
```

O arquivo `.env-example` contém todas as variáveis necessárias para rodar o projeto. Preencha os valores antes de subir os containers.

> ⚠️ **Nunca** faça commit do arquivo `.env` com dados reais.

---

## 👤 Autor

Feito com ❤️ por [Pedro Reves](https://github.com/PedroRevesMD) 👋🏽 Entre em contato!
