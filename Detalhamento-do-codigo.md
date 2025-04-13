![image](https://github.com/user-attachments/assets/06a3f8b3-3262-44d8-a616-ea3764092eb9)
-----

<p>Criação da função principal main que inicializa o materialAPP juntamente com o widget da pagina principal, após isso é iniciada a classe StatefulWidget MainApp que cria um estado dentro da própria classe.</p>

-----
![image](https://github.com/user-attachments/assets/cbe46604-2b42-40ed-b774-c7f090db8c0e)
-----

<p>
Criação da classe MainAPP, que herda os estados da classe MainApp. Logo após, é criada uma List com base no modelo da classe, contendo os atributos e seus respectivos tipos de dados. Em seguida, é declarada uma variável total, que futuramente receberá o length da lista — ou seja, a quantidade de itens que essa lista comporta. Com isso, o conteúdo do arquivo JSON é transformado em uma string, e essa string é então mapeada para a lista de objetos, obedecendo as restrições de tipos de dados definidas nos atributos da classe-modelo.

Após esse mapeamento, o valor do length é atribuído à variável total, e o estado do widget é atualizado automaticamente por conta desse processo de transferência de dados do JSON para a List, juntamente com a atualização da variável total.
</p>

-----
![image](https://github.com/user-attachments/assets/f45f2dc6-0ab1-49fe-a8bd-53c2053dbcd7)
-----

Aqui ele inicia o estado e atualiza o estado da função ReadJson declarada logo acima.

-----
![image](https://github.com/user-attachments/assets/ace11fea-aab0-42a8-86fb-c3fd4da4405e)
-----

Aqui temos a construção da parte visível do nosso aplicativo, começando com a criação do BuildContext, que retorna o MaterialApp, uma função que tem papel principal na estruturação e definição das rotas do aplicativo. Temos também a declaração da variável largura, que pega a largura total da tela para ser utilizada posteriormente no estilo do aplicativo.

Logo após, temos o Scaffold, que funciona como o esqueleto do app. Ele contém o body, onde utilizamos uma Scrollbar para permitir o scroll da tela tanto para cima quanto para baixo. Em seguida, temos um Center com width, que centraliza todos os widgets filhos. Em seguida, é criada a lista principal com um construtor (ListView.builder) que utiliza, como base para a quantidade de itens, a variável total, já definida anteriormente. A lista é construída com base no context de construção e no index do tipo int, retornando uma Column para melhor organização dos elementos.

Dentro da Column, utilizamos um SizedBox que especifica o tamanho total que a lista pode preencher. Logo abaixo, temos os Cards da lista, com o atributo shape para indicar que queremos bordas arredondadas, além de uma cor de fundo amarela.Na sequência, aplicamos um Padding para que os textos dos Cards não fiquem colados às bordas. Dentro desse padding, há uma nova Column contendo os textos, que são exibidos de acordo com seu index na lista. O ListView percorre essa lista, posicionando os elementos com base no índice. Por fim, cada texto recebe um estilo personalizado, com tamanho, cor e alinhamento definidos para garantir uma boa apresentação visual.