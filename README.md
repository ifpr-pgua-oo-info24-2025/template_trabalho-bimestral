# Cadastro de Alunos com Javalin

Este projeto é uma aplicação Java utilizando o framework **Javalin**, implementando o padrão **MVC (Model-View-Controller)** para gerenciar o cadastro de alunos, suas notas e a persistência de dados em arquivo.

---

## 📂 Estrutura do Projeto

### **Model**
- **Aluno**: atributos `nome`, `nascimento`, `cpf`, `email` e um objeto `Notas`.
- **Notas**: atributos `nota1`, `nota2`, `nota3`, `nota4`.

### **Controller**
- Controladores responsáveis por:
  - Cadastro de alunos.
  - Listagem.
  - Edição.
  - Exclusão.
- Controle de exceções para validação de:
  - CPF inválido.
  - Notas fora do intervalo `0-10`.
  - Email mal formatado.

### **View**
- Interface web simples criada com **Javalin**.
- Telas principais:
  1. **Cadastro de alunos** (com opção de adicionar 4 notas).
  2. **Lista de alunos** (com dados salvos e média final).
  3. **Edição/remoção de alunos**.

---

## ⚙️ Funcionalidades

- Cadastrar alunos com **nome, nascimento, CPF e email**.
- Adicionar e editar notas (4 por aluno).
- Listar alunos com **média final** calculada:
- (nota1 + nota2 + nota3 + nota4) / 4
- Salvar dados no arquivo `alunos.txt`.
- Editar informações e notas de alunos.
- Excluir alunos da lista.
- Tratamento de exceções:
- Entradas inválidas.
- Erros de leitura/escrita em arquivo.

---
