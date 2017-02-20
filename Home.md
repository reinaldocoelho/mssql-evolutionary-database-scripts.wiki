# Evolução de Banco de Dados com MSSQL (PT-br)

Para criar um banco de dados que possa evoluir com o tempo existem várias formas, a que segue serve apenas para os bancos MSSQL da Microsoft. A ideia é permitir que um script seja executado e que ele possa rodar apenas se existirem as condições corretas para ele ser executado, por exemplo:

* Se não existir a tabela ACCOUNTS, então cria a tabela ACCOUNTS
 * Esta é uma forma de criarmos um script evolutivo para a criação da tabela de contas de acesso ao sistema.
* Outro caso é a adição de uma nova coluna onde é necessária uma verificação um pouco maior:
 * Se a tabela ACCOUNTS existe e o campo IS_DELETED não existe, então cria a coluna na tabela.

Diversas outras operações podem utilizar essa lógica e para o caso do Microsoft MSSQL segue anexo uma série de Templates que atende a grande maioria dos casos.
