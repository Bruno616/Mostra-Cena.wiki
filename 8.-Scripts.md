Movimentar: Responsável pela movimentação do jogador, além de controlar a câmera que segue o cursor do mouse, simulando uma visão em primeira pessoa.

Raycast: Funciona como a arma do jogo. O “tiro” parte da câmera do jogador e, ao acertar um prefab com a tag Enemy, ele é destruído, simulando um disparo sem projetil físico.

Mira: Complemento do Raycast, desenha uma mira no centro da tela para orientar os disparos.

Inimigo: Faz o inimigo andar para frente continuamente.

Barreira: Toda vez que um inimigo colidir com a barreira, ele será destruído.

GameManager: Atualiza a vida do jogador e coordena a transição entre cenas em situações de vitória ou derrota.

Menu: Troca de cena quando um botão é clicado.

Timer: Faz uma contagem regressiva a partir de um tempo definido e, ao chegar a zero, leva para outra cena.

Spawner: Gera inimigos a partir de um prefab, permitindo configurar tanto a velocidade de movimento quanto a frequência de spawn.

TimerBoss: Faz o Boss nascer após um período de tempo definido, que pode ser ajustado.

Boss: Faz o Boss andar para frente e perder vida quando atingido por Raycast.


