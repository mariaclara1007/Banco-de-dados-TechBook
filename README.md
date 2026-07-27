# 📚 TechBooks - Sistema de Gestão de Livraria Universitária

> **Projeto Acadêmico Prático**  
> **Disciplina:** Bancos de Dados Relacionais  
> **Arquitetura:** ANSI/SPARC (Modelo Conceitual, Lógico e Físico)

---

## 📖 Sobre o Projeto

O **TechBooks** é um projeto de modelagem e implementação de Banco de Dados Relacional desenvolvido para automatizar as operações diárias de uma livraria universitária. O sistema substitui o controle manual por planilhas isoladas, eliminando redundâncias, inconsistências e garantindo a integridade dos dados referentes ao acervo de livros, autores, editoras, clientes e histórico de vendas.

---

## 🚀 Funcionalidades & Escopo

- **Gestão de Acervo:** Cadastro de livros (ISBN, título, ano, preço, categoria) e associação com autores e editoras.
- **Gestão de Autores e Editoras:** Registro de múltiplos autores por livro (relacionamento N:M) e controle de editoras parceiras (1:N).
- **Cadastro de Clientes:** Registro de estudantes e professores com dados de contato e endereço estruturado.
- **Pedidos de Venda:** Emissão de pedidos com histórico de preços, quantidade por livro e valor total calculado.

---

## 🛠️ Etapas do Desenvolvimento (ANSI/SPARC)

O projeto foi estruturado seguindo rigorosamente as fases clássicas de projeto de banco de dados:

### 1. Modelo Conceitual (DER)
Elaboração do **Diagrama Entidade-Relacionamento (DER)** identificando:
- **Entidades:** `LIVRO`, `AUTOR`, `EDITORA`, `CLIENTE`, `PEDIDO`.
- **Atributos:** Chaves primárias (PK), atributos compostos (ex: endereço) e multivalorados.
- **Cardinalidades:** Mapeamento de relacionamentos `1:N` e `N:M`.

### 2. Modelo Lógico (Relacional)
Mapeamento do DER para tabelas relacionais com chaves primárias e estrangeiras (FK), convertendo relacionamentos N:M em tabelas associativas:
- `AUTOR_LIVRO` (associativa para Autores x Livros)
- `ITEM_PEDIDO` (associativa para Pedidos x Livros, armazenando quantidade e preço unitário histórico)

### 3. Normalização de Dados (1FN, 2FN e 3FN)
Aplicação das Formas Normais para garantia da qualidade dos dados:
- **1FN:** Eliminação de atributos compostos/multivalorados (ex: decomposição do Endereço em `Rua`, `Número`, `Bairro`, `Cidade`, `CEP`).
- **2FN:** Remoção de dependências parciais nas tabelas associativas.
- **3FN:** Remoção de dependências transitivas.

### 4. Modelo Físico (SQL DDL)
Criação dos scripts SQL (`CREATE TABLE`) com restrições de integridade (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`) e tipos de dados apropriados (`VARCHAR`, `INT`, `DECIMAL`, `DATE`).

---

## 🗄️ Estrutura do Banco de Dados (Dicionário Resumido)

| Tabela | Identificador (PK) | Chaves Estrangeiras (FK) | Principais Atributos |
| :--- | :--- | :--- | :--- |
| **EDITORA** | `id_editora` | - | `nome_fantasia`, `telefone`, `email` |
| **AUTOR** | `id_autor` | - | `nome`, `nacionalidade` |
| **LIVRO** | `isbn` | `id_editora` | `titulo`, `ano_publicacao`, `preco`, `categoria` |
| **AUTOR_LIVRO** | `(id_autor, isbn)` | `id_autor`, `isbn` | Tabela associativa |
| **CLIENTE** | `cpf` | - | `nome`, `email`, `telefone`, `rua`, `numero`, `bairro`, `cidade`, `cep` |
| **PEDIDO** | `num_pedido` | `cpf_cliente` | `data_emissao`, `valor_total` |
| **ITEM_PEDIDO** | `(num_pedido, isbn)` | `num_pedido`, `isbn` | `quantidade`, `preco_unitario` |

---

## 💻 Exemplo de Script SQL (DDL)

```sql
-- Criando a tabela Editora
CREATE TABLE Editora (
    id_editora INT AUTO_INCREMENT PRIMARY KEY,
    nome_fantasia VARCHAR(100) NOT NULL,
    telefone VARCHAR(20),
    email VARCHAR(100) UNIQUE NOT NULL
);

-- Criando a tabela Livro
CREATE TABLE Livro (
    isbn VARCHAR(13) PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    ano_publicacao INT,
    preco DECIMAL(10, 2) NOT NULL,
    categoria VARCHAR(50),
    id_editora INT NOT NULL,
    FOREIGN KEY (id_editora) REFERENCES Editora(id_editora)
);
