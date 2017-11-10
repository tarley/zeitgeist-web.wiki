
# Caso de teste 006 _ Teste de validação do Diagrama de Banco de Dados com sucesso						 
| Roteiro       | Resultado Encontrado          | 
| ------------- |-------------|
| Entrar na URL:https://zeitgeist-web-katernets.c9users.io/|O sistema apresenta a tela inicial Zeitgeist.
|Usuário informa dados de acesso para efetuar login. |Campos usuário ou e-mail e senha devem estar disponíveis para digitação.
|Identificar no diagrama de banco de dados o campo identificador (flag) que diferencia as páginas de rascunho, aprovadas e publicadas. |Ter um campo identificador para o tipo do texto: Rascunho, Aprovado, Finalizado/Publicar.
|DBA altera campo num_numero da tabela tb_jornal para num_edicao |Nome do campo alterado.
|DBA altera atributo num_pagina da tabela tb_pagina de smallint para tinyint |Atributo alterado
|DBA altera atributo img_imagem da tabela tb_imagem de image para text|Atributo alterado