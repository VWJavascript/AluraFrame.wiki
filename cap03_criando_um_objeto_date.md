# Criando um objeto date

Existem várias maneiras de construirmos uma data passando parâmetros para o construtor. Uma das formas que já vimos é que se já temos uma data, podemos colocar o retorno de getTime e passar para o construtor de Date. Será que podemos fazer este processo de forma direta? Se for possível, já resolvemos o nosso problema.

```js
adiciona(event) {

  event.preventDefault();

  let data = new Date(this.inputData.value)
  console.log(data);
}
```

Se der certo o que fizemos, será retornada a string 2016-11-12. É o texto que o construtor está recebendo. Vamos fazer um teste:

![image](https://cloud.githubusercontent.com/assets/14116020/24076505/782ef300-0c11-11e7-856b-dd9052eb1b46.png)

A data que apareceu no Console não foi a mesma, em vez disso, vemos que o dia é 11. Então, não funcionou. Temos que encontrar outra maneira de trabalhar com essa data. Outra maneira de trabalhar com Date é utilizando um array, que terá o ano, mês, dia.

Se digitarmos no Console...

```js
new Date(['2016', '11', '12']);
```

O retorno será a data correta:

![image](https://cloud.githubusercontent.com/assets/14116020/24076516/91c9772c-0c11-11e7-9bdd-81a6c9a53441.png)

Esta é uma forma de resolvermos. Precisamos ainda encontrar uma forma de transformar a data que é uma string, fique dentro do array. Como faremos com que a string saiba qual é o separador que ela deve considerar? Para isto, adicionaremos split('-'), e assim, a data será separa com hifens. Faremos um teste digitando no Console dataString.split['-']:

```js
dataString.split('-')
["2015", "12", "11"]
```

Ele nos retornou a data correta. Então, executaremos o seguinte código:

```js
adiciona(event) {

  event.preventDefault();

  let data = new Date(this.inputData.value.split('-'));
  console.log(data);
}
```

Resolvemos o problema da data.

![image](https://cloud.githubusercontent.com/assets/14116020/24076523/affc3d10-0c11-11e7-9983-1e6df5fc2567.png)

Por que conseguimos solucionar passando um array? Quando geramos o array com ano, mês e dia, ele transforma cada item em uma string e adiciona o separado. Só que quando passamos o array '2016', '11', '12', o que é o reagrupamento por debaixo dos panos de cada item usando o separador ,.

![image](https://cloud.githubusercontent.com/assets/14116020/24076526/bd136f0a-0c11-11e7-9607-3311caf6f3cc.png)

Existe no array o método join(), que une todos os itens e depois, forma uma string com separadores.

![image](https://cloud.githubusercontent.com/assets/14116020/24076529/cc538554-0c11-11e7-9351-0377c58cef28.png)

Temos a string que esperávamos receber. Mas, além de usar o split(), poderíamos utilizar o replace(). Adicionaremos uma expressão regular pedindo que seja trocado o hífen de todas as ocorrências da string (ou seja, global) por ,: replace(/-/g, ',').

```js
adiciona(event) {

    event.preventDefault();

    let data = new Date(this._inputData.value.replace(/-/g, ','));
    console.log(data);
}
```

![image](https://cloud.githubusercontent.com/assets/14116020/24076532/deafd216-0c11-11e7-95d1-03c1d1885d17.png)

A data ficou correta. Vimos que existem várias formas de resolver a questão da data, e o array nem precisa ser de string. Pode ser um array de número, que também será aceito.

