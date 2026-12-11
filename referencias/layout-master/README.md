# Referências EXATAS do layout master (aprovadas pelo Marcelo em 10/12)

O Terminal 1 entregou o login "parecido, não igual" (v3971). A partir de agora, **o aceite é pixel a pixel contra estes arquivos**, e não contra a descrição do prompt.

## Como usar
1. Abra cada `*.html` desta pasta no Chrome. São cópias estáticas do protótipo, com o CSS real dentro do `<head>`. O `login.html` também funciona com clique: cor, claro/escuro, Mostrar senha, erro que treme e Entrar.
2. Use o DevTools (aba Computed) para copiar os valores: tamanho de letra, peso, espaçamento, raio, sombra, cores e larguras. **Não estime nem "aproxime".**
3. Aceite de cada tela:
   - print do app e print da referência lado a lado, em 1366×768 e 1920×1080;
   - mais uma imagem de diferença (sobreposição a 50% ou pixelmatch).
   - Diferença visível é reprovação. A única exceção são os dados reais no lugar dos de exemplo.
4. Os `tela-*.png` mostram a referência a 1920 dentro do visualizador do protótipo. A barra cinza do topo é do visualizador e não faz parte do app.

## Tokens (iguais em todas as telas)
- Fonte Inter (400/500/600/700). O itálico da frase do login é **Instrument Serif** itálico (servir localmente, como a Inter).
- Claro: `--bg #F3F4F1`, `--sf #FFFFFF`, `--sf2 #F8F9F6`, `--ln #E1E4DE`, `--ink #0B0D10`, `--mu #555C63`, `--ok #1E6B45`, `--at #8A4B00`, `--oc #B3261E`, `--btn #0B0D10` (botão principal **preto**), `--btnt #FFFFFF`.
- Escuro: `--bg #0B0D10`, `--sf #14171B`, `--sf2 #1A1E23`, `--ln #272C32`, `--ink #EDEFF2`, `--mu #9CA4AD`, `--btn #EDEFF2`, `--btnt #0B0D10`.
- Cor do operador `--vi` (= `--acento`):
  - lima `#D4FF3A` com `--on #0B0D10`;
  - vinho `#7A1C3A` com `--on #FFFFFF`;
  - petróleo `#0E4A5A` com `--on #FFFFFF`.
  - `--onA` = `--on` a 12% (lima) ou 18% (vinho e petróleo), usado no fundo das tags sobre o acento.
- Cartão: fundo `--sf`, borda 1px `--ln`, **raio 22px**. Botão/pílula: raio 999px. Campo: altura 48px, raio 14px, fundo `--sf2`. Chip: 12px/600, raio 999px, padding 3px 10px.
- Escala: título da página 30px/700 (-.02em); rótulo de KPI 12px/700 maiúsculo (.04em) em `--mu`; número de KPI 26 a 44px/700 com `tabular-nums`; texto 13 a 14px.
- Movimento: pílula 380 ms `cubic-bezier(.3,1.25,.5,1)`; tag que pula 420 ms `cubic-bezier(.3,1.5,.5,1)` de scale .6; entrada de cartão 450 ms com translateY 14px e blur 4px; dígitos rolando 900 ms com 70 ms por dígito.

## LOGIN: o que está errado na v3971 (print do Marcelo, 10/12 21h30)
1. **A página não ocupa a janela.** Na v3971 há área branca à direita e embaixo. O certo:
   - `.tp` com `min-height: 100vh`, padding 18px e fundo `--bg`;
   - painel e cartão lado a lado (flex, wrap);
   - painel `flex: 1.2 1 420px`, área do cartão `flex: 1 1 380px`.
2. **Logo.** No certo, a logo é **só o círculo teal da logo-tpklog.svg**, com 48px no painel e 32px no cartão, sem o quadrado preto em volta e **sem borda preta**. Hoje ela está dentro de um quadrado escuro.
3. **Marca no painel alinhada à esquerda**, no topo, a 40px da borda (padding do painel 40px). Hoje está centralizada. A frase e as tags também ficam alinhadas à esquerda, a 40px.
4. **A linha da rota é CURVA, não reta.** Use exatamente:
   - SVG `viewBox="0 0 600 300"`, `preserveAspectRatio="xMidYMid meet"`, absoluto em `top: 22%`, largura 100% e altura 46%;
   - caminho `M40 240 C 140 240, 160 120, 260 130 S 400 230, 470 150 S 560 60, 580 50`;
   - 1 traço largo (14px, cor `--onA`, ponta redonda) e 1 tracejado por cima (3px, cor `--on`, `stroke-dasharray: 8 12`, andando com `stroke-dashoffset` de 0 a -40 em 1,2 s, linear, infinito);
   - um ponto de 7px na cor `--on` percorrendo o caminho (`animateMotion`, 7 s, infinito).

   Hoje a linha é reta, em zigue-zague.
5. **Só 4 paradas**, exatamente sobre o caminho, em (40,240), (260,130), (470,150) e (580,50). Cada uma é um círculo de raio 9 com miolo na cor do painel (`--vi`) e contorno de 3px na cor `--on`: **preto no lima, branco no vinho e no petróleo**. Hoje são 6 pontos, e alguns ficam fora da curva.
6. **O formulário fica dentro de um CARTÃO:**
   - fundo `--sf`, borda 1px `--ln`, raio 22px, largura `min(400px, 100%)`, padding 32px, gap 16px;
   - centralizado na vertical e na horizontal da metade direita.

   Hoje o formulário está solto no cinza.
7. **Ordem dentro do cartão:**
   1. logo de 32px;
   2. saudação de 28px/700 ("Boa noite");
   3. "Entre com seu e-mail ou CPF" (14px, `--mu`);
   4. **botão "Entrar como <último usuário>"**: iniciais num círculo de 36px na cor do operador, nome em negrito, "último acesso neste computador" embaixo e → à direita;
   5. divisor "ou";
   6. E-mail ou CPF;
   7. Senha, com "Esqueci a senha" sublinhado **à direita do rótulo Senha** e "Mostrar" dentro do campo;
   8. "Lembrar neste computador" (caixa de 18px na cor do operador);
   9. **Entrar**: 52px de altura, raio 999px, **preto** (`--btn`), texto branco 16px/700. **Não é verde nem degradê;**
   10. "Entrar com Google": 48px, raio 999px, fundo `--sf`, borda `--ln`;
   11. "Ainda não tem acesso? **Criar meu acesso**".
8. **Topo direito da página:** as 3 bolinhas de cor (20px, área 36px) e o botão Claro/Escuro.
9. **Rodapé, embaixo do cartão** (12px, `--mu`): ● Conexão segura · Versão NNNN · "Esqueceu o acesso? Fale com o master da empresa". O aviso "O sistema nunca desloga sozinho…" e o botão "Atualizar" (versão nova) já existem e não podem sumir: ficam nesse rodapé, em 12px.
10. Frase "Cada nota, / do galpão *ao canhoto.*": 44px/700, com "ao canhoto." em Instrument Serif itálico 52px/400. As tags ficam embaixo: 13px/600, fundo `--onA`, raio 999px, padding 6px 12px.
11. Erro: o cartão treme (400 ms, ±8px), aparece bolinha vermelha + frase, e a borda do campo errado fica `--oc`.

## Telas do sistema (`tela-*.html`)
Para cada uma, compare o app com o arquivo e corrija até ficar igual: cabeçalho, cartões de KPI, gráficos, tabela (sem buraco entre colunas), chips, painel lateral e o **menu lateral** (largura 276px; grupos de 34px; itens de 38px com ícone de 26px e raio 12px; pílula de 38px na cor do operador; busca "Ir para…" de 40px; rodapé com usuário e cores).
