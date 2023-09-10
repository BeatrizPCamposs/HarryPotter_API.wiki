> API desenvolvida para consulta de Livros da saga HarryPotter.

`Resposta em formato JSON`

## 🔗 URL do vídeo mostrando a funcionalidade da API
* [Link de acesso ao vídeo](https://www.youtube.com/watch?v=Ljm41COBdS8)

## 📒 Métodos Disponíveis
  * `GET:` Permite a consulta de dados (consulta de livros disponíveis).
  * `POST:` Permite cadastrar novos dados (cadastro de novos livros).
  * `PUT:` Permite atualizar dados já cadastrados no banco.

## 📌 Rotas
> As rotas chamam os métodos através dos endpoints.
* **Books**

| Método | Endpoint | Funcionalidade |
| --- | --- | --- |
| GET | /api/Books | Consulta todos os livros cadastrados |
| POST | /api/Books | Adiciona um novo livro |
| GET | /api/Books/{Name} | Consulta um livro específico através do nome |

* **User**

| Método | Endpoint | Funcionalidade |
| --- | --- | --- |
| GET | /api/User | Consulta todos os usuários cadastrados |
| POST | /api/User | Adiciona um novo usuário |
| PUT | /api/User/ | Atualiza os dados de um usuário específico |

***
## :chart_with_upwards_trend:  Diagrama de Classes, Diagrama do Banco de Dados e MER
<details close="classee">
<summary><b>Diagrama de Classes (API - HarryPotterBooks)</summary></b>
<h1 align="center"><img src= "https://github.com/BeatrizPCamposs/HarryPotter_API/assets/101807045/d6a275f8-3108-44cb-906c-de10314fdd6e" heigth="600px" width="600px"/></h1>
</details>

<details close="bancoo">
<summary><b>Diagrama do Banco de Dados (API - HarryPotterBooks)</summary></b>
<h1 align="center"><img src= "https://github.com/BeatrizPCamposs/HarryPotter_API/assets/101807045/6e6d6657-20ef-4b32-9ecd-c1ad55e2e553" heigth="600px" width="600px"/></h1>
</details>
 
<details close="MER">
<summary><b>MER (API - HarryPotterBooks)</summary></b>
<h1 align="center"><img src= "https://github.com/BeatrizPCamposs/HarryPotter_API/assets/101807045/f2fbd51d-d84a-463f-925f-93e3a0284d85" heigth="600px" width="600px"/></h1>
</details>
</details>
