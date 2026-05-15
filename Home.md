# Relatório de Testes da API de CALCULADORA

> por Lucas Alves de Oliveira

## 1. Introdução

Este relatório detalha os testes realizados em uma API Flask desenvolvida em Python, abrangendo testes funcionais, exploratórios, de regressão e não funcionais. O objetivo é avaliar o comportamento da API em diferentes cenários, verificando a correção das funcionalidades, o tratamento de erros e a consistência de desempenho.

## 2. Parte 1 – Teste Funcional

### 2.1. Divisão Válida

**Cenário:** Realizar uma operação de divisão com valores válidos.**Endpoint:** `GET /calculadora/dividir?a=10&b=2`

**Resultado Esperado:**

- Status Code: `200 OK`

- Corpo da Resposta: `{"operation": "dividir", "result": 5.0}`

**Resultado Obtido:**

- Status Code: `200 OK`

- Corpo da Resposta: `{"operation": "dividir", "result": 5.0}`

**Análise:** A divisão válida foi executada corretamente, retornando o status code e o resultado esperados.

![|width=548,height=338,id=hHYcHfpIB3BSPYZxWCZzxK](https://private-us-east-1.manuscdn.com/user_upload_by_module/feedback/310519663165100597/WLLoFlfQNUKXKOtZ.png?Expires=1810355663&Signature=X5zUOjNqfBGLXkIxXvoko4NiuLYRIN4BjkqFr-KIJlNx9R2PhgQIyrYlHyJfsPQD0jpxj37U4nz1CtfEA8kR~zEY7Vq8QtKrRrCyMQXPBsDmtbFDCi4QXX69bczznqwwGSV2UXEBgNfK1dqvOCiOOfhT38hxbN6xfvRb-GZhgJfle1~N7BWxAnqsyui6B72s0QmFLf4d4VaKNsbd4qgH1iaK1bX7dLixSBsqNwNuT-bYE7C9dixBxHsTlR0OsnJ4~~HaGbHVGmQjp-5lFmOz-v3puJA9DC9vgpuT9dHLmcPlTpPoqcPZeGWaNMLED-Tpn-s2y9Lz6icz1lhQJlpl~Q__&Key-Pair-Id=K2HSFNDJXOU9YS)

### 2.2. Divisão por Zero

**Cenário:** Tentar realizar uma operação de divisão por zero.**Endpoint:** `GET /calculadora/dividir?a=10&b=0`

**Resultado Esperado:**

- Status Code: `400 Bad Request`

- Corpo da Resposta: `{"error": "Divisão por zero não é permitida"}`

**Resultado Obtido:**

- Status Code: `400 Bad Request`

- Corpo da Resposta: `{"error": "Divisão por zero não é permitida"}`

**Análise:** A API tratou corretamente a tentativa de divisão por zero, retornando o status code `400` e uma mensagem de erro clara.

![|width=506,height=320,id=N9Ji7FfzQBoO05V8XUJLVF](https://private-us-east-1.manuscdn.com/user_upload_by_module/feedback/310519663165100597/ZTCBqlUEFlWYngmP.png?Expires=1810355718&Signature=PHvUnpiGSSDKXZe3DRQ1xr9AlZC~KEirl5rR3f1dZY0Uvw0rYrRrjY5qJ8mDzLRkYzm0KzAKay~kU6GBKsSNP8eaKJG0M9cMIsz~Qs6ni6aEgzadeU-afSnPi9jznh~2Um1IApEgZzgsjMmctQjpk8-6Ip5STNYhobi3fJauir3HY2KZaHiEgytmmQ34lg-RJH6NvHftxfAqKp6Bar9q08XgTdzOtCfzZ57ezEiPocXErhSGLhJ-IuPSA0Ct~rS-Jv5mr6-JXUFdjV3N1GKsvW5VFlN7FqNYaVb4N4ixjxOdKKYpXFjxnoIJWrEfu~h-IPJqh9Ixa0yW43Kzq8aXSQ__&Key-Pair-Id=K2HSFNDJXOU9YS)

### 2.3. Multiplicação

**Cenário:** Realizar uma operação de multiplicação com valores válidos.**Endpoint:** `GET /calculadora/multiplicar?a=6&b=7`

**Resultado Esperado:**

- Status Code: `200 OK`

- Corpo da Resposta: `{"operation": "multiplicar", "result": 42.0}`

**Resultado Obtido:**

- Status Code: `200 OK`

- Corpo da Resposta: `{"operation": "multiplicar", "result": 42.0}`

**Análise:** A multiplicação foi executada corretamente, retornando o status code e o resultado esperados.

![|width=564,height=335,id=bO2ZxXBxKsghhnRYo6jLkV](https://private-us-east-1.manuscdn.com/user_upload_by_module/feedback/310519663165100597/JkEVrFEeBrZwLeaW.png?Expires=1810355751&Signature=UenQ~L7zt7WOBMPl2R2KO8dyxB2qX18FjJQqbey1~IHWxs~Zky1yFOTpVYEsNEw5njuKQxtj5DSekK8H3ZBkVc9FuZ-ib9tZsScSrT240LWkqc2DUIATMk1afjCPmqw12hLciI7VciXVhqGZVFwM-sqrxmWJNpZhFs46S7TwigtzXu1L6mbxWD1e4f4tpOngzgI3GRGWhQPxRO1ny3NF~kZNk7dlJfh~EhRWleS-bNQLpTv1Iw~7jmaksY2o6qPhWe0CXaCxd90rB10NsQTJ1C5Y9-iybOvgKBl4a3zIcdsun9NsLab0pV5z9xyLNKJRfdvzKroRhNQWPYy9jUjhDA__&Key-Pair-Id=K2HSFNDJXOU9YS)

## 3. Parte 2 – Teste Exploratório

### 3.1. JSON Inválido para `/usuarios`

**Cenário:** Enviar um JSON inválido para o endpoint de criação de usuários.**Endpoint:** `POST /usuarios`**Corpo da Requisição (Inválido):** `{"nome": "John", "email": `[`john@email.com`](mailto:john@email.com)`}` (sem aspas para o valor)

**Resultado Esperado:**

- Status Code: `400 Bad Request`

- Corpo da Resposta: Mensagem de erro indicando JSON inválido.

**Resultado Obtido:**

- Status Code: `400 Bad Request`

- Corpo da Resposta: `"error": "JSON Inválido: Expecting value na linha 1 coluna 27"`

**Análise:** A API tratou o JSON inválido de forma eficaz, retornando um status code `400` e uma mensagem de erro detalhada que aponta a causa do problema.

![|width=591,height=296,id=xeDJcu2lEzrbhcuOKoSUXM](https://private-us-east-1.manuscdn.com/user_upload_by_module/feedback/310519663165100597/cQXrbHTSkadpvqPs.png?Expires=1810356221&Signature=d4FdXetxc3o01FrSuq855C1MSToh3YHXWnnc1vXicyunsm1XpS6U2Jc8sUC~eFkg60bhA8x0RXG46DikQC8nnGKWAn-a6GosXOWG49u14THtib8N~vTacPTYrL5dKluRdpmr6upZmOnbq3J0L8xS0TOTSqXFKJjXOgU30UHYVmcyfUevzw3V8HnXPUQ1Z4k4YQl4dkcA-mdPWu3eCChxVhYjtjI-9lbCMt3bIfQD~WvDZrYnQoueQM-H52PYduok6hpscyQTDSLnzxvxCPzLyY60qT7KV4MtPJZLiqqAkvo~qPh8cqT1OdaDo52XF9aHH8lRzUT1nr8g91i2hi1tbA__&Key-Pair-Id=K2HSFNDJXOU9YS)

### 3.2. Tentativa de Método DELETE em `/usuarios` com ID inexistente

**Cenário:** Tentar deletar um usuário com um ID que não existe**Endpoint:** `DELETE /usuarios/2`

**Resultado Esperado:**

- Status Code: `404 Not Found`

- Corpo da Resposta: `{"error": "Usuario 2 nao encontrado"}`

**Resultado Obtido**

- Status Code: `404 Not Found`

- Corpo da Resposta: `{"error": "Usuario 2 nao encontrado"}`

**Análise:** A API respondeu adequadamente à tentativa de exclusão de um recurso inexistente, retornando `404 Not Found` com uma mensagem clara.

![|width=647,height=310,id=UuOJrmDDuJ3qGjsNFwJLSI](https://private-us-east-1.manuscdn.com/user_upload_by_module/feedback/310519663165100597/AYytvzrpgMcdfuDO.png?Expires=1810356298&Signature=or0x49-68nacSK5V92vTgmoc10N1DB8bomkeWF8r7jIrI9pEVaXuaoy9tNuW4hzsLoK85uu8PtME8028VWoUlALJO99wxi6e0Fir40ykhUL1IeAgccXpoTiDyO-bTY3DKAw9PDPBLtDKrQHgiy8gl4V237PDtZiTxnafbjZiLbZ6VA6U01yIQGzNiyRyc0a-cRVZpCswzxdEo1BZ04IZ8023f2wYgWAaUJf9odssTQUMXv2ppqawmHKJshHTJ6UXOZHHxe3Cdn8pFacTwIvgncEIKSLmD1yzSK5W5qKNi3cKZX1xmKfRumtHmRzPFjOX~87RtA0JvdVZRcc7Q4xElQ__&Key-Pair-Id=K2HSFNDJXOU9YS)

## 4. Parte 3 – Teste de Regressão

### 4.1. Listagem de Produtos por Categoria

**Cenário:** Listar produtos filtrados por categoria.**Endpoint:** `GET /produtos?categoria=vestuario`

**Resultado Esperado:**

- Status Code: `200 OK`

- Corpo da Resposta: Uma lista contendo apenas produtos da categoria "vestuario".

**Resultado Obtido:**

- Status Code: `200 OK`

- Corpo da Resposta: `[{"categoria": "vestuario", "id": 1, "nome": "Camisa Básica", "preco": 49.9}, {"categoria": "vestuario", "id": 2, "nome": "Calça Jeans", "preco": 159.9}]`

**Análise:** A funcionalidade de filtragem por categoria está operando corretamente, retornando os produtos esperados.

![|width=600,height=478,id=Ydax2TXVMf7KNyaCVKCMYM](https://private-us-east-1.manuscdn.com/user_upload_by_module/feedback/310519663165100597/oitbYDuhSMovIoOs.png?Expires=1810356397&Signature=wHGbVTkRCm744TByAwqLAhjRLLjN8HfUk2QF532jdYrqpZo8juBJfJzqqABbOdgOolcnku-Cq2TCSvZUcolljmhsCMghjg3DUe0A25y7wddz~RCigFyAveeKxVtaslS4HCbvfnRD7oEeBzqMthh74T1LwueVXRsnNrS7CE9bnllfvrU107B9HqQIa5JSwM43--b-OCRw7VCqo~c4Sx7SCLvdFsIo2lS1x2p8kbL0pskxG5EUxD-GhdO42PIEqCsfhBrtEr7rOAC~XUPS-xSrSA-ND-ByMwwmTlUMVKW~MzmLeznkQ11ZqzjKVVYWHxeFHh33h55g~mzDwQKeWuDHrA__&Key-Pair-Id=K2HSFNDJXOU9YS)

### 4.2. Listagem de Todos os Produtos

**Cenário:** Listar todos os produtos sem filtro.**Endpoint:** `GET /produtos`

**Resultado Esperado:**

- Status Code: `200 OK`

- Corpo da Resposta: Uma lista contendo todos os produtos cadastrados.

**Resultado Obtido:**

- Status Code: `200 OK`

- Corpo da Resposta: `[{"categoria": "vestuario", "id": 1, "nome": "Camisa Básica", "preco": 49.9}, {"categoria": "vestuario", "id": 2, "nome": "Calça Jeans", "preco": 159.9}, {"categoria": "calcados", "id": 3, "nome": "Tênis Esportivo", "preco": 299.0}, {"categoria": "eletronicos", "id": 4, "nome": "Notebook", "preco": 3499.0}, {"categoria": "eletronicos", "id": 5, "nome": "Fone Bluetooth", "preco": 199.0}]`

**Análise:** A listagem completa de produtos funciona conforme o esperado.



![](https://private-us-east-1.manuscdn.com/user_upload_by_module/feedback/310519663165100597/qzoVZJLYJyCRJCCw.png?Expires=1810356458&Signature=j9f0yglspv6GO9IRsYr9LDAzNwWiQ-1NPHsNN~yrU4kSug0-YOgqCA0NDB48EkL-T0WpMvPFNNHC0bq6Hl38gOzWLOsarNWoFDaPNFZpC2rBt~AS8GOwn8XGSuXdytQEK7~WBcRJlsG8XpalJgDR00zcwqDjWPkzoVTaA0QTQObw~5NLhGOt0Y4~qs0irjZj4SEeBFstIPerHD8uFQ8seYiOe9e-kdaezlMNhqHZKsDXLps9X4oRN0Pjvpy3Fuaul8-Pr8lAmb9jjtK9agKriOK44GTB9JiJ6CwF-xp9zfeiBRTb3hJKhhCpZrzeHSbWnsyibh~y4rxb3Kjgbtpsng__&Key-Pair-Id=K2HSFNDJXOU9YS)

### 4.3. Verificação de Quebra em Funcionalidades Anteriores

**Análise:** Após a execução dos testes de regressão, não foram identificadas quebras nas funcionalidades previamente testadas (calculadora e gerenciamento de usuários). Todos os endpoints continuam a se comportar conforme o esperado.

## 5. Parte 4 – Teste Não Funcional

### 5.1. Execução de `/status` Várias Vezes

**Cenário:** Executar o endpoint `/status` múltiplas vezes para avaliar tempo de resposta e consistência.**Endpoint:** `GET /status`

**Resultados Obtidos:**

- **Tempo Médio de Resposta:** Aproximadamente `0.00187` segundos (valor pode variar ligeiramente a cada execução).

- **Consistência das Respostas:** Todas as respostas foram consistentes, retornando `{"service": "projeto-teste-api", "status": "ok"}`.

**Análise:** O endpoint `/status` demonstrou alta performance e consistência, com tempos de resposta muito baixos e resultados idênticos em todas as requisições. Isso indica que a API está respondendo de forma rápida e estável.

![|width=568,height=216,id=4a9gpZfnp7Mot2Fkrm5pk7](https://private-us-east-1.manuscdn.com/user_upload_by_module/feedback/310519663165100597/MnSjjxasQOQiyLsQ.png?Expires=1810356712&Signature=lraWde4KsVfvIb2ekLYAVFSU2hOHu38gDh8J9B0S2mJFa15O8Yw-UNxyFISgrXDz92DQA-myySiBNSN2p7ElQ9WsLUQOrA7de2D-uSePxAqRQQruh2hkgyyIY7DdqqIF8PlLqlJTv8kFBvnNSsbkQCb2bhBdzkTDTq4C4eyBamzuqIKPl9064Ll8qC8RAUDvdneSD9Oo~-1PgdRdJARRl~f2jJttzx-oEJIVuucPLjAS68AGurAGwdkqQe1DCHPTWVD7RFqxbpsT~ID3ESEgYH4u1kEpIjxeAciTHsf7ih0y1Qc-GxfhmGcJJpREY1T4c8YvlH1HQhhy0OSg6bSGgQ__&Key-Pair-Id=K2HSFNDJXOU9YS)

## 6. Conclusão

A API testada demonstrou um bom comportamento geral. Os testes funcionais confirmaram a correção das operações de calculadora. Os testes exploratórios revelaram um tratamento robusto para JSONs inválidos e requisições para recursos inexistentes. Os testes de regressão garantiram que as funcionalidades existentes não foram comprometidas. Por fim, os testes não funcionais indicaram que o endpoint de status é rápido e consistente.

