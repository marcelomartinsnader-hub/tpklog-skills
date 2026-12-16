# Movimento do reel @code.xr Dgj0ZD8tVR9 (Dashboard V63), medido de novo em 16/12

Como: vídeo rodando a 0,1x e 0,25x no navegador do PC, todos os quadros de 1,9 s a 5,7 s capturados (30 por segundo), diferença quadro a quadro por região da tela.

## A sequência (o "movimento" que o Marcelo gostou)
1. **Clique no menu, a pílula desliza** (2,47 a 2,60 s): o fundo branco do item ativo escorrega de Dashboard até Analytics em **~150 ms**, com saída suave (rápida no começo, freando no fim). Não vi passar do ponto. O texto troca de cor junto. **Correção do item 21:** lá está 380 ms com mola, mas o vídeo mostra ~150 ms.
2. **A página velha some** (2,27 a 2,43 s): o conteúdo desfoca e apaga junto, em **~170 ms**. Fica ~70 ms de fundo vazio.
3. **Os cartões novos entram em cascata** (2,50 a 2,80 s): da esquerda para a direita, **70 ms entre um e outro**. Cada um leva **~200 ms** para sair de transparente e desfocado para nítido, subindo de leve. O título entra junto com o 3º cartão. O painel grande entra por último.
4. **Os números giram como caça-níquel** (2,8 a 4,0 s e de novo nos cartões de cliente): os dígitos rodam rápido mostrando valores aleatórios e param um por um, da esquerda para a direita, em **~1 a 1,2 s**. Não é contar de 0 até o valor.
5. **As barras crescem de baixo para cima** (3,1 a 3,6 s): uma depois da outra, **~80 ms entre elas**, **~450 ms cada**, com um pequeno passar do ponto no fim.
6. **Barras horizontais enchem da esquerda** e a rosca se desenha (tela Clientes, 4,6 a 5,1 s), em cascata de cima para baixo.
7. **Cor nos gráficos (é exatamente a ideia da sub-cor):** a barra empilhada usa **vinho com listras diagonais** para uma série (lucro) e **preto cheio** para a outra (custo). O mês atual aparece menor, em vinho cheio. Na tela Clientes cada cliente tem a própria cor (laranja, violeta, vermelho, roxo), repetida no círculo das iniciais.

## O que leva para o TPKLOG
- Itens 1 a 6 no protótipo `prototipo-movimento-e-cores.html` (menu, filtros "7 dias / 30 dias / 3 meses", troca de página, números, barras).
- No lugar do vinho com listras + preto do reel: **sub-cor cheia + sub-cor listrada** (as duas da mesma família, nas 5 cores).
- Regras que continuam: nada anima em atualização ao vivo (só em clique e na primeira carga); conteúdo clicável na hora (a animação não segura o operador); `prefers-reduced-motion` = troca direta; só transform, opacity e filter.
- Cor por fornecedor (como a cor por cliente do reel): **não** neste momento, porque briga com a regra das 5 cores e com o status. Ficou como barra na sub-cor e iniciais neutras.
