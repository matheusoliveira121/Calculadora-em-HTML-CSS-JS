# Calculadora Digital

### Este projeto é uma calculadora funcional e responsiva, desenvolvida usando HTML, CSS e JavaScript. O objetivo principal foi criar uma ferramenta simples e prática, focando na lógica de programação para realizar as operações matemáticas básicas e interagir com o usuário.

# Tecnologias Utilizadas

### HTML: Usado para estruturar a página e criar os botões e a tela de exibição.

### CSS: Usado para estilizar a calculadora, deixando-a com um design limpo e funcional.

### JavaScript: A lógica principal da calculadora, responsável por toda a funcionalidade e interatividade.

# Funcionalidades do Código

## ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) HTML:

### Estrutura Principal: Uma div principal que engloba toda a calculadora.

### Tela de Exibição: Um elemento dedicado para mostrar os números e os resultados.

### Botões: Uma grade de botões para os números de 0 a 9, o ponto decimal, e todas as operações matemáticas (+, -, x, /, %, =, C).
##

## ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) JAVASCRIPT:

### O código foi dividido em funções para organizar a lógica da calculadora:

### Variáveis: Declaração de variáveis para armazenar o número atual, o primeiro número da operação e o operador.

### updateResult: Uma função que atualiza o valor exibido na tela da calculadora.

### Manipulação de Eventos: Cada botão da calculadora tem um "ouvinte de eventos" que detecta o clique do usuário, permitindo que o programa saiba qual botão foi pressionado.

### Funções Lógicas: Funções específicas para cada tipo de ação:

### addDigit(): Adiciona um novo dígito ao número que está sendo digitado.

### setOperator(): Define qual operador matemático foi selecionado (+, -, etc.).

### calculate(): Executa o cálculo final com base nos números e no operador definidos.

### clear(): Limpa a tela e todas as variáveis, reiniciando a calculadora.

### percentage(): Converte o número atual em porcentagem.

# Como usar

## Para usar a calculadora, basta seguir estes passos:

## Clone o repositório:

### git clone (https://github.com/matheusoliveira121/Calculadora-em-HTML-CSS-JS)

## Abra o arquivo:
### Navegue até a pasta do projeto e abra o arquivo index.html em seu navegador de preferência (Google Chrome, Firefox, etc.).
