As tags dentro da automação é uma forma de rotular aquele cenário de teste para que possa ser identificado de forma unica ou em grupo. Vamos ao exemplo:\
![image](https://github.com/gustavo07/template-robot-framework/assets/13986544/3fe14c1b-ce5a-41ef-b283-f252d3b5a443)


Conforme o código acima, definimos a identificação do cenário de duas formas:\
Pode ser executado utilizando-se o nome da funcionalidade "realizar login"\
Pode ser executado apenas aquele teste referenciando o "usuario valido"\
\
Em uma situação onde teremos mais de um teste por funcionalidade, ficará da seguinte forma:
\
![image](https://github.com/gustavo07/template-robot-framework/assets/13986544/6535463a-437f-4957-9eba-078681f1f26c)


Nesse momento temos mais de um teste para a mesma funcionalidade, dado esse contexto, podemos executar (se for necessário) somente a funcionalidade de criar pedidos e a automação irá executar todos os testes com o nome "realizar login", facilitando a execução e o relatório de teste ficará com os cenários agrupados.