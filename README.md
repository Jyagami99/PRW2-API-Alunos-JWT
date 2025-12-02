# API de Alunos — Autenticação JWT (Express.js)

Esta aplicação é uma API REST desenvolvida em **Node.js + Express**, utilizando **JWT para autenticação**, **validação de dados**, e armazenamento **em memória**, conforme proposto na atividade final da disciplina PW2.

A API permite:

- Registro e login de usuários (com senha protegida via bcrypt)  
- CRUD completo de alunos  
- Rotas protegidas por token JWT  
- Cálculo de médias e verificação de aprovação  
- Validações robustas  

---

## 📦 Tecnologias Utilizadas

- Node.js  
- Express  
- JWT (jsonwebtoken)  
- Bcryptjs  
- Express-validator  

---

## 🚀 Como executar o projeto

### 1. Clonar o repositório
```bash
git clone <URL_DO_REPOSITORIO>
cd <NOME_DA_PASTA>
```

### 2. Instalar dependências
```bash
npm install
```

### 3. Criar arquivo `.env`
```
PORT=3000
JWT_SECRET=sua_chave_jwt_aqui
JWT_EXPIRES_IN=1h
```

### 4. Iniciar o servidor
```bash
npm start
```

Ou modo dev:
```bash
npm run dev
```

---

# 🔐 Autenticação

Para acessar rotas de `/alunos`, envie no header:

```
Authorization: Bearer <TOKEN>
```

Obtenha o token fazendo login.

---

# 📘 Rotas Disponíveis

## 1. Registro — `POST /register`

### Body:
```json
{
  "username": "joao",
  "password": "123456"
}
```

---

## 2. Login — `POST /login`

### Retorno:
```json
{ "token": "<JWT>" }
```

---

# 📚 Rotas de Alunos (Protegidas)

## 3. Listar alunos — `GET /alunos`

## 4. Buscar aluno — `GET /alunos/:id`

## 5. Criar aluno — `POST /alunos`

### Body:
```json
{
  "id": 10,
  "nome": "Matheus Oliveira",
  "ra": "2021999",
  "nota1": 8.5,
  "nota2": 7.2
}
```

Validações:  
- nome ≥ 3 caracteres  
- notas entre 0 e 10  
- `ra` único  

---

## 6. Atualizar aluno — `PUT /alunos/:id`

## 7. Remover aluno — `DELETE /alunos/:id`

---

# 📊 Rotas Especiais

## 8. Médias — `GET /alunos/medias`

## 9. Aprovados — `GET /alunos/aprovados`

---

# ❗ Tratamento de Erros

Exemplos:

Token ausente:
```json
{ "message": "Acesso negado. Token não fornecido." }
```

Validação:
```json
{
  "errors": [
    { "msg": "nota1 deve estar entre 0 e 10" }
  ]
}
```

---

# 📌 Observações

- Armazenamento em memória  
- Ordem das rotas evita conflitos (`/medias` antes de `/:id`)  
- Estrutura organizada com middlewares e validações  

---

## 📄 Licença

Este projeto está sob a licença MIT.

---

**Desenvolvido com ❤️ por João Marcelo e Yasmim Sayuri para a disciplina PRW2**