## Descrição do projeto

O App é um projeto que serve para armazenar uma lista de produtos.

* Tela de login (com criação e reset de senha).
* Tela que lista os produtos e que tem swipe para direita e esquerda para ações de delete e update respectivamente. Um action button que realiza a adição de novos itens. E ao tentar voltar você é deslogado.
* Tela de cadastro, que recebe o nome do produto e a imagem, que pode ser inserida via memória ou tirada na hora.
* Tela de Edição, que recebe os mesmos parâmetros do cadastro, mas já vem previamente preenchida.
* O layout foi feito de forma responsiva pra tablets e celulares.

Vale ressaltar que todas as telas que tem inputs são tratados.

Para poder realizar o controle de login e da lista de produto foi utilizado o Firebase Auth, Firestore e Storage.

Para facilitar os testes deixamos a configuração pessoal do firebase no projeto.