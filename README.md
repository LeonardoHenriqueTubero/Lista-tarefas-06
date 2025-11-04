# 📝 Lista de Tarefas Full-Stack

Aplicação de **gerenciamento de tarefas**, construída com **Vue 3** no frontend e **Spring Boot** no backend, utilizando o banco de dados em memória **H2**.

---

## 🐞 Erro Encontrado

O erro **“Falha ao carregar tarefas”** ocorre devido a uma incompatibilidade de porta entre o **frontend (Vue)** e o **backend (Spring Boot)**.

### 🔍 Causa do Problema

- O backend (Spring Boot) está configurado para rodar na **porta 8088** (`application.properties`).  
- O frontend (Vue) faz requisições para **localhost:8080** (`tarefaService.js`).  

Como não há nenhum serviço rodando na porta 8080, o navegador não encontra resposta, e o Vue exibe a mensagem de erro no bloco `catch`.

---

## ✅ Correção

Para resolver o problema, é necessário **alinhar a baseURL** no arquivo `tarefaService.js` com a porta configurada no backend.

### Arquivo a Modificar

`frontend/app-tarefas/src/services/tarefaService.js`

### Linha a ser Alterada

Antes:
```js
const api = axios.create({
  baseURL: "http://localhost:8080/api"
});
```

Depois:
```js
const api = axios.create({
  baseURL: "http://localhost:8088/api"
});
```

### Passos Finais

1. Salve o arquivo.  
2. O servidor do Vue (`npm run dev`) recarregará automaticamente.  
3. Atualize o navegador em:  
   👉 [http://localhost:5173](http://localhost:5173)

Agora a lista de tarefas será carregada corretamente, populada pelos dados da classe `DataInitializer`.

---

## 🚀 Tecnologias Utilizadas

- **Frontend:** Vue 3, Vite, Axios  
- **Backend:** Spring Boot, Spring Data JPA, H2 Database  
- **Outros:** Lombok, Maven, Node.js, npm

---

## ⚙️ Pré-requisitos

- **Java 17** ou superior  
- **Node.js 20** ou superior  
- **npm 9** ou superior  

---

## 🖥️ Executando o Backend (Spring Boot)

```bash
# Acesse a pasta do backend
cd backend

# Execute o servidor
./mvnw spring-boot:run   # Linux/Mac
mvnw.cmd spring-boot:run # Windows
```

A API estará disponível em:  
👉 [http://localhost:8088/api/tarefas](http://localhost:8088/api/tarefas)

---

## 💻 Executando o Frontend (Vue 3)

```bash
# Acesse a pasta do frontend
cd frontend

# Instale as dependências
npm install

# Rode o servidor de desenvolvimento
npm run dev
```

Abra o navegador na URL indicada pelo Vite (geralmente):  
👉 [http://localhost:5173](http://localhost:5173)

---

## 📚 Estrutura do Projeto

```
app-tarefas/
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── application.properties
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   └── views/
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```
