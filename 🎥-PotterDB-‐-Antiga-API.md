> Utilizando API  para consulta de Filmes e Personagens da saga HarryPotter.

## 🔗 URL do vídeo mostrando a funcionalidade da aplicação
https://youtu.be/VSSZjv5GxnA

## 🔗 URL da Documentação
https://github.com/danielschuster-muc/potter-db

## 🔗 URL de Acesso a API
https://api.potterdb.com/
## 📒 Métodos Disponíveis
Para acessar os dados das APIs é necessário fazer um GET solicitando os seguintes endpoints.
Vamos chamar este GET através de uma linha de comando, como por exemplo: (https://api.potterdb.com/v1/characters/harry-potter).

<details close="metodo1">
<summary><b>Livros</summary></b>
 
- `/v1/books`
: Este método irá obter recursos hospedados no servidor e retornará a lista de todos os livros.

- `/v1/books/:slug`
: Este método irá obter recursos hospedados no servidor e retornará a lista de livros específicos.

</details>
 
<details close="metodo2">
<summary><b>Capítulos</summary></b>
 
- `/v1/books/:chapters`
: Este método irá obter recursos hospedados no servidor e retornará a lista de todos os capítulos de um certo livro.

- `/v1/books/:chapters/:slug`
: Este método irá obter recursos hospedados no servidor e retornará a lista de um capítulo específico de um livro específico.

</details>
 
<details close="metodo3">
<summary><b>Personagens</summary></b>
 
- `/v1/characters`
: Este método irá obter recursos hospedados no servidor e retornará a lista de todos os personagens.

- `/v1/characters/:slug`
: Este método irá obter recursos hospedados no servidor e retornará a lista de personagens específicos.

</details>
 
<details close="metodo4">
<summary><b>Filmes</summary></b>
 
- `/v1/movies/`
: Este método irá obter recursos hospedados no servidor e retornará a lista de todos os filmes.

- `/v1/movies/:slug`
: Este método irá obter recursos hospedados no servidor e retornará a lista de filmes específicos.
 
</details>

## :pushpin: Filtragem
 
- `/v1/characters?filter[name_cont_any] = name`
: Este método de organização irá filtrar os resultados retornando apenas os caracteres buscado por um nome específico.

- `/v1/characters?sort = name`
: Neste método de organização pode-se classificar os resultados por um campo específico.

- `/v1/characters?page[number = 10]&page[size = 20]`
: Este método de organização irá filtrar os resultados retornando apenas a página desejada e a quantidade de resultados que foram escolhidos.

 
## 📄  Atributos solicitados por cada Método
<details close="atributos1">
<summary><b>Livros</summary></b>

- `slug`
: O slug é um parâmetro que faz parte da URL, sendo utilizado como identificador. Nesse caso, ele identifica o livro, pelo seu ID.

- `title`
: O título deste livro.
 
- `summary`
: O resumo deste livro.
 
 - `author`
 : O autor do livro.
 
 - `realese_date`
 : Data na qual o livro foi lançado.
 
 - `pages`
 : O número de páginas deste livro.
 
 - `order`
 : A ordem cronológica deste livro dentro da saga de Harry Potter (ex: 1.Harry Potter e a pedra filosofal; 2.Harry Potter e a câmara secreta...);
 
 - `wiki`
 : Link de direcionamento para página específica deste livro.
</details>
 
<details close="atributos2">
<summary><b>Capítulos</summary></b>
  
  - `slug`
  : O slug é um parâmetro que faz parte da URL, sendo utilizado como identificador. Nesse caso, ele identifica um capítulo específico do livro.

 - `title`
  : O título deste capítulo.
  
  - `summary`
  : O resumo deste capítulo.
  
  - `order`
  : A ordem cronológica deste capítulo dentro do livro (ex: Capítulo 1, Capítulo 2...);
  
</details>
 
 <details close="atributos3">
 <summary><b>Personagens</summary></b>
  
  - `slug`
 : O slug é um parâmetro que faz parte da URL, sendo utilizado como identificador. Nesse caso, ele identifica um personagem específico, pelo seu ID.
 
 - `Name`
 : O nome deste personagem.
   
 - `Born`
 : A data de nascimento deste personagem.
  
 - `gender`
 : O gênero deste personagem.
   
 - `image`
 : Um link para uma imagem deste personagem.
   
 - `wiki`
 : Link de direcionamento para página específica deste personagem.
</details>
 
  <details close="atributos4">
 <summary><b>Filmes</summary></b>
  
  - `slug`
 : O slug é um parâmetro que faz parte da URL, sendo utilizado como identificador. Nesse caso, ele identifica um filme específico, pelo seu ID.
 
 - `title`
 : O título deste filme.
   
 - `summary`
 : O resumo deste filme.
   
 - `trailer`
 : Um link para o trailer deste filme em específico.
   
 - `wiki`
 : Link de direcionamento para página específica deste filme.
</details>
 
 
## :chart_with_upwards_trend:  Diagrama de Classes e Diagrama do Banco de Dados
<details close="classe">
<summary><b>Diagrama de Classes (API - PotterDB)</summary></b>
<h1 align="center"><img src= "https://user-images.githubusercontent.com/101807045/236312558-da40ec17-2eb6-45d4-836e-c308c62d03ce.png" heigth="800px" width="1000px"/></h1>
</details>

<details close="banco">
<summary><b>Diagrama do Banco de Dados (API - PotterDB)</summary></b>
<h1 align="center"><img src= "https://user-images.githubusercontent.com/101807045/236313053-9de16228-c41a-415c-bb09-a89b35eea7a5.png" heigth="800px" width="1000px"/></h1>
</details>