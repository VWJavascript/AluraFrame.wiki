## Contrutor e métodos

Continuaremos com a construção do código. A primeira ação será apagarmos uma das Negociacoes, no arquivo index.html:

```html
<script src="ja/app/models/Negociacao.js"></script>
<script>

    var n1 = new Negociacao();
    n1.quantidade = 10;
    console.log(n1);

</script>
```

Agora, definiremos também o valor da variável, que será igual a 200.50.

```js
<script>

    var n1 = new Negociacao();
    n1.quantidade = 10;
    n1.valor = 200.50;
    console.log(n1);

</script>
```

O valor já será impresso no Console.

![image](https://cloud.githubusercontent.com/assets/14116020/24075749/07e749fa-0c00-11e7-9071-73b1c708f3b7.png)

No entanto, existe uma outra forma para passarmos uma instância de Negociacao. Imagine que no momento em que criamos uma Negociacao e a instância está nascendo, já queremos que seja definida a quantidade, valor e data. Queremos que esses dados sejam passado imediatemente para o construtor.

Se o contructor() é uma espécie de função, significa que ela aceitará parâmetros. Considerando isto, adicionaremos os valores para Negocicao() no n1:

```js
<script>
    var n1 = new Negociacao(new Date(), 5, 700);
</script>
```

Em Negociacao.js, adicionaremos os parâmetros de constructor():

```js
class Negociacao {

    constructor(data, quantidade, valor) {

        this.data = data;
        this.quantidade = quantidade;
        this.valor = valor;

    }
}
```

Observe que jogamos os parâmetros para as propriedades.

Atenção: Fique atento sobre a ordem dos parâmetros. Caso a ordem seja alterada, no HTML, os valores das instâncias ficarão incorretos.

Faremos um teste no Console para ver se tudo funcionou corretamente:

![image](https://cloud.githubusercontent.com/assets/14116020/24075768/620db086-0c00-11e7-9d99-f2ce417e629d.png)

Os valores coincidem com os que especificamos no HTML. Porém, ainda não adicionamos o volume - a quantidade multiplicada pelo valor. Faremos isto agora:

```js
<script>

    var n1 = new Negociacao(new Date(), 5, 700);
    var volume = n1.quantidade * n1.valor;
    console.log(volume);

</script>
```

Vamos imprimir o volume no Console:

![image](https://cloud.githubusercontent.com/assets/14116020/24075777/973b685c-0c00-11e7-801c-1c17a6c1e76c.png)

O valor 3500 é o resultado da operação de multiplicação. Mas estamos fazendo uma programação procedural, e sempre que o programador precisar do volume, ele mesmo terá que realizar este cálculo. Mas então, ele precisaria já saber como calcular o volume? Aumentaria a chance de erro. O que podemos fazer é dotar a classe Negociacao com comportamento. A programação orientada a objeto tem uma forte conexão entre o dado e o comportamento. Os dois caminharam juntos.

Em seguida, no index.html, em vez de incluirmos o cálculo do volume na variável n1, faremos uma pergunta para a classe.

```js
<script>

    var n1 = new Negociacao(new Date(), 5, 700);
    var volume = n1.obtemVolume();
    console.log(volume);

</script>
```

Depois, teremos que adicionar um método em Negociacao.js. Iremos combinar algo: quando criamos uma função dentro de uma classe, nós chamaremos a primeira de método. Quando a função estiver fora da classe, continuará sendo chamada de função. Então, criaremos o método obtemVolume dentro da classe Negociacao:

```js
class Negociacao {

    constructor(data, quantidade, valor) {

        this.data = data;
        this.quantidade = quantidade;
        this.valor = valor;

    }

    obtemVolume() {

        return this.quantidade * this.valor;
    }
}
```

Agora, ao executarmos o código, o valor 3500 aparecerá novamente no Console:

![image](https://cloud.githubusercontent.com/assets/14116020/24075801/18bcd64a-0c01-11e7-83c6-73c022abc69f.png)

O valor foi calculado corretamente. O objeto sabe lidar com as propriedades trabalhadas. Logo, a regra de como obter o volume está no próprio objeto. Voltamos a ter uma conexão entre dado e comportamento.

