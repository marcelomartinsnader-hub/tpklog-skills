---
name: tpklog-ux-motion
description: Audita e melhora telas do TPKLOG aplicando leis de UX (Fitts, Hick, Miller, Doherty, Postel, Jakob) e princípios de animação/microinteração de forma sóbria, incluindo view transition entre abas e lista → detalhe. Use ao criar ou revisar telas, formulários, listas, botões, feedbacks de carregamento ou animações no app TPKLOG.
---

# TPKLOG: leis de UX e microinterações

Origem: reel @devai.ana (14/11/2026), "O Claude entende 20 princípios de animação e UX pelo nome". A ideia central é útil: nomear o princípio no prompt gera interface melhor. Esta skill adapta a lista ao contexto do TPKLOG (logística e transporte: motoristas em campo, operadores de pátio/expedição, gestores em painel).

## Passo 0: reconhecer o projeto antes de agir

1. Identifique a stack de front-end (React, React Native, Flutter, Vue, etc.), a biblioteca de animação já usada (Framer Motion, Reanimated, Animated, CSS transitions, Lottie) e o design system/tokens existentes.
2. Mapeie os tipos de usuário e telas: app do motorista (mobile, uso em movimento, sol, luva), telas operacionais (pátio, coleta, entrega, ocorrências, comprovante/POD) e painéis web (rastreamento, KPIs).
3. Não adicione dependência nova de animação se já existir uma. Se não existir nenhuma, prefira transições nativas da plataforma ou CSS antes de propor biblioteca.
4. Liste o que encontrou e o que pretende mudar ANTES de editar. Mudanças grandes de layout precisam de confirmação do usuário.

## Parte 1: leis de UX (prioridade alta)

Para cada tela revisada, verifique e corrija:

| Lei | O que checar no TPKLOG |
|---|---|
| **Fitts** / áreas de clique maiores | Alvos de toque mínimos de 48x48 dp (ideal 56+ no app do motorista). Ações principais (Iniciar viagem, Confirmar entrega, Registrar ocorrência) grandes e ao alcance do polegar, na parte inferior. Espaçamento entre ações destrutivas e principais. |
| **Hick** | Poucas opções por decisão. Listas de motivos de ocorrência agrupadas ou com os mais frequentes primeiro. Uma ação primária por tela. |
| **Miller** | Agrupar dados em blocos (ex.: NF, destinatário, endereço, janela de entrega). Códigos longos (chave de NF-e, rastreio, placa) exibidos em grupos legíveis. |
| **Doherty (resposta < 400 ms)** | Toda ação dá feedback imediato: estado de pressionado, skeleton em listas, otimismo na UI quando seguro, indicador de envio em segundo plano para fotos/assinaturas. Considerar conexão ruim e modo offline. |
| **Postel** | Aceitar entradas flexíveis: placa com ou sem hífen, CPF/CNPJ com ou sem pontuação, telefone em vários formatos, CEP. Normalizar internamente e validar com mensagem clara. |
| **Jakob** | Seguir padrões que o usuário já conhece (navegação inferior, pull-to-refresh, mapas no padrão Google Maps/Waze, câmera nativa). Não reinventar controles. |
| **Frequência de uso** | Ações mais frequentes com menos toques e posição mais acessível; ações raras podem ir para menus. Use dados/analytics do app se existirem. |

## Parte 2: princípios de animação (com moderação)

Aplicar só onde comunica estado ou orienta o usuário. Em app operacional, animação é funcional, não decorativa.

- **Timing / slow in e slow out:** transições de 150 a 300 ms com easing (ease-out para entrada, ease-in para saída). Nada acima de 400 ms em fluxo operacional.
- **Feedback (exagerado só no essencial):** confirmação clara e marcante em eventos críticos: entrega confirmada, assinatura salva, ocorrência enviada (check animado + vibração háptica curta). Erro com leve shake e mensagem.
- **Anticipation / follow through:** transições de tela e bottom sheets que indicam de onde vêm e para onde vão.
- **Staging:** destacar a próxima ação (ex.: botão "Próxima entrega" ganha destaque quando a atual é concluída).
- **Secondary action:** pequenos sinais auxiliares, como badge pulsando para nova coleta atribuída, sem distrair.
- **Número que conta / anel que se desenha** (reel Dashboard V63, 10/12/2026): só no número principal do painel, na primeira carga, até 900 ms com ease-out e dígitos tabulares; atualização ao vivo não anima. Detalhe no item 17 da `tpklog-ui-visual`.
- **Pílula que desliza e tags que pulam** (o dono adorou, 10/12): indicador único que escorrega até o item ativo (menu e filtros), chips que entram com escala e cascata entre cartões. Números e curvas no item 21 da `tpklog-ui-visual`.
- **Arcos:** útil em movimento de marcador no mapa/rota; não forçar em UI comum.
- **Squash and stretch, pose to pose, solid drawing, appeal:** baixa prioridade no TPKLOG. Use apenas em ilustrações de estado vazio, onboarding ou ícones, se o design system permitir.

## Parte 3: efeitos de "site caro" (reel @claudia.explica.ia DgnMVxMtLFo, 11/12/2026)

O reel mostra um site de imobiliária indo "do barato ao caro" com 5 efeitos empilhados. São efeitos de **site de vitrine** (a pessoa rola e contempla). O TPKLOG é **ferramenta de trabalho** (o operador clica, digita e confere planilha o dia todo). Veredito por efeito:

| Efeito | Veredito | Por quê / como |
|---|---|---|
| **View transition** (a tela "se transforma" na outra) | **ADOTAR** | Único que ajuda o operador: mostra de onde a coisa veio. Usar a View Transitions API nativa (`document.startViewTransition`, mesma página; o TPKLOG é JS puro sem build, sem biblioteca). Onde: (a) troca de aba do layout master, só cross-fade curto no conteúdo, menu e topo fixos (`view-transition-name` neles para não piscarem); (b) linha da NF/carro/motorista que abre no painel ou modal de detalhe: a linha "cresce" até o painel e volta ao fechar (`view-transition-name` único só no elemento clicado, retirado depois). Até 250 ms, ease-out. **Nunca** em atualização ao vivo (Firestore, Draft Sync, status chegando), em digitação, em filtro digitado letra a letra ou em rolagem da planilha virtualizada. Sem suporte no navegador ou com `prefers-reduced-motion`: troca direta, mesmo código (`if (!document.startViewTransition \|\| reduzir) { atualiza(); return; }`). Durante a transição a página não aceita clique: por isso o teto de 250 ms e não encadear duas. |
| **Smooth scroll com inércia** (Lenis e parecidos) | **NÃO** | Sequestra a rolagem: a roda do mouse fica "mole", atrapalha a planilha virtualizada, o arrastar de colunas e o Ctrl+F, e pesa em PC fraco. A rolagem nativa do navegador já é a certa. No máximo `scroll-behavior: smooth` em clique de âncora ("ir para o topo", "ir para a NF"), com reduzir movimento respeitado. |
| **Texto revelado por máscara** (título surge de baixo, cortado) | **NÃO no app** | Atrasa a leitura de algo que o operador precisa ler já. Fica guardado para uma futura página de venda do TPKLOG a outras transportadoras. |
| **Foto viva no topo** (vídeo/zoom lento de fundo) | **NÃO** | Peso de rede e distração; mesma decisão do vidro fosco e da foto de fundo da `tpklog-ui-visual` (itens 9 e "não adotar"). Login segue a referência aprovada do layout master. |
| **Scrollytelling com pin** (seção trava e conta uma história enquanto rola) | **NÃO no app** | Contrário à planilha e às listas: o usuário rola para achar, não para assistir. Só serviria na página de venda futura. |

Regra que sai do reel: **o mesmo conteúdo parece outro produto só pelo movimento**. No TPKLOG isso vale para a view transition e para o que já está nos itens 17 e 21 da `tpklog-ui-visual` (números, pílula, tags); nada além disso.

Como conferir (view transition): abrir e fechar 20 NFs seguidas sem travar clique; trocar de aba com a planilha cheia sem queda de quadros (Performance do Chrome, nada acima de 50 ms); com status chegando ao vivo, nada anima; com "reduzir movimento" do Windows ligado, troca seca; no Firefox antigo, funciona sem animação.

## Parte 4: animações "pelo nome" e detalhes de design (reels @pedrozanatta1 Dgn4ThJgSBx e @jorgedaweb Dg06bz9Mhxk, 12/12/2026)

Os dois reels ensinam a **pedir o efeito pelo nome** ao Claude Code. Abaixo, o veredito de cada nome para o TPKLOG (ferramenta de trabalho, operador o dia todo na planilha). A regra que manda em todas: **o que o operador usa dezenas de vezes por dia abre na hora, sem animação** (item 7 do @jorgedaweb). Movimento só para confirmar, orientar ou mostrar de onde a coisa veio.

| Nome | Veredito | Como / por quê |
|---|---|---|
| **Uso frequente sem animação** | **ADOTAR (regra)** | Menu do botão direito, dropdowns, combo de motorista/ajudante/carro, filtros, troca de linha na planilha, atalhos de teclado: aparecem no mesmo quadro (0 ms). Animação de entrada só em coisa rara (modal de confirmação, painel de detalhe). Conferir se a pílula e as tags do item 21 da `tpklog-ui-visual` não atrasam o clique seguinte (o clique nunca espera a animação). |
| **Pulsar pra confirmar** (botão afunda ao clicar) | **ADOTAR** | `:active { transform: scale(.97) }` em 80–100 ms em botões de ação (Salvar, Mandar, Emitir, OK). Só `transform`; o clique é processado na hora, a animação é só retorno visual. |
| **Hover feedback** | **ADOTAR** | Linha da planilha, item de menu, botão e chip mudam de fundo ao passar o mouse, em até 120 ms ou sem transição; `cursor: pointer` em tudo que é clicável e nada mais. Não usar sombra que "pula" nem mudar tamanho (empurra o layout). |
| **Ícone com desfoque na troca** (copiar → ✓) | **ADOTAR, pontual** | Copiar nº da NF/chave/placa, Salvar → ✓: um ícone vira o outro com `opacity` + `filter: blur(2px)` em ≤150 ms, volta após ~1,5 s. Nunca em status ao vivo. |
| **Escurecer o fundo** | **ADOTAR** | Modal e painel lateral sobre a planilha: fundo com véu (`rgba(0,0,0,.35)` no claro, `.55` no escuro), sem blur (pesa em PC fraco). Clique no véu ou Esc fecha, exceto em formulário com dado digitado (pede confirmação). |
| **Expandir o cartão** | já coberto | É a view transition da Parte 3 (linha cresce até o detalhe). |
| **Sticky nav** | **CONFERIR** | Topo e menu fixos já existem; garantir também **cabeçalho da planilha fixo** (`position: sticky; top: 0`) e primeira coluna fixa onde houver rolagem lateral, nos dois modos de cor e com a planilha virtualizada. |
| **Dropdown menu** | **CONFERIR** | Abre na hora (regra acima), seta do teclado navega, Esc fecha, item ativo marcado, não corta na borda da tela (abre para cima se faltar espaço). |
| **Back to top** | **TALVEZ** | Só nas listas longas sem planilha virtualizada (relatórios, histórico). Botão discreto após 2 telas de rolagem, `scroll-behavior: smooth` respeitando reduzir movimento. |
| **Magnetic button, cursor spotlight, tilt card, custom cursor** | **NÃO** | Mexem no alvo ou no cursor: pioram a precisão (lei de Fitts), distraem e pesam. Efeito de vitrine; guardar para a futura página de venda do TPKLOG. |
| **Scroll reveal, revelar com máscara** | **NÃO no app** | Atrasam a leitura (mesma decisão da Parte 3). |
| **Smooth scrolling (inércia)** | **NÃO** | Já decidido na Parte 3. |
| **Efeito elástico** (lista estica e volta no fim) | **NÃO** | No celular o sistema já faz; no desktop atrapalha a rolagem da planilha. |

Como conferir a Parte 4: gravar a tela (Performance do Chrome) abrindo o menu do botão direito e o combo de motorista: o menu aparece no primeiro quadro após o clique; 30 cliques seguidos em Salvar/OK sem nenhum perdido; `grep` por `transition` em `.dropdown`, `.menu`, `.ctx` e combos não acha duração acima de 0; com "reduzir movimento" ligado, nada anima.

## Parte 5: 9 regras de "parecer rápido" (reel @zeusporai DhihqnaAEdB, 30/12/2026)

O reel muda a **sensação**, não a velocidade real (a própria legenda avisa). Conferido no código do app (main `2b964de`, v4184).

| Regra | No TPKLOG | O que fazer |
|---|---|---|
| **Postel** (aceita de qualquer jeito) | já coberto na Parte 1; **falta em campo de dinheiro** | Todo campo de reais leva a classe `campo-dinheiro` (normaliza `150.50` para `150,50`). Sem ela, o leitor que apaga o ponto grava 100 vezes mais. Achado: `#cpoDinValor` e `data-tg-valor`/`data-tg-teto`. Conferir: digitar `150.50` e ver R$ 150,50. |
| **Ilusão do trabalho** (mostrar o que está fazendo) | usar só com passo real | Mostrar etapas que de fato acontecem ("lendo 240 NFs", "emitindo 3 de 8"). Nunca passo inventado nem atraso de enfeite (regra 10). |
| **Validação na hora** | conferir por formulário | Avisar no próprio campo ao sair dele, não só ao salvar. Não apagar o que a pessoa digitou. |
| **Revelar aos poucos** | já coberto (item 29 da `tpklog-ui-visual`) | Mostrar o essencial e abrir o resto no clique. |
| **Tela esqueleto** | já existe (`esqueletoTabelaHtml`, planilha, Busca) | Reaproveitar a peça, sem criar outra. Esqueleto não pode ficar para sempre. |
| **Interface otimista** | **só com três estados** (regra 27) | No aparelho, confirmado, não subiu. Nunca "salvo" antes da nuvem; dinheiro e fiscal nunca são otimistas. |
| **0,1 segundo** | já existe (`button:active`) | Botão responde ao toque e não aceita clique repetido enquanto grava. |
| **Efeito do padrão** (opção já marcada) | **com limite** (regra 6) | Pode em data de hoje e último filtro. Não pré-marcar baixa, cobrança, emissão, exclusão nem forma de pagamento. |
| **Espera com prazo** | prazo de rede já existe (v3620, com teste) | Contagem regressiva só quando o prazo é verdadeiro. Sem previsão conhecida, mostrar quanto já foi feito. |

## Regras obrigatórias

- Respeitar `prefers-reduced-motion` (web) e a configuração de reduzir movimento do sistema (iOS/Android). Com ela ativa, trocar animações por mudanças instantâneas ou fade curto.
- Animar só `transform` e `opacity` na web; usar thread nativa no mobile (ex.: Reanimated worklets, `useNativeDriver`). Nada que derrube FPS em aparelhos Android de entrada, comuns entre motoristas.
- Contraste e legibilidade sob sol: não depender de animação ou cor sozinha para comunicar estado.
- Nenhuma animação pode atrasar o envio de dados ou bloquear a próxima ação.

## Saída esperada

1. Relatório curto por tela: lei/princípio, problema encontrado (arquivo:linha), correção proposta, impacto (alto/médio/baixo).
2. Aplicar as correções de impacto alto e médio que não mudam fluxo de negócio; listar as demais para decisão.
3. Rodar lint, type check e testes existentes após as mudanças.
4. Se nada for pertinente em uma tela, dizer isso explicitamente em vez de forçar mudanças.
