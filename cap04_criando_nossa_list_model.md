# Criando nossa list model

A negociação está pronta! Agora temos que adicionar as negociações cadastradas na lista - lembrando que uma vez adicionadas, estas não serão mais removidas. Também não poderemos alterá-las.

Se optarmos por trabalhar com array de negociacoes não temos esse tipo de controle e podemos fazer várias operações sobre o array. A solução é criar um modelo (model) que vai encapsular a regra de uma lista de negociações. Dentro da pasta models, criaremos o arquivo ListaNegocicaoes.js. A nova classe criada, terá como atributos terá uma lista de negociações que começará com 0:

```js
class ListaNegociacoes {

    constructor() {
        this._negociacoes = []
    }

    adiciona(negociacao) {
        this._negociacao.push(negociacao);
    }
}
```

Observe que usamos o prefixo _ para indicar que a lista não deve ser alterada. Se ninguém pode acessar as propriedade de negociação dentro da lista, adicionamos o método adiciona que receberá uma negociacao. Precisamos de uma método que nos permita ler a lista de negociações e então, podermos exibi-la.

Em seguida, criaremos o getter de negociacaes. Ao instanciarmos uma lista de negociações, ela estará vazia. Por meio do método adiciona(), podemos adicionar negociações e com o método get poderemos listá-las.

```js
adiciona(negociacao) {
    this._negociacao.push(negociacao);
}

get negociacoes() {

    return this._negociacoes;
}
```

Depois, no index.html, temos que importar a nossa classe.

```html
<script src="js/app/models/Negociacao.js"></script>
<script src="js/app/controllers/NegociacaoController.js"></script>
<script src="js/app/helpers/DateHelper.js"></script>
<script src="js/app/models/ListaNegociacoes.js"></script>
```

De volta ao NegociacaoController, adicionaremos um atributo que chamarei ListaNegociacoes.

```js
class NegociacaoController {

    constructor() {

        let $ = document.querySelector.bind(document);
        this._inputData = $('#data');
        this._inputQuantidade = $('#quantidade');
        this._inputValor = $('#valor');
        this._listaNegociacoes = new ListaNegociacoes();

    }
    //...
```

Temos um atributo da Controller. Assim que cadastramos uma nova negociação, temos que construir uma nova Negociacao com os dados do formulário. Para isto, adicionaremos um novo this ao método adiciona().

```js
adiciona(event) {

        event.preventDefault();

        let negociacao =
            new Negociacao(
                DateHelper.textoParaData(this._inputData.value),
                this._inputQuantidade.value,
                this._inputValor.value
            );

        this._listaNegociacoes.adiciona(negociacao);
        console.log(this._listaNegociacoes.negociacoes);
```

Para testarmos se funciona, usamos o console.log() para exibir a lista de negociações. No navegador, vamos preencher o formulário, adicionando 12/11/2016 no campo Data, em Quantidade, usaremos o valor 1, e Valor com 100. Veremos que os dados serão exibidos corretamente.

![image](https://cloud.githubusercontent.com/assets/14116020/24077114/a95a12c4-0c21-11e7-972d-4cf34a9fb267.png)

Queremos adicionar os dados de uma nova negociação, mas o formulário ainda têm nos campos, as informações preenchidas anteriormente. Vamos encontrar um forma de limpar o formulário para que a ação não seja realizada pelos usuários. Podemos também adicionar o foco no campo data. Faremos tudo isso, adicionando abaixo do método adiciona(), o _limpaFormulario, que só poderá ser chamado pela própria classe NegociacaoController.

```js
_limpaFormulario() {
        this._inputData.value = '';
        this._inputQuantidade.value = 1;
        this._inputValor.value = 0.0

        this._inputData.focus();

    }
```

Assim que acabarmos de fazer a negociação, chamaremos o this._limpaFormulario():

```js
adiciona(event) {

    event.preventDefault();

    let negociacao = new Negociacao{
        DateHelper.textoParaData(this._inputData.value),
        this._inputQuantidade.value,
        this._inputValor.value
    };

    this._listaNegociacoes.adiciona(negociacao);
    this._limpaFormulario();

    console.log(this._listaNegociacoes.negociacoes);
}
```

Não podemos nos esquecer de importar o script em index.html. No lugar de importá-lo como último script, vamos agrupá-lo com a importação de Negociacao.js, sendo assim, tudo o que for model será importado um após o outro. Só estamos imprimindo por enquanto, porque ainda não estamos exibindo a negociação na tela. Vamos testar novamente preencher os dados do formulário.

Após preenchermos uma primeira vez todos os campos e enviarmos os dados, o formulário ficará vazio. Mas o dados da negociação foram salvos. O mesmo ocorrerá quando preenchermos pela segunda vez os dados do formulário.

![image](https://cloud.githubusercontent.com/assets/14116020/24077118/c5f33956-0c21-11e7-900a-92a16fd443c2.png)

Temos duas negociações dentro do array, cada uma com a sua devida configuração. Já estamos conseguindo adicionar elementos à lista. Mas podemos melhorar ainda o código. Nós criamos a negociações dentro do método adiciona(). Logo abaixo, criaremos outro método auxiliar que se chama _criaNegociacao. Neste, aproveitaremos o return do adiciona(). Agora o novo método será responsável por criar Negociacao:

```js
_criaNegociacao() {

  return new Negociacao{
        DateHelper.textoParaData(this._inputData.value),
        this._inputQuantidade.value,
        this._inputValor.value
    }
//...
```

Removeremos a variável negociacao do adiciona() e em vez de passarmos negociacao no this., passaremos o this._criaNegociacao:

```js
adiciona(event) {

    event.preventDefault();

    this._listaNegociacoes.adiciona(this._criaNegociacao());
    this._limpaFormulario();

    console.log(this._listaNegociacoes.negociacoes);
}
```

Até aqui, os três métodos estão assim:

```js
adiciona(event) {

    event.preventDefault();

    this._listaNegociacoes.adiciona(this._criaNegociacao());
    this._limpaFormulario();

    console.log(this._listaNegociacoes.negociacoes);
}   

_criaNegociacao() {

    return new Negociacao{
          DateHelper.textoParaData(this._inputData.value),
          this._inputQuantidade.value,
          this._inputValor.value
      }

_limpaFormulario() {
    this._inputData.value = '';
    this._inputQuantidade.value = 1;
    this._inputValor.value = 0.0

    this._inputData.focus();

            }
```

Testaremos o formulário para conferir se não quebramos nada.

![image](https://cloud.githubusercontent.com/assets/14116020/24077120/e927d30a-0c21-11e7-8de3-630c781fa380.png)

Tudo está funcionando corretamente. Então, criamos dois métodos auxiliares da controller que não deve ser chamado por fora da classe. A convenção é que apenas a classe pode chamar propriedade e os métodos sinalizados com _.

Mas será que a classe, o modelo de negociações é imutável? Será que podemos interagir com a lista de negociação? Será que podemos alterar sem passar pelo adiciona()? Vamos fazer um teste para descobrir.