# Sistema de Leilões - LeiloesTDSat

## Sobre o projeto

Sistema informatizado para uma casa de leilões, desenvolvido como atividade acadêmica do curso Técnico em Desenvolvimento de Sistemas do Senac.

## Tecnologias utilizadas

- Java
- Java Swing
- MySQL
- JDBC (MySQL Connector/J 8.0.21)
- Apache NetBeans IDE
- Git
- GitHub

## Funcionalidades implementadas

- Definição da tela principal de cadastro.
- Cadastro de produtos no banco de dados.
- Mensagens de sucesso e falha no cadastro.
- Validação dos campos obrigatórios e do valor inteiro.
- Listagem dos produtos cadastrados.
- Tratamento de erros de conexão.

## Configuração do banco de dados

1. Criar o banco de dados `uc11`, se necessário, e importar o arquivo SQL fornecido com o projeto.
2. Utilizar o MySQL em `localhost`, na porta `3306`.
3. Nas variáveis de ambiente de usuário do Windows, criar `LEILOES_DB_PASSWORD` com a senha do usuário `root` do MySQL local.
4. Fechar e reabrir o NetBeans após configurar a variável de ambiente.
5. Abrir o projeto e executá-lo. A tela principal é `cadastroVIEW`.

A senha do banco de dados não é armazenada no código-fonte por motivos de segurança.

## Status do projeto

Em desenvolvimento - Atividade 2 concluída.
