Projeto: BuildStock

Tecnologias:
- Java
- JSP
- Servlet
- DAO
- PostgreSQL
- Tomcat
- NetBeans

Banco:
Nome: BuildStock
Usuário: postgres
Senha: alterar no arquivo Conexao.java
Porta: 5432

Para criar a tabela, executar:

CREATE TABLE produto (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(100),
    descricao VARCHAR(255),
    categoria VARCHAR(100),
    marca VARCHAR(100),
    preco NUMERIC(10,2),
    quantidade_estoque INTEGER,
    fornecedor VARCHAR(100),
    peso NUMERIC(10,2),
    codigo_barras VARCHAR(100)
);
