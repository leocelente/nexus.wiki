# Stack
## Interface de Usuário
O projeto é feito em JavaScript usando o framework React. Foram construidos Componentes genéricos para visualização de dados 
e Paginas em layout de duas colunas mantendo um padrão visual de duas colunas com a visualização e opções de seleção.

## Banco de Dados
Todas as informações que podem ser alteradas no uso da plataforma estão estruturadas em um banco de dados NoSQL disponibilizado pelo serviço Firebase Firestore do Google. Pessoalmente acho a estrutura de dados bem definida o suficiente para usar um SQL, mas já é legado de desenvolvimento a esse ponto.

## Hospedagem
Atualmente usa-se o serviço gratuito do Netlify que permite hospedar o site e sincronizar a versão publica com o repositório do GitHub usando Continuous Integration (CI) e Continuous Delivery (CD), ou seja todo `push` a master branch do repositório remoto causa uma atualização no site. 
 