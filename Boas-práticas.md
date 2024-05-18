# Formas de escrever uma automação

## Sleep
> Este comando não é indicado para quando a automação precisa aguardar um tempo/elemento para poder seguir com o teste, o mais indicado neste caso seria o comando:  'Wait Until Element Is Visible'

## Elementos na camada de KeywordDefinitions
> Essa prática não é indicada pois prejudica na manutenção do código, pode haver N referencias para este elemento dificultando a rastreabilidade impactando na manutenção e o risco de quebrar outros testes. Portanto, é necessário que seja inserido em uma variável dentro da camada de PageElements, tornando-se única a alteração de um determinado elemento.

## Tempo de espera de um elemento
> Ao incluir o método 'Wait Until Element Is Visible' é necessário passar o tempo que ele vai ficar aguardando até que o elemento apareça.\
Exemplo: 'Wait Until Element Is Visible ${elemento} ${tempo_espera}'.\
Obs: ${tempo_espera} já é uma variável que contém o valor de 30 segundos.