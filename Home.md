<h2>API: PotterDB e HarryPotterBooks<h2>

<h1 align="center"><img src= "https://user-images.githubusercontent.com/101807045/229957740-54ce8e39-fdef-4c6e-9a9d-3ce9f55fa2ae.png" heigth="250px" width="250px"/></h1>
<p align="center">
<img src="http://img.shields.io/static/v1?label=FUNCIONALIDADE&message=APRESENTA%20DADOS%20REFERENTES%20AO%20MUNDO%20DO%20HARRY%20POTTER: PERSONAGENS, FILMES%20E%20LIVROS&color=yellow&style=for-the-badge"/>
</p>

 <details open="sumarioo">
 <summary><b>Sumário:</summary></b>
  
- [ Desenvolvedores ](#Desenvolvedores)
- [ Funcionalidades da Aplicação ](#funcionalidades)
- [ HarryPotterBooks - (Criando nova API) ](#novaapi)
- [ PotterDB - (Antiga API) ](#antigaapi)
- [ Mapa de Navegação da Aplicação ](#1)
- [ Protótipo da Aplicação](#1)


</details>

## :computer: Desenvolvedores
**Desenvolvido por:** Beatriz Pereira Campos e Leonardo Ferreira Mazzuco Matias; <br>
**Turma:** 3ºDS;

## :hammer: Funcionalidades da Aplicação
<p Align="justify"> ﾠﾠO tema do nosso projeto é sobre a saga de “Harry Potter”, onde trabalhamos com o intuito de desenvolver uma aplicação diretamente focada em atrair os grandes espectadores e fãs dessa saga, procurando levar informações e trazer diversas funcionalidades, exclusividades e entretenimento ao usuário. Por mais que a aplicação possua bastante funcionalidades, nós buscamos trazer facilidade de entendimento no uso do aplicativo, introduzindo diversas imagens e caixas de texto entre as activities.  </p>

<p Align="justify"> ﾠﾠLogo na inicialização da aplicação contamos com uma tela de Splash, a qual possuí um sensor de movimento durante sua execução, sendo ele o acelerômetro (o sensor acelerômetro é ativado quando o dispositivo retorna os valores captados, e caso ele seja maior que 10, ele executará a função que foi atribuída), o qual mudará de intent após o usuário “agitar” o dispositivo (sendo algo pensado inteiramente para uma melhor interação e experiencia do usuário). </p> 

<p Align="justify"> ﾠﾠA tela de cadastro é executada logo após o funcionamento da tela de splash, e nela são solicitados alguns dados do usuário, para que ele consiga acessar a parte interna do aplicativo, sendo dados básicos para criação de um login, como: nome, criação e confirmação de senha, os quais serão armazenados externamente no banco de dados local SQLite. </p>

<p Align="justify"> ﾠﾠAdemais, se o usuário já possuir um cadastro ele pode apertar o botão que se encontra na tela de cadastro com a mensagem “Já sou Cadastrado”, e será automaticamente redirecionada a tela de login, onde terá apenas que informar o seu nome de usuário e senha (os quais caso não sejam validados, não permitiram que o tal acesse a parte interna do app, exibindo uma mensagem informando o erro), após inserir seu login o usuário terá acesso a tela home. </p>

<p Align="justify"> ﾠﾠA tela Home dá ao usuário acesso as demais activities, possuindo um menu no canto superior a esquerda. Nele é apresentado uma barra de pesquisa e um campo de seleção, contendo opções de redirecionamento a tela dos personagens e filmes, possuintes de diversas outras activities, as quais são especificas para determinado, personagem ou filme (elas contêm mais informações sobre cada filme e personagem, específico). Outro ponto importante a se destacar é que nessas opções do menu ocorre a implementação da API. </p>

<p Align="justify"> ﾠﾠA PotterDB é uma API que contém dados do universo de Harry Potter, fornecendo informações sobre os personagens e filmes da saga. Já a HarryPotterBooks é uma API criada com o propósito principal de oferecer uma ampla gama de informações sobre os livros da saga Harry Potter. </p>


***
## 📚 HarryPotterBooks - Criando nova API

> API desenvolvida para consulta de Livros da saga HarryPotter.
* [HarryPotterBooks - Criando nova API (Livros)](https://github.com/BeatrizPCamposs/HarryPotter_API/wiki/%F0%9F%93%9A-HarryPotterBooks-%E2%80%90-Criando-nova-API)

***
## 🎥 PotterDB - Antiga API
> Utilizando API  para consulta de Filmes e Personagens da saga HarryPotter.
* [PotterDB - Antiga API (Filmes e Personagens)](https://github.com/BeatrizPCamposs/HarryPotter_API/wiki/%F0%9F%8E%A5-PotterDB-%E2%80%90-Antiga-API)


***
## 🗺️ Mapa de Navegação da Aplicação
<details close="mapa">
<summary><b>Mapa de Navegação</summary></b>
<h1 align="center"><img src= "https://github.com/BeatrizPCamposs/HarryPotter_API/assets/101807045/967e1772-ad95-4a29-b6b7-bafc6140a3d7" heigth="700px" width="900px"/></h1>
</details>
 
***
## :pushpin: Protótipo da Aplicação
> Protótipo disponível em: ("https://www.figma.com/file/w0VV8BlFHCfYQUzdpNb9bV/Prot%C3%B3tipo-App-Harry-Potter---API?type=design&node-id=0%3A1&t=JSIeGcGgULknkfwW-1")
 
<details close="part1">
<summary><b>Splash, Cadastro e Login</summary></b>
<h1 align="center"><img src= "https://user-images.githubusercontent.com/101807045/236341142-e049f091-ebdd-4cac-8354-2a3e4636c90f.png" heigth="700px" width="900px"/></h1>
</details>
 
<details close="part2">
<summary><b>Home e Menu</summary></b>
<h1 align="center"><img src= "https://user-images.githubusercontent.com/101807045/236341445-99545c91-8fff-4cfe-8be7-f76465391017.png" heigth="300px" width="500px"/></h1>
</details>
 
<details close="part3">
<summary><b>Filmes e Filme Específico</summary></b>
<h1 align="center"><img src= "https://user-images.githubusercontent.com/101807045/236342105-24283d19-ddc8-4e7d-801f-4958b430575b.png" heigth="600px" width="800px"/>
</details>

 
<details close="part4">
<summary><b>Personagens e Personagem Específico</summary></b>
<h1 align="center"><img src= "https://user-images.githubusercontent.com/101807045/236342479-80d99473-0f5c-4299-9138-f84af7dfec2d.png" heigth="300px" width="500px"/></h1>
</details>
