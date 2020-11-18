## Caso de Uso - Aprovar Locação
[![Aprovar-Locacao-Interaction1-Aprovar-Loca-o-10.png](https://i.postimg.cc/D0yK9Rb4/Aprovar-Locacao-Interaction1-Aprovar-Loca-o-10.png)](https://postimg.cc/3466pS13)
**Resumo:** Locador aprova a Locação do Locatário  
**Ator Primário:** Locador  
**Precondições:**
* Locador deve estar identificado pelo sistema
* Deve haver uma locação pendente  

**Fluxo Principal:**
1. Locador procura por locações em seus espaços
2. Sistema retorna locações pendentes com seus respectivos locatários
3. Locador aprova a locação

***

### Caso de Uso - Alugar Espaço
[![Diagramas-De-Sequencia-Interaction1-Alugar-Espa-o-3.png](https://i.postimg.cc/85T8vx4X/Diagramas-De-Sequencia-Interaction1-Alugar-Espa-o-3.png)](https://postimg.cc/HJvPDZfb)
**Resumo:** Locatário busca espaço para locação  
**Ator Primário:** Locatário  
**Precondições:**  
* Locatário deve estar identificado pelo sistema
* Espaço não pode possuir agendamento para as datas solicitadas pelo locatário  

**Fluxo Principal:**
1. Locatário insere parâmetros de busca
2. Sistema busca espaço a partir dos parâmetros
3. Sistema retorna os espaços
4. Locatário solicita locação de um espaço
5. Sistema informa locador.

***

## Caso de Uso - Registrar Espaço
[![Registrar-Espaco-Interaction1-Registrar-Espa-o-11.png](https://i.postimg.cc/j2kBG2bB/Registrar-Espaco-Interaction1-Registrar-Espa-o-11.png)](https://postimg.cc/hQTCmSh0)
**Resumo:** Locador registra um espaço em sua conta  
**Ator Primário:** Locador  
**Precondições:**
* Locador deve estar identificado pelo sistema  

**Fluxo Principal:**
1. Locador inicia um processo de registro
2. Sistema retorna formulário de registro
3. Locador preenche formulário com os dados
4. Sistema cria instância de espaço junto com seu respectivo endereço e retorna os dados do Espaço
5. Sistema notifica administrador

***

## Caso de Uso - Aprovar Espaço
[![Aprovar-Espaco-Interaction1-Aprovar-Espa-o-12.png](https://i.postimg.cc/WbCQ8dSk/Aprovar-Espaco-Interaction1-Aprovar-Espa-o-12.png)](https://postimg.cc/kBN1XX0J)
**Resumo:** Administrador aprova Espaço  
**Ator Primário:** Administrador  
**Precondições:**
* Administrador deve estar identificado pelo sistema  

**Fluxo Principal:**
1. Administrador procura Espaços pendentes
2. Sistema retorna espaços com aprovação pendente
3. Administrador seleciona um espaço
4. Sistema retorna opções de aprovação
5. Administrador aprova o espaço

***

## Caso de Uso - Avaliar Espaço
[![Diagramas-De-Sequencia-Interaction2-Avaliar-Espa-o-4.png](https://i.postimg.cc/kgSLp7hh/Diagramas-De-Sequencia-Interaction2-Avaliar-Espa-o-4.png)](https://postimg.cc/jDs8WYTz)
**Resumo:** Locatário avalia espaço que foi utilizado  
**Ator Primário:** Locatário  
**Precondições:**
* Locatário deve estar identificado pelo sistema
* Transação deve ter sido concluída  

**Fluxo Principal:**
1. Locatário busca espaço de locações anteriores
2. Sistema busca informação do espaço
3. Sistema retorna o espaço
4. Locatário faz avaliação
5. Sistema registra avaliação do espaço
6. Sistema retorna confirmação de avaliação

***

## Caso de Uso - Realizar Pagamento
[![Diagramas-De-Sequencia-Interaction3-Realizar-Pagamento-5.png](https://i.postimg.cc/mDLqkCZ0/Diagramas-De-Sequencia-Interaction3-Realizar-Pagamento-5.png)](https://postimg.cc/sBLK0Bhc)
**Resumo:** Locatário realiza pagamento de locação pendente.  
**Ator Primário:** Locatário  
**Atores Secundários:** Locador  
**Precondições:**
* Locatário deve estar identificado pelo sistema
* Deve haver transação com pagamento pendente  

**Fluxo Principal:**
1. Locatário seleciona forma de pagamento (cartão de crédito, débito)
2. Locatário insere informações do cartão de crédito
3. Locatário escolhe número de parcelas pré-definidas
4. Sistema informa dados de locação para confirmação

***