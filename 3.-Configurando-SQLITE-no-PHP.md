A classe PDO vai nos auxiliar a abstrair os comandos de banco de dados independetemente do tipo. Mysql, SQLite etc.

Como saber se tenho o driver do SQLITE no meu PHP?
Rode `phpinfo()` e verifique se em pdo contém sqlite. Não tem? Vamos lá!

Utilizando a versão ^8.0 do PHP, o drive para o PDOSQLite já vem instalado, basta ativá-lo.

- No seu `php.ini`, habilite com: `extension=php_pdo_sqlite.dll`

Pronto para codar!
[Exemplo de uso SQLITE em PHP com PDO](https://github.com/isaacmsl/ezcommerce/wiki/Exemplo-de-uso-SQLITE-em-PHP-com-PDO)
 