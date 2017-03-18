# Exibindo o objeto date no formato dia/mes/ano

Conseguimos capturar as entredas dos usuários, e quando este clica no botão "Incluir" e submete o formulário, a controller instancia uma negociação já com a data convertida. Então, estamos preparados para incluir as negociações na tabela do navegador. Porém, antes, vamos resolver um assunto: a exibição da data. Atualmente, temos a opção de adicionar no negociacao.data dentro do console, na classe NegociacaoController:

```js
let negociacao = new Negociacao(
    data,
    this._inputQuantidade.value,
    this._inputValor.value
  );

  console.log(negociacao.data);
```

Na página do navegador, preencheremos o campo data com 12/11/2016. Veremos a data exibida na Console da seguinte forma:

```
Sat Nov 12 2016 00:00:00 GMT-0200 (BRST)
```

Temos que encontrar uma maneira de formatarmos a data para: dia/mês/ano. Para isto, criaremos a variável diaMesAno.

```js
let diaMesAno = negociacao.data.getDate()
+ '/' + negociacao.data.getMonth()
+ '/' + nedociacao.data.getFullYear();
console.log(diaMesAno);
```

Com o getDate() retornaremos o dia e depois, com o getMonth(), retornaremos o mês e com getFullYear(), o ano. Todos foram concetenados com a data. Observe que utilizamos o Full no ano, para que apareçam todos os digítos do ano (nós queremos evitar o bug do milênio).

No entanto, a data que aparecerá no Console ainda não será a correta.

![image](https://cloud.githubusercontent.com/assets/14116020/24076862/be77446c-0c1a-11e7-8300-9d5b0e35346a.png)

No Console, vemos o mês 10, isso ocontece porque ele veio de um array que vai de 0 a 11. Então, se a data gravada for no mês 11, ele será impresso no mês 10. No entanto, não solucionaremos somamdo +1 ao valor no array.

```js
let diaMesAno = negociacao.data.getDate()
    + '/' + negociacao.data.getMonth() + 1
    + '/' + nedociacao.data.getFullYear();

console.log(diaMesAno);
```

![image](https://cloud.githubusercontent.com/assets/14116020/24076864/cf181e4a-0c1a-11e7-951d-ea18458d9030.png)

Não existe mês 101! O JavaScript concatenou o dia com a / e resultado disso com o Month. No fim, isso virou uma string e ele então, concetenou com +1. Esta operação deve ocorrer primeiro antes da concatenação, por isso, adicionaremos os () (parentêses).

```js
let diaMesAno = negociacao.data.getDate()
    + '/' + (negociacao.data.getMonth() + 1)
    + '/' + nedociacao.data.getFullYear();

console.log(diaMesAno);
```

Básico de JavaScript. Agora, vamos executar o código e a data será impressa corretamente.

![image](https://cloud.githubusercontent.com/assets/14116020/24076865/e276d72e-0c1a-11e7-822f-028231f0117c.png)
