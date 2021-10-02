|Nome |Número do requisito | Descrição |Classificação | Dependências |Esforço |Relevância |Risco| 
|-----|--------------------|-----------|--------------|--------------|--------|-----------|-----|
|Peças|1|peças do jogo|funcional||baixo|alta|alto|
|Coordenadas|2|cordenadas do tabuleiro para fazer a notação| funcional||baixo|alta|alto|
|Regras|3|regras para que não sejam feitas jogadas ilegais| funcional|1,2|medio|alta|alto|
|Carregar o jogo no software|4|carrega um arquivo com os dados em formato de notação| funcional|1,2,3|baixo|alta|alto|
| Avaliar os movimentos|5|analisa se um movimento feito foi bom ou ruim| funcional|4|alto|alta|medio|
|Fazer os movimentos|6|permite o usuário fazer movimentos em qualquer momento da analise| funcional|1,2,3|medio|media|medio|
|Níveis de profundirdes|7|aumento da complexidade da analise| funcional|5|alto|media|medio|
|Analisar desempenho|8| da um desempenho geral da partida para o usuário| funcional|4|alto|meida|medio|
|Salvar o estado do jogo|9|salva o jogo| não funcional|1,2,3|baixo|baixa|baixo|
