Movimentar:
Responsavel pela movimentação do jogador, além da camera que segue o cursor do mouse, simulando uma visão em primeira pessoa na camera que está atrelada ao personagem principal.

Raycast:
O Raycast funciona como a única arma do jogo,o "tiro" parte da camera do player,ao acertar um prefab com a tag "Enemy" ele é destruido, simulando um disparo, porem sem projetil.

Mira: Um complementodo do Raycast, basicamente desenha uma mira no centro da tela.

Inimigo: Faz o inimigo andar para a frente.

Barreira:  Toda vez que um inimigo colodir com a barreira, ele será destruido.

GameMenager: Atualiza a vida do jogador, coordena a transição de cenas em vitorias e derrotas.

Menu: Troca de cena após o click de botão

Timer: Faz uma contagem regressiva a partir de um tempo definido, ao chegar ao zero leva para uma outra cena.

Spawner: Gerador de inimigos, clones de um prefab, possivel de alterar velocidade e velocidade de spawn.


