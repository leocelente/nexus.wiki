# Projeto PLACOPAS
## Objetivo
A ideia do projeto é ter uma plataforma online que permita proprietários de sítios na região da bacia <> em Rio Claro -RJ consigam comparar métricas (chamadas de **indicadores**) e técnicas (chamadas de **praticas**) com outros proprietários. O sistema seria operado por um técnico que preencheria, a cada ano, dados da produção, consumo e etc.

## Estrutura
A plataforma está atualmente dividida em 3 telas principais e 2 secundárias.
 - Indicadores
 - Praticas
 - Benchmark

Secundarias:
 - Pagina Inicial 
 - Casos de Estudo

Ainda não iniciado o desenvolvimento de duas páginas de operação:
 - Login
 - Preenchimento de Dados

### Caso de Uso
O fluxo de operação do visitante é resumidamente o seguinte:
 - [Indicadores] Comparar os **indicadores** entre as **propriedades**
 - [Praticas] Avaliar as praticas que impactam esses **indicadores**
 - [Praticas] Ver quais **propriedades** aplicam quais **praticas**
 - [Benchmark] Visualizar o impacto das praticas em indicadores

OBS: A classe de usuário visitante, pode ter de ser removida devido a questões de privacidade dos dados das propriedades

No caso do usuário ser o proprietário de uma das propriedades, o fluxo seria idêntico, adicionando-se apenas um destaque a sua propriedade 

O caso do técnico permitiria a entrada de dados através de uma tela de Administração, onde seria possível:
 - Adicionar/Editar/Deletar Dados de indicadores
 - Adicionar/Editar/Deletar Indicadores
 - Adicionar/Editar/Deletar Propriedades
 - Adicionar/Editar/Deletar Praticas
 - Adicionar/Editar/Deletar Relações entre Praticas e Indicadores

## Mais detalhes
Indicadores são organizados na seguinte hierarquia: 
 - Grupos: Água, Alimento, Energia -> Contem:
   - Atributos -> Contem:
     - Indicadores : Um **ou mais** números, relacionados a uma propriedade, medidos a cada ano

Praticas tem uma hierarquia mais simples:
 - Tema -> Contem:
   - Pratica: Possui uma tabela de informações sobre a aplicação e está relacionada com um ou mais Indicadores

Propriedades é bem direto:
 - Propriedade: Possui informações gerais e está relacionada (propriedade usa pratica) com uma ou mais praticas
