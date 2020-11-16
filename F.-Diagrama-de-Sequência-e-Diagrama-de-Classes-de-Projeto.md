## Caso de Uso - Aprovar Locação
[![Aprovar-Locacao-Interaction1-Aprovar-Loca-o-10.png](https://i.postimg.cc/ncgStMXQ/Aprovar-Locacao-Interaction1-Aprovar-Loca-o-10.png)](https://postimg.cc/QHgJQ8kX)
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
[![Diagramas-De-Sequencia-Interaction1-Alugar-Espa-o-3.png](https://i.postimg.cc/zXs7cMQC/Diagramas-De-Sequencia-Interaction1-Alugar-Espa-o-3.png)](https://postimg.cc/svJ5Bnsx)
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
[![Registrar-Espaco-Interaction1-Registrar-Espa-o-11.png](https://i.postimg.cc/zvLwdSS2/Registrar-Espaco-Interaction1-Registrar-Espa-o-11.png)](https://postimg.cc/zHrRvhQT)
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
[![Aprovar-Espaco-Interaction1-Aprovar-Espa-o-12.png](https://i.postimg.cc/vZ7rSmfy/Aprovar-Espaco-Interaction1-Aprovar-Espa-o-12.png)](https://postimg.cc/TKw5KftN)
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
[![Diagramas-De-Sequencia-Interaction2-Avaliar-Espa-o-4.png](https://i.postimg.cc/W3ygJqLG/Diagramas-De-Sequencia-Interaction2-Avaliar-Espa-o-4.png)](https://postimg.cc/R6cNkF0h)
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
[![Diagramas-De-Sequencia-Interaction3-Realizar-Pagamento-5.png](https://i.postimg.cc/kgyjRsjW/Diagramas-De-Sequencia-Interaction3-Realizar-Pagamento-5.png)](https://postimg.cc/HrV0fw1L)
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
# Diagrama de Classes
[![Diagrama-Classes-Projeto-Diagrama-Classes-2.png](https://i.postimg.cc/6qNR0Jqq/Diagrama-Classes-Projeto-Diagrama-Classes-2.png)](https://postimg.cc/62YyWPdx)  