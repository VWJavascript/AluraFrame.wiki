# A classe negociação

A seguir, criaremos a classe negociacao. Nós não usaremos mais a classe index.js. Nós também seguiremos a seguinte convenção: dentro da pasta js, encontramos a app, que contêm todo o código da aplicação. Dentro dela, encontraremos a subpasta models, em que estão armazenados todos os modelos. Também convencionaremos que se queremos criar a classe Negociacao.js, o script que iremos criar, começará em caixa alta (com letra maiúscula). Isto é um pouco incomum, mas isto deixará claro que o JS é uma classe. No arquivo index.html, importaremos a Negociacao.js.

Para criarmos a classe com o ES6, usaremos a sintaxe class Negociacao. Ela terá o mesmo nome do arquivo propositalmente, para que haja uma paridade e maior organização - mas não era obrigatório. E como definiremos os atributos de uma classe no ES6? Utilizando a função constructor().

```js
class Negociacao {

    constructor() {

        this.data = new Date();
        this.quantidade = 1;
        this.valor = 0.0;
    }
}
```

Especificamos que a negociação terá: data, quantidade e valor. Toda negociação terá a data atual por padrão, logo adicionamos o Date(). Para quantidade, começaremos com o valor padrão 1 e o valor, começará de 0.0.

Em seguida, no arquivo index.html, vamos incluir uma nova tag <script>. Nosso objetivo será criar duas instância de negociação, ou seja, dois objetos criados a partir da classe Negociacao. Usaremos as variáveis n1 e n2.

```js
<script>

    var n1 = new Negociacao();
    console.log(n1);

    var n2 = new Negociacao();
    console.log(n2);

</script>
```

Vamos recarregar o navegador e abrir o Console. Veja que já aparecem duas Negociacoes:

![image](https://cloud.githubusercontent.com/assets/14116020/24075575/e25e8318-0bfc-11e7-985a-3aee4a43d03f.png)

Ambas ganharam uma data, quantidade e o valor. Observe que nenhuma das Negociacoes tinham as propriedades especificadas no código. Elas foram impressas desta forma porque seguem a mesma classe.

Observe que utilizamos a palavra new no nosso código, dentro das variáveis:

```js
var n2 = new Negociacao();
console.log(n2);
```

Vejamos o que aconteceria se ela não fosse utilizada na variável n2:

```js
var n2 = Negociacao();
console.log(n2);
```

No navegador, uma mensagem de erro seria exibida no Console.

![image](https://cloud.githubusercontent.com/assets/14116020/24075581/febcee6e-0bfc-11e7-9cf4-82b968dd6fec.png)

Somos informados que a classe constructor não pode ser invocada sem operador new. O mesmo acontece quando adicionamos o new Data() dos this, no arquivo Negociacao.js:

```js
class Negociacao {

    constructor() {

        this.data = new Date();
        this.quantidade = 1;
        this.valor = 0.0;
    }
}
```

Isto ocorre porque será o operador new que fará o this ser correspondente ao objeto criado no index.html. Então, se especificamos que a quantidade da variável n1 é igual a 10, saberemos que alteramos o valor unicamente da mesma. A variável n2 continuará com o mesmo valor.

```js
<script>

    var n1 = new Negociacao();
    n1.quantidade = 10;
    console.log(n1);

    var n2 = new Negociacao();
    n2.quantidade = 20;
    console.log(n2);

</script>
```

O operador new é bastante importante por ser o responsável em criar um novo this para cada instância da classe. O this é uma variável implícita que sempre apontará para a instância que está executando a operação naquele momento.

Agora, se executarmos o código, no Console do navegador, veremos que cada Negociacao terá um valor diferente.

![image](https://cloud.githubusercontent.com/assets/14116020/24075587/20e7bbcc-0bfd-11e7-88e6-c4d2c1b082f5.png)

Caso o this não variasse para cada instância, quando alterássemos o valor da quantidade de n1, mudaríamos também a quantidade de n2. Por isso, o JavaScript não me deixa invocar uma instância sem adicionar termo new.

Então, realizamos o primeiro teste com duas estruturas semelhantes, mas com propriedades de valores diferentes.