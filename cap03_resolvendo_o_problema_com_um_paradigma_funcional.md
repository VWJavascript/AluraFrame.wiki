# Resolvendo o problema com um paradigma funcional

Talvez você tenha encontrado uma solução diferente da minha, mas darei a minha "versão dos fatos". Nosso objetivo é que o Date receba no construtor o ano, mês e dia. Faremos alguns ajustes no código:

```js
adiciona(event) {

    event.preventDefault();

    let data - new Date(
        this._inputData.value
    );
    console.log(data);
}
```

Lembrando que cada um dos itens será um parâmetro do construtor. Mas o mês não tem que ser decrescido de 1. Em seguida, transformaremos a string em um array, utilizando o split('-'). Ao fazermos isto, a spring 2016-11-12 se tornará um array de três elementos. Sabemos que se passarmos da forma como já está, conseguiremos o resultado desejado. Porém, não quero que o Date receba um array, queremos que ele receba a primeira posição do array como a primeira posição do construtor e que o processo se repita com o segunda e terceiro elemento do array.

No ES6, temos o recurso spread operator. Observe o que faremos no código:

```js
adiciona(event) {

    event.preventDefault();

    let data = new Date(...this._inputData.value.split('-'));
    console.log(data);
}
```

Adicionamos ... (reticências) posicionado antes do this, com este spread operator, indicamos que o array será desmembrado - e o primeiro item do array, e cada parâmetro do Date será posicionado na mesma ordem no construtor. Como já construímos o código, a data será passada, mas o mês ficará incorreto e não será subtraído 1. Executaremos o código como está e a data aparecerá como o mês de Dezembro.

![image](https://cloud.githubusercontent.com/assets/14116020/24076634/a6cd6522-0c14-11e7-9f43-a39b71d30b73.png)

Mas conseguimos demonstrar que o spread operator está funcionando corretamente. Porém, temos que encontrar uma forma de, antes de reposionarmos cada parâmetro para o constructor, decrementarmos 1 do valor do mês. Para isto, trabalharemos com a função map(), bem conhecida no mundo JavaScript e que nos permitira subtrair 1. Então, iremos chamar a função map no array criado e dependendo do elemento, iremos diminuir -1.

```js
adiciona(event) {

    event.preventDefault();

    let data = new Date(...
        this._inputData.value
        .split('-')
        .map(function(item) {
            return item;
        })
    );
    console.log(data);
}
```

Com o return item, varremos o array onde temos ano, mês e dia, e recriaremos a mesma lista de elementos. Ou seja, não teremos nenhuma transformação. Se executássemos o código como ele está, a data continuaria com o mesmo problema. Nós precisamos que o mês 11 se torne 10.

Continuaremos tentando resolver o problema, adicionando um segundo parâmetro na função map(): indice. Incluiremos um if, no qual especificaremos que quando passarmos pelo elemento 1 (o segundo) do array, vamos subtrair 1.

```js
adiciona(event) {

    event.preventDefault();

    let data = new Date(...
        this._inputData.value
        .split('-')
        .map(function(item, indice) {
            if(indice == 1) {
                return item - 1;
            }
            return item;
        })
    );
    console.log(data);
}
```

Apesar de item ser uma string, quando usamos -1, o JS entende que deverá fazer um operação numérica e faz a conversão implícita da string. CAso não seja o segundo elemento, a posição do mês, o retorno será equivalente ao valor do elemento do array.

Veremos se o código vai funcionar. No formulário, preencheremos o campo da data com 12/11/2016. Desta vez, a data que aparecerá no Console estará correta.

![image](https://cloud.githubusercontent.com/assets/14116020/24076641/c627ab9e-0c14-11e7-8cff-d2c3513129b0.png)

Nós conseguimos, encadeando uma série de funções, converter só o segundo item do array e depois, decrementá-lo. Mas é possível eliminar o if. Em vez do laço, faremos alterações na função maps():

```js
return item - indice % 2
```

O trecho do código ficará da seguinte forma:

```js
//...
adiciona(event) {

    event.preventDefault();

    let data = new Date(...this._inputData
        .value.split('-')
        .map(function(item, indice) {
            return item - indice % 2;
        }));
```

Se estamos na primeira posição do array, o valor de indice é 0. Por isso, o resultado de indice % 2 será igual a 0 também. Se subtrairmos este valor de item, nada irá mudar. Mas quando estivermos na segunda posição do array, o indice será igual a 1. Agora, quando calcularmos 1 módulo de 2, o resultado será 1. E quando estivermos na terceira posição do array, 2 módulo de 2, também será igual a 0. Não diminuiremos nada do valor do item. Dessa forma conseguimos evitar a criação de um if.

Para entendermos melhor o que fizemos, calcularemos os módulos no Console:

![image](https://cloud.githubusercontent.com/assets/14116020/24076648/eeae6a76-0c14-11e7-9edd-311af1172286.png)

Desta forma, conseguimos evitar o if e ajustar apenas o mês. Até aqui, o nosso código ficou assim:

```js
class NegociacaoController {

    constructor() {

        let $ = document.querySelector.bind(document);
        this._inputData = $('#data');
        this._inputQuantidade = $('#quantidade');
        this._inputValor = $('#valor');

    }

    adiciona(event) {

        event.preventDefault();

        let data = new Date(...this._inputData
            .value.split('-')
            .map(function(item, indice) {
                return item - indice % 2;
            }));

        let negociacao = new Negociacao(
            data,
            this._inputQuantidade.value,
            this._inputValor.value
        );

        console.log(negociacao);
    }
}
```

Se ele for executado, teremos veremos que a data que sugirá no Console será 12 de novembro de 2016.