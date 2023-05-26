# Itrabs 

##  **O projeto:**

O projeto Itrabs surgiu com a intenção de revolucionar a relação entre clientes e contratantes no contexto dos projetos freelancers, inspirado em plataformas conhecidas como o Workana. A nossa ideia é criar um sistema simplificado, uma vez que identificamos que os sistemas atuais são muito burocráticos e exigem muito esforço para a efetivação de contratos.

O diferencial do Itrabs é oferecer um ambiente mais justo, no qual os usuários não precisam necessariamente pagar para ter vantagens. Embora ofereçamos planos pagos com recursos extras, o tratamento dado a todos os usuários será igualitário. Acreditamos na democratização do acesso às oportunidades e no estímulo ao crescimento profissional.

No Itrabs, adotamos um modelo inverso ao convencional. Em vez de os contratantes postarem projetos e os freelancers enviarem propostas, aqui são os freelancers que criam seus próprios anúncios dentro da plataforma, chamados de "anúncios de serviços". Dessa forma, os contratantes podem analisar esses anúncios e identificar se o perfil do profissional atende às suas necessidades. Isso proporciona mais liberdade e autonomia aos freelancers na busca por oportunidades.

A comunicação entre contratantes e freelancers pode ser feita tanto dentro do aplicativo, por meio de um sistema de chat, quanto através do WhatsApp, caso o profissional queira uma interação mais próxima. No entanto, ressaltamos que qualquer comportamento suspeito ou violação das diretrizes da plataforma pode ser denunciado enviando o link com a prova para o e-mail dos administradores ([xxxxx@itrabs.com](mailto:xxxxx@itrabs.com)).

## **Arquitetura**

O sistema utilizado o Itrabs é de 3-Camadas

* Camada de Apresentação (Front-end React): É responsável pela interface do usuário e pela interação com o usuário. O React consome as APIs REST fornecidas pelo back-end Django para obter e enviar dados.

* Camada de Serviços/API (Back-end Django): Nessa camada, são criadas as APIs REST que expõem os endpoints para as operações do sistema. Elas podem lidar com a autenticação JWT, receber solicitações do front-end React, processar as ações solicitadas e retornar as respostas adequadas.

* Camada de Armazenamento de Dados (MySQL): Essa camada abriga o banco de dados MySQL, que é utilizado para armazenar e recuperar os dados da aplicação. O back-end Django se comunica com o banco de dados para realizar operações de leitura e gravação de dados.

## Links e Repositórios

Aqui estão os links relacionados ao projeto:

- Repositório completo: [https://github.com/PedroV1dal/ITrabs-New-Version]
  - https://github.com/PedroV1dal/ITrabs-New-Version

### Front-End
- Repositório do Front-end: [https://github.com/PedroV1dal/ITrabs-New-Version/tree/main/client]
  - https://github.com/PedroV1dal/ITrabs-New-Version/tree/main/client

O projeto foi inicializado através do vite `npm create vite@latest`, onde está sendo utilizado o react com javascript e o tailwincss para a estilização.

Conta com apoio de algumas bibliotecas do react como:
  - react-router-dom: para gerenciamento de rotas na aplicação.
  - axios: para fazer requisições HTTP.
  - @phosphor-icons/react: uma biblioteca de ícones para uso na interface.
  - redux: para gerenciamento de estado global
  - react-redux: para integração do Redux com o React
  - @reduxjs/toolkit: uma coleção de utilitários para facilitar o uso do Redux.

### Back-End
- Repositório do Back-end: [https://github.com/PedroV1dal/ITrabs-New-Version/tree/main/backend]
  - https://github.com/PedroV1dal/ITrabs-New-Version/tree/main/backend

O projeto do lado do servidor foi criado através do django `django-admin startproject <name>` com o apoio das seguintes dependências: 

  - Django 4.2.1: um framework web em Python para desenvolvimento rápido e limpo.
  - django-cors-headers 4.0.0: uma biblioteca para lidar com os cabeçalhos CORS (Cross-Origin Resource Sharing) no Django.
  - django-multiselectfield 0.1.12: um campo de seleção múltipla personalizado para o Django.
  - djangorestframework 3.14.0: um framework para construção de APIs REST no Django.
  - djangorestframework-simplejwt 5.2.2: uma biblioteca para implementação de autenticação JWT (JSON Web Tokens) no Django.
  - mysqlclient 2.1.1: um pacote Python para conexão e interação com bancos de dados MySQL.

## Banco de Dados

No projeto Itrabs, utilizamos o banco de dados MySQL para armazenar e recuperar os dados da aplicação. O MySQL é um sistema de gerenciamento de banco de dados relacional amplamente utilizado devido à sua confiabilidade, desempenho e facilidade de uso.

Para facilitar a configuração e execução do MySQL, o projeto utiliza o Docker. O Docker é uma plataforma que permite empacotar, distribuir e executar aplicativos em contêineres, oferecendo isolamento e portabilidade. É gerado um arquivo compose do docker `docker-compose.yml` onde ao rodar `docker-compose up -d` é gerado um container executando o nosso sql 