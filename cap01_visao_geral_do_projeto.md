# Visão geral do projeto

O projeto desse curso será um cadastro de negociações de bolsa de valores. Cadastraremos novas negociações, inclusive elas serão importadas de serviços especializados, tudo aplicando o paradigma funcional e orientado a objetos ao mesmo tempo, utilizando o melhor dos dois mundos.

Em um primeiro momento, o escopo da nossa aplicação pode parecer bem reduzido, mas é o suficiente para aplicarmos novos recursos da linguagem JavaScript, ou ECMAScript 2015 (ES6), tecnicamente falando. Além disso, organizaremos nosso código no modelo MVC (Model-View-Controller), aplicaremos padrões de projeto, programaremos assincronamente com promises, renderizaremos templates e trabalharemos com proxies, entre outras coisas.

![image](https://cloud.githubusercontent.com/assets/14116020/24075143/bcc8dd4a-0bf4-11e7-8ecc-41055df1315c.png)

Os serviços que nossa aplicação consumirá serão disponibilizados para você através de um servidor Node.js disponível com o arquivo do projeto que usaremos até o final. A ideia é que você otimize seu tempo aprendendo JavaScript sem perder horas e horas com infraestrutura, que muitas vezes é a vilã de todo treinamento.

## Instalação

Bem-vindo ao primeiro módulo avançado de JavaScript. Muitos alunos que assinavam a Alura e que já tinham conhecimento sólido em JavaScript sugeriram um curso avançado nesta linguagem que abordasse ES2015, o paradigma da orientação à objetos e padrões de projeto. Atendendo a pedidos esse curso foi criado.
Contudo, nada o impede de realizar este curso depois de ter realizado os treinamentos básicos e intermediários aqui da Alura, mas é importante que você tenha uma vivência prática do dia a dia para que padrões de projetos, o paradigma orientado a objetos se consolide. Se você não tem essa prática, não se preocupe. Apesar de eu abordar assuntos avançados, explico cada assunto como se o aluno nunca o tivesse visto, dessa maneira, dando chance para aqueles mais ousados evoluírem ainda mais.

JavaScript é muito mais do que uma linguagem para se criar efeitos visuais e sem dúvidas é a linguagem mais popular e requisitada do planeta, justamente por ser aquela que é compreendida pelo navegador.

## Infraestrutura 1 - Chrome!

Neste treinamento é necessário usar o Google Chrome versão 50 ou superior. É importante essa escolha do navegador, porque estaremos usando muitos recursos do ES6, inclusive alguns que estão sendo consolidados. Se você está inseguro, não fique. Todos os browsers hoje possuem atualização automática e desde o IE 10 a atualização do browser na plataforma Windows ficou independente do sistema operacional, isso significa que em pouquíssimas semanas todos os usuários de internet acabam recebendo o browser mais novo.

ATENÇÃO USUÁRIOS MAC: nem sempre o Chrome é instalado na língua português-brasil. Se o seu navegador exibe todas as opções de menu em inglês, ele exibirá a data da tag <input type="date"> no formato mês/dia/ano. Não há problema nenhum ir até o final do curso neste formato, mas se você quiser que o input exiba a data no formato dia/mês/ano, precisará usar a versão em *português-brasil do Chrome. Você não precisa baixar novamente seu navegador, basta abrir seu terminal e executar o comando:

```
exec defaults write com.google.Chrome AppleLanguages '(pt-BR)'
```

Veja que essa solução só é necessária se você deseja a data no formato bonitinho. Durante o treinamento, eu preferi pegar carona neste tipo de input ao invés de escrever um código de formatação. Existem zilhões de soluções aí fora para formatação, mas a ideia é usarmos tudo o que o browser oferece.

Este treinamento foi dividido em três módulos, sendo que o terceiro ainda está em produção e será liberado em breve. Sendo assim, se desconfiar que esse ou aquele assunto ficou de fora de um módulo, muito provavelmente ele será abordado no seguinte. Além disso, todos os módulos fazem parte do mesmo projeto e o módulo anterior é pré-requisito para o próximo.

Por fim, com esta introdução, só me resta desejar que você não se torne um ninja, mas um cangaceiro nesta linguagem!

## DICA: Como saber se determinada funcionalidade do ES2015+ (ES6) é suportada por cada navegador?

Durante o treinamento, evitarei dizer que determinada funcionalidade só funciona nesse ou naquele browser, porque pode ser que na semana seguinte o browser X passe a suportá-la. Contudo, para que o aluno tenha a informação mais recente dos recursos que utilizarei neste treinamento, ele pode consultar sempre que desejar: https://kangax.github.io/compat-table/es6/.

Não ache que os recursos que lhe mostrarei são experimentais, muito pelo contrário, eles já fazem parte da especificação ES6. Inclusive o conhecimento aqui adquirido pode ser aplicado na plataforma Node.js v6.0 ou superior, exceto a parte de manipulação de DOM. Além disso, se você desenvolve usando algum tipo de transpiler, como Babel ou até mesmo o famoso TypeScript, também será beneficiado. Com essas tecnologias, escrevemos um código em ES6 e no final entregamos para o navegador o mesmo código convertido para ES5, para garantir máxima compatibilidade. Sendo assim, tudo o que você aprender aqui pode ser usado.

## Infraestrutura 2 - Node.js

Em um certo ponto do nosso treinamento, precisaremos um servidor web que disponibilize URL's para serem consumidas pela nossa aplicação. Já disponibilizamos um para você dentro do projeto. Para que ele funcione, você precisa ter no mínimo o Node.js v4.0 instalado.

Você pode baixar o Node.js da sua plataforma preferida (Windows, MAC ou Linux) em https://nodejs.org. Depois de instalá-lo, para saber se ele está funcionando, basta abrir seu terminal preferido da sua plataforma e executar o comando (logo a seguir, veja as dicas caso o comando não funcione):

```
node --version
```

Este comando deve exibir a versão do Node instalada no terminal. Se por acaso o comando node não for um comando válidos tente o seguinte:

1 - Windows: não mude o diretório padrão da instalação do Node.js. Há relatos que em algumas versões do Windows a pasta do Node não é colocada no PATH do Windows, sendo necessário adicioná-la manualmente. Não sabe como? Temos um treinamento de prompt no Windows que pode ajudá-lo nesta tarefa.

2 - Linux: algumas distribuições Linux já possui um binário chamado node, que não tem nenhuma relação com o Node.js. Nestas distribuições, o binário passa a se chamar nodejs. Sendo assim, em todo lugar que eu referenciar o comando node ele deve ser trocado para nodejs.
