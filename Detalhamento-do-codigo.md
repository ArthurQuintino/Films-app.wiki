![image](https://github.com/user-attachments/assets/06a3f8b3-3262-44d8-a616-ea3764092eb9)
-----

<p>Criação da função principal main que inicializa o materialAPP juntamente com o widget da pagina principal, após isso é iniciada a classe StatefulWidget MainApp que cria um estado dentro da própria classe.</p>

-----

![image](https://github.com/user-attachments/assets/cbe46604-2b42-40ed-b774-c7f090db8c0e)
-----

<p>
Criação da classe MainAPP que herda os estados da classe MainApp, logo apos é criado uma list com base no modelo da classe de atributos e tipos de dados, e logo após uma variável total que futuramente colocaremos o lenght da list que é a quantidade de itens que a list comporta, com isso ele transforma o json em uma string e depois mapeia a string do json para a list obedecendo as restrições de dados nos atributos, logo após é definido o lenght da variável total e o estado acaba sendo atualizado por conta desse processo de transferência de dados do json para a list, juntamente com a atualização do total do lenght.
</p>
-----

![image](https://github.com/user-attachments/assets/f45f2dc6-0ab1-49fe-a8bd-53c2053dbcd7)
-----

Aqui ele inicia o estado e atualiza o estado da função ReadJson declarada logo acima.
-----

![image](https://github.com/user-attachments/assets/ace11fea-aab0-42a8-86fb-c3fd4da4405e)
-----

Aqui temos a construção da parte visível do nosso aplicativo, começando com a construção do BuildContext que retorna o MaterialApp uma função de papel principal na estruturação e das rotas do aplicativo, nos temos também a declaração da variável largura que justamente pega a largura total da tela para futuramente utilizarmos no estilo do aplicativo, logo após temos o scaffold o esqueleto do app, que contem o body como a scrollbar para justamente deixar a tela scrollavel tanto para cima quando para baixo, logo após temos o width center que deixa todos os widgets filhos centralizados, e temos a lista principal com  o construtor que utiliza como base na quantidade de itens a variável total já antes definida. Após isso é construida a lista com base no contexto de construção e no index no tipo int, que retorna uma column para uma melhor organização, juntamente com uma sized box que especifica o tamanho total que a lista pode preencher, e após os cards da lista que tem o shape para justamente especificar que queremos um card arredondado com a cor amarela, após temos um padding pra justamente os textos dos cards nao ficarem colados ás bordas do card, e logo após temos uma column e os textos. Que são colocados de acordo com o seu index na list, já que o listview ele percorre a list colocando os elementos com base no seu index, juntamente com o estilo do texto com tamanho e cor do texto, juntamente com o alinhamento do texto.