#comandos básicos:

sintaxe:
`create database nome do banco de dados;`

exemplo:
`create database banco;`

sintaxe:
`use nome do banco de dados ;`

exemplo:
`use banco`

sintaxe:
`create ta nome da tabela(componentes da tabela);`

exemplo:
`create table banco(numeroConta varchar(45),nome varchar(45),id int auto_increment primary key;`

sintaxe:
`drop database nome do banco de dados;`

exemplo:
`drop database banco;`

sintaxe:
`drop table nome da tabela;`

exemplo:
`drop table usuário;`

sintaxe:
`insert into nome da tabela()`
`values(valores)`

exemplo:
`insert into banco(numeroConta ,nome)`
`values('1287632','maco');`

sintaxe:
`select * from nome da tabela;`

exemplo:
`select * from banco;`

sintaxe:
`select componentes da tabela`
`from tabela`
`order by maior ou menor;`

exemplo:
`select numeroConta ,nome`
`from banco`
`order by asc/desc`