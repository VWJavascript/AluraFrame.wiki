# Totalizando o volume em nosso template

Vamos trabalhar com o rodapé... Atualmente, o método _template() está assim:

```js
_template(model)

    return `
    table class="table table-hover table-bordered">
                <thead>
                    <tr>
                        <th>DATA</th>
                        <th>QUANTIDADE</th>
                        <th>VALOR</th>
                        <th>VOLUME</th>
                    </tr>
                </thead>

                <tbody>
                    $(model.negociacoes.map(n => `

                          <tr>
                            <td>${DateHelper.dataParaTexto(n.data)}</td>
                            <td>${n.quantidade}</td>
                            <td>${n.valor}</td>
                            <td>${n.volume}</td>
                          </tr>

                      `)join('')
                    }
                </tbody>

                <tfoot>
                </tfoot>

         </table>
        `;
      }
```

Para totalizarmos o volume, adicionaremos a tag <td> dentro da <tfoot>:

```js
<tfoot>
    <td colspan="3"></td>
    <td>0</td>
</tfoot>
```

Observe que utilizamos a colspan com o valor 3, assim teremos três colunas. Usamos também uma <td> para o fim, que ainda tem o valor igual a 0. Mas se executarmos o código agora, ainda não será totalizado o volume.

![image](https://cloud.githubusercontent.com/assets/14116020/24077486/8c9bcdce-0c2d-11e7-92b2-aafcab901347.png)

Para totalizar, poderíamos usar o forEach() e somar cada volume da negociação com uma variável.

```js
<tfoot>
    <td colspan="3"></td>
    <td>${
        (function() {

            let total = 0;
            model.negociacoes.forEach(n => total+= n.volume);
            return total;
       })()
      }
    </td>
</tfoot>
```

Porém, dentro da expressão, precisamos retornar um valor. Quando usamos uma instrução, não podemos adicionar uma sequência de instruções. Mas seremos espertos e adicionaremos uma função dentro do $. Utilizaremos uma Immediately-invoked function expression (IIFE) ou a função imediata. Trata-se de um recurso usado na criação de escopo em JavaScript, que nos ajudará a colocar um bloco na expressão, sendo executado imediatamente. No caso, o $ receberá o total.

![image](https://cloud.githubusercontent.com/assets/14116020/24077490/9feaff8a-0c2d-11e7-9524-6ab3240cf93b.png)

Se testarmos no navegador, já será exibido o total do volume. Mas depois dessa "gambiarra", o código não ficou bonito. É possível fazer a ação de totalização de outra maneira funcional. Veremos mais adiante.

