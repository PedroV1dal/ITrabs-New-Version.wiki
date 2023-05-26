# Itrabs 

##  **O projeto:**

O projeto surgiu a partir da ideia de conectar e aproximar a relação de clientes e contratantes para projetos freelancer, inspirado no famoso workana, a ideia é criar um sistema simplificado, pois identificamos que os sistemas atuais são muitos burocráticos e exigem muito esforço para que seja realizado um contrato de fato. O Itrabs fornece um sistema mais justo, onde você não precisa necessáriamente pagar para sair a frente, apesar de ter os planos pagos, onde são liberados recursos extras, mas o tratamento será de igual para igual com todos os usuários. 

O sistema utiliza de uma forma inversa, ou seja, invés dos contratantes postarem e os freelancers mandarem proposta, aqui os freelancers que criam os seus próprios posts, o que chamamos de anúncios dentro da plataforma, e assim os contratantes analisam e identificam se o perfil do profissional satisfaz o que ele busca. A comunicação pode ser feita tanto dentro do aplicativo, onde o contratante inicia uma conversa através de um sistema de chat ou se o profissional quiser, poderá disponibilizar o whatsapp para uma interação mais próxi, porém qualquer atitude suspeito ou que viole algo, pode-se mandar o link com a prova para o email dos administradores ( xxxxx@itrabs.com )

## **Arquitetura**

O sistema utilizado o Itrabs é de 3-Camadas

1. Camada de Apresentação (Front-end React): É responsável pela interface do usuário e pela interação com o usuário. O React consome as APIs REST fornecidas pelo back-end Django para obter e enviar dados.

2. Camada de Serviços/API (Back-end Django): Nessa camada, são criadas as APIs REST que expõem os endpoints para as operações do sistema. Elas podem lidar com a autenticação JWT, receber solicitações do front-end React, processar as ações solicitadas e retornar as respostas adequadas.

3. Camada de Armazenamento de Dados (MySQL): Essa camada abriga o banco de dados MySQL, que é utilizado para armazenar e recuperar os dados da aplicação. O back-end Django se comunica com o banco de dados para realizar operações de leitura e gravação de dados.
