# Motion Duel — espelho estático

Esta publicação contém apenas o build do jogo, para manter uma cópia acessível
sem a assinatura Azure. O código fonte é mantido em repositório privado; a
versão deste build corresponde ao commit `a8b5867`.

O jogo usa a câmera e o reconhecimento de mãos no próprio navegador. O WASM
MediaPipe `0.10.35` e o modelo de mão são carregados de serviços públicos
externos; uma falha dessas origens pode afetar o reconhecimento de gestos.

Validação antes da publicação: 143 testes, build Vite, telas inicial,
calibração, tutorial e partida em 320 e 390 px no Brave sem transbordamento;
layout desktop conferido. O teste de pontuação com câmera e dois jogadores
reais ainda depende de permissão e ensaio humano. Este endereço é uma cópia de
contingência; o subdomínio `jogo.allefyrafael.codes` continua na Azure.
