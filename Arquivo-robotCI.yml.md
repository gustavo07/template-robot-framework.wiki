# O que é um arquivo .yml
> Define os fluxos de trabalho (workflows) de integração contínua e entrega contínua (CI/CD) para um repositório de código. Esses arquivos são armazenados na pasta .github/workflows do repositório.\
> Que no caso deste projeto chama-se ".github/workflows/robotCI.yml"

## Onde eu altero o arquivo/pasta dos meus testes
> O trecho abaixo mostra que basta que você aponte para o local do arquivo/pasta. Obs.: o * representa que você quer todos os arquivos/pastas daquele diretório.

![image](https://github.com/gustavo07/template-robot-framework/assets/13986544/d7f9722d-6042-438b-89cf-5ad8a21d122c)

## Dependencias do projeto
> Caso o seu projeto necessite de alguma instalação extra, utilize esse step para instalar tudo que é preciso para o seu projeto

![image](https://github.com/gustavo07/template-robot-framework/assets/13986544/1f4a593b-c78b-4b9c-bf0f-a990af8a3720)

## if: always()
> Está linha de código é necessária pois ela irá executar o step caso o step anterior falhe, logo, é importante que ela não seja removida.