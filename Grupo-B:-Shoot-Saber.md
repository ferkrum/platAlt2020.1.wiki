# Shoot Saber

Nome dos Integrantes: Gabriel Borges, Giovanne Crepaldi, Guilherme Gnoatto e Matheus Ferrão

Um jogo onde a mecânica principal é defender os tiros através de um sabre de luz movimentado por um potenciometro, também podendo trocar a cor do sabre para defender tiros de outra cor, respectivamente.

Link do projeto no itch.io: https://gabrielgborges.itch.io/shoot-saber

## Log de desenvolvimento:
2020-04-29: -> Primeiro protótipo funcional com potenciômetro + video.

2020-05-06: -> Potenciômetro funcionando bem + resolução de colisões.

2020-05-13: -> Busca por assets para modelos de cenário estilo Star Wars.

2020-05-20: -> Programação para tiros de outra cor.

2020-05-27: -> Começo de ajuste para a troca de cor do sabre interagir com o botão do arduino.

2020-06-11: -> Conseguimos pegar o retorno do botao por um "SplitChar", mas ainda nao esta funcionando com o jogo pois manda mensagens inconstantes.

2020-06-17: -> A lógica de comunicação entre arduino e unity foi mudada, agora o botão e sabre são usados simultaneamente sem problemas. Estamos agora colocando todos assets que haviamos coletado na cena da Unity e começaremos a montar o mapa principal. Também adicionamos um led no arduino para acender caso a cor do sabre esteja marcada como Vermelha.

2020-06-24: -> Entrega final com o jogo funcionando em sua principal idéia de comunicação com o arduino. Os niveis começam a criar cópias de si caso o jogador sobreviva, e assim ele segue até morrer ou atingir o numero de pontos suficientes para a vitória (45).
