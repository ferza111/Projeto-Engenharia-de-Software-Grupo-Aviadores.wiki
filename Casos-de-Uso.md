## Diagrama
![diagrama de caso de uso](https://i.ibb.co/dbrP1bM/Capturar.jpg)
## Carregar Jogo 
|Carregar Jogo| |
|--------------|-----------------------------|
| Atores            | Usuário |
| Sumário           | Carrega o jogo no sistema |
| Pré-Condições     | Ter um arquivo txt com as notações do jogo |
| Pós-Condições     | O usuario recebe uma analise do jogo no momento atual|
| Ponto de Inclusão | Não há                   |
| Ponto de Extensão | Não há                   |


## Fluxo Principal 

| Ações do Ator     | Ações do Sistema         |
|:------------------|:-------------------------|
| 1. clica em carregar jogo| 2.le o arquivo do jogo<br> 3. faz um analise do momento atual <br> 4. o sistema devolve o melhor movimento a ser feito e a porcentagens de erros até o momento|

![Fluxo principal](https://i.ibb.co/7gBQpHk/unknown-1.png)

## Fluxo de Exceção a - Problema ao ler o arquivo (Ramificação do 2)

| Ações do Ator     | Ações do Sistema         |
|:------------------|:-------------------------|
| | 2a. Sistema exibe mensagem de "Problema ao ler o arquivo"|
 
![Fluxo de Exceção](https://i.ibb.co/Q9b9zzz/unknown-2.png)

## Fluxo de Exceção b - Problema ao fazer a analise (Ramificação do 3)

| Ações do Ator     | Ações do Sistema         |
|:------------------|:-------------------------|
| | 3b. Sistema exibe mensagem de "Problema ao fazer a analise"| 

![Fluxo de Exceção b](https://i.ibb.co/ydr46pv/unknown-3.png)



