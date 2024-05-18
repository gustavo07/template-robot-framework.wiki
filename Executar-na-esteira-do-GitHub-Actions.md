# Como executar:
Para executar os testes na esteira é necessário seguir os seguintes passos:


![image](https://github.com/gustavo07/template-robot-framework/assets/13986544/3ab28945-1406-4417-b303-edac593503fa)


Quando o workflow iniciar, será possível acompanhar a execução do mesmo.


![image](https://github.com/gustavo07/template-robot-framework/assets/13986544/618403fe-7fa0-4707-ad15-3ea543ffe21f)


Aqui ele informa todos os passos que foram feitos:

![image](https://github.com/gustavo07/template-robot-framework/assets/13986544/b832d12d-abaa-4fc4-9a94-bb1a3010f672)


- Set up job - configurações do job (criação da máquina virtual e etc)
- Run actions/checkout@v3 - concede a permissão do projeto do github para a máquina virtual
- Set up Python 3.10 - instala o Python na máquina virtual
- Install dependences - instala as dependencias do projeto (com base no arquivo "Requirements.txt" localizado na raiz do projeto)
- Robot framework - Test - realiza a execução dos testes 
- Download Robot Metrics - cria um relatório personalizado
- Publish test results - insere as evidencias do teste (localizada na tela anterior na parte inferior da tela)