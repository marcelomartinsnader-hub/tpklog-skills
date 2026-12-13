---
name: tpklog-ui-visual
description: Padrão visual dos painéis web do TPKLOG (gestor/operação) inspirado em dashboards modernos - KPIs, kanban de cargas por etapa, cards de status, sidebar com badges, tokens e grid bento, detalhe em modal, documento com carimbo de status, tema branco + vinho (tokens claro/escuro, card herói, números que contam). Use ao criar ou redesenhar painéis, listas de cargas/viagens, telas de fatura/CT-e/comprovante. Não usar para o app do motorista sem adaptar às regras da tpklog-ux-motion.
---

# TPKLOG: padrão visual de painéis

Origem (25/11/2026): três reels de dashboard avaliados juntos.
- @_code_and_chill_ DejdH-cvBKB (CRM "rapport"): kanban por etapa, KPIs, card que expande em modal, documento com carimbo de status.
- @code.xr DfcQ2TrTbGV ("Dashboard V22"): tokens CSS, grid bento, sidebar em pílula, KPIs com mini barras, vidro fosco.
- @code.xr DgC6ruhT2NZ ("Glassy Sidebar V10"): sidebar com item ativo, badges e modo recolhido.
- @code.xr DfeTS2Jzcgx ("Glassy Dashboard V24", acrescentado no mesmo dia): cabeçalho "N coisas precisam de você", barra de ações rápidas com contador, card do dia com anel de meta + agenda, gráfico com seletor de período (itens 10 a 12 e ajuste no 7).
- @code.xr Dgj0ZD8tVR9 ("Dashboard V63", 10/12/2026, o dono adorou): tema branco + vinho. Virou a seção "Tema vinho" (itens 14 a 22; o foco é o movimento das tags, item 21). Protótipo do Início do dia em claro e escuro: https://claude.ai/artifact/VLpeE6i9pX3W7vrXgda8JV

A ideia aproveitável não é copiar o visual, e sim **organizar a operação de transporte em etapas visíveis**, com números grandes e detalhe sem trocar de tela. Complementa a `tpklog-ux-motion` (leis de UX e animação continuam valendo).

## Passo 0: reconhecer antes de mexer

1. O TPKLOG é JS puro sem build: nada de React/Framer Motion/Tailwind novo. Use CSS (custom properties, grid, `transition`, `@starting-style`) e, onde houver suporte, a View Transitions API com fallback sem animação.
2. Levante tokens/estilos existentes (cores, fontes, raios, sombras) e as telas de painel atuais. Liste o que pretende mudar e **peça aprovação antes**; nada de redesenho geral de uma vez.
3. **Tela piloto primeiro:** aplique o padrão numa única tela do painel do gestor, valide com o usuário e só então estenda às outras.
4. Respeite a fila do `PLANO-SKILLS.md`: os itens aprovados desta skill entram no fim da fila, não furam.

## Itens (avaliar um a um: Já feito / Pertinente / Não se aplica / Conflita)

| # | Padrão do reel | Tradução para o TPKLOG | Prioridade |
|---|---|---|---|
| 1 | Kanban de pipeline com colunas coloridas e contador | Quadro de cargas/viagens por etapa (ex.: Programada, Coleta, Em trânsito, Entrega, Ocorrência, Finalizada), com contador e valor/peso total por coluna. Mover card = mudar status, com confirmação e toast "movido para X" + desfazer. | Alta |
| 2 | KPIs no topo com número grande + chip de variação / mini barras | Faixa de 3 a 5 KPIs do gestor (números com `font-variant-numeric: tabular-nums`) (entregas no prazo %, viagens ativas, ocorrências abertas, faturamento do mês) com variação vs. período anterior e, se houver dado, mini barras dos últimos 7 dias. Máximo 5 (Miller). | Alta |
| 2b | Tokens CSS + grid "bento" | Um arquivo de tokens (cores, raios, sombras, espaçamentos, cores de status) e o painel do gestor montado em grid de cards de tamanhos variados (KPIs, quadro de cargas, ocorrências, agenda de coletas). Base para todos os outros itens. | Alta |
| 3 | Card que expande em modal sobre fundo desfocado | Clicar numa carga abre o detalhe em painel/modal sem perder a lista (manter filtro e rolagem). Fechar com Esc e clique fora; foco preso no modal (acessibilidade). | Média |
| 4 | Documento em modal com ações e carimbo "PAID" | Visualização de CT-e/MDF-e/fatura/comprovante com ações claras (Baixar PDF, Copiar link, Marcar como paga/entregue) e selo de status (PAGO, ENTREGUE, CANCELADO) aparecendo com animação curta (≤ 300 ms). | Média |
| 5 | Cards de cor cheia por categoria | Cor por status, **sempre acompanhada de texto/ícone** (nunca só cor). Paleta de status fixa em tokens (`--status-transito`, `--status-ocorrencia`...), contraste AA mínimo. | Média |
| 6 | Sidebar (pílula escura / glassy) + navegação em pílulas | Sidebar do painel web: logo no topo, item ativo com fundo destacado + ícone + rótulo, **badge numérico de pendências** (ocorrências, coletas atrasadas), modo recolhido só com ícones e tooltip. Abrir/recolher segue a `tpklog-ux-motion` (150 a 300 ms, `transform`). No celular ela vira navegação inferior (Jakob); não aplicar no app do motorista. | Média |
| 7 | Gráficos (linha com tooltip, barras por segmento, anel de meta, seletor de período) | Só onde já existe dado confiável. Preferir SVG/CSS ou biblioteca já presente; não adicionar dependência pesada só para gráfico. Seletor de período em botões segmentados (7 dias / 30 dias / 12 meses) que só refaz o gráfico, sem recarregar a tela. | Baixa |
| 8 | Fundo em degradê pastel, texto cinza claro e pequeno | **Não adotar** em telas operacionais: baixo contraste, ruim sob sol e em monitor de pátio. No máximo como fundo do painel do gestor, com texto em contraste AA. | Não |
| 9 | Glassmorphism (vidro fosco: `backdrop-filter: blur` + fundo translúcido) | **Não é padrão.** Opcional só em overlays/modais do painel web desktop, com fundo opaco de fallback e contraste AA garantido. **Proibido no app do motorista**: perde contraste no sol e `backdrop-filter` pesa em Android barato (conflita com `tpklog-performance`). | Não (exceto overlay desktop) |
| 10 | Saudação + "7 coisas precisam da sua atenção" | Cabeçalho do painel do gestor com a data e **um resumo do que exige ação hoje** (ex.: "3 canhotos para conferir · 2 ocorrências abertas · 1 coleta sem motorista"), cada parte clicável levando à lista filtrada. Usar as mesmas contagens dos badges da sidebar (uma fonte só). Se não houver pendência, dizer isso ("Nada pendente agora"). | Alta |
| 11 | Linha de ações rápidas com contador ("Review requests · 3 waiting") | Faixa de 4 a 6 atalhos das tarefas diárias do gestor, cada um com ícone, verbo e contador de pendências: Conferir canhotos (N), Tratar ocorrências (N), Escalar motorista (N coletas sem motorista), Emitir CT-e/MDF-e (N), Baixar relatório. Contador zerado fica discreto, não some (posição fixa, Jakob). | Média |
| 12 | Card herói com anel de progresso + card de agenda do dia | Card "Hoje": anel com % de entregas do dia concluídas (ex.: 68% = 34 de 50) e 3 números abaixo (em trânsito, atrasadas, ocorrências); ao lado, agenda do dia com coletas/entregas por horário e etiqueta de atraso. Anel só com dado real do dia; atualizar sem piscar a tela. | Média |
| 13 | Nome certo dos componentes (reel @claudia.explica.ia DgaRzPIRCFd) | **Toast** (aviso curto que some sozinho: "Salvo", "CT-e emitido", com desfazer quando der) no lugar de `alert()`; **skeleton** (contorno cinza da lista enquanto carrega) no lugar de spinner/tela branca; **breadcrumb** (Painel › Cargas › OC 12363715) nas telas de detalhe do desktop; **accordion** (seções que abrem e fecham) em formulários longos e no detalhe da carga; **menu kebab** (⋮) nos cards e linhas para ações secundárias (Editar, Reenviar, Cancelar), deixando a ação principal visível. Um componente de cada, reaproveitado em todas as telas. | Média |

## Tema vinho (reel Dashboard V63, 10/12/2026)

O que o reel mostra: fundo quase branco e quente, uma única cor de marca (vinho/bordô) usada com economia, cartões brancos de canto bem redondo (22 a 28 px), botões em pílula (escuro = ação principal, claro = secundária), um card herói vinho com uma palavra em serifa itálica no título, anel de progresso que se desenha, números que contam até o valor, faixa da semana com o dia de hoje em pílula vinho, agenda com barra de cor por item, KPIs com ícone em círculo e chip de variação (um só KPI em vinho cheio), cartões de cliente com iniciais e chip de status, sidebar por seções (MAIN, BUSINESS...) com item ativo em pílula e badges. O fundo do reel é foto com vidro fosco: **isso não entra** (item 9 continua valendo).

**Só aplicar depois que o dono aprovar o protótipo.** Trocar a cor de marca do app inteiro é decisão dele: começar pela tela piloto (Início do dia / painel do gestor) e pelos tokens.

| # | Padrão do reel | Tradução para o TPKLOG | Prioridade |
|---|---|---|---|
| 14 | Paleta branco + vinho, claro e escuro | Tokens (somam ao 2b). Claro: `--bg #F6F1EF`, `--sf #FFFFFF`, `--sf2 #FBF7F6`, `--ln #EADFE2`, `--ink #1E1418`, `--mu #6B5860`, `--vi #7A1C3A`, `--vi2 #A3305A`, `--vis #F5E4EA`. Escuro: `--bg #141012`, `--sf #1E181B`, `--sf2 #251E21`, `--ln #352A2F`, `--ink #F4ECEE`, `--mu #B9A7AE`, `--vis #3A1E28`, texto de destaque `--vit #F0A9C0` (o vinho puro não tem contraste como texto no escuro). Os dois temas trocam por uma classe no `<html>`, sem duplicar CSS. O vinho entra no mesmo token `--acento` da Busca v3 (hoje lima `#D4FF3A`, aprovado 07/12): trocar lima por vinho é **decisão do dono**, não do terminal. | Alta |
| 15 | Vinho é marca, não status | **Vinho nunca indica problema.** Regra do dono (07/12): **nunca cartão tonal** (vermelho sobre vermelho claro, amarelo sobre amarelo claro). Status = chip neutro (fundo `--sf2`, borda `--ln`, texto `--ink`) com **bolinha** colorida e a palavra: no prazo `#1E6B45`, atrasada `#8A4B00`, ocorrência `#B3261E` (no escuro `#7FD3A4`, `#F5B661`, `#FF8A80`). Destaque é sempre cor sólida (vinho cheio com texto branco). Conferir que a bolinha vermelha não se confunde com o vinho da marca. |
| 16 | Card herói vinho com palavra em serifa itálica | Um por tela, só no Início do dia: resumo do dia em uma frase escrita a partir dos dados (rotas no horário, ocorrência aberta, o que o Pedroca sugeriu), 3 números grandes, anel de % entregue e 2 botões (Ver no mapa, Abrir ocorrência). A serifa itálica (Instrument Serif, Google Fonts, gratuita) só numa palavra do título; resto em Inter. Nada de serifa em tabela ou formulário. | Média |
| 17 | Números que contam e anel que se desenha | Ao abrir a tela, o número do herói conta de 0 até o valor e o anel se desenha, em no máximo 900 ms, com `requestAnimationFrame` e `font-variant-numeric: tabular-nums` (os dígitos não pulam). Só na primeira carga; atualização ao vivo troca o número sem animar. Com `prefers-reduced-motion`, mostra o valor final direto. | Média |
| 18 | Semana em faixa + agenda com barra de cor | Card ao lado do herói: dia grande em vinho, faixa seg a dom com hoje em pílula vinho e pontos nos dias com saída/prazo, e a lista do dia (lembrete 6:45 do bot, saídas com placa e motorista, conferência de canhotos, fechamento 20h). Barra de cor fina à esquerda do texto do item, não borda lateral no card inteiro. | Média |
| 19 | KPIs com um destaque e cartões por rota | Fileira de 4 KPIs brancos (ícone em círculo, chip de variação, número grande) com **um só** em vinho cheio, o mais importante do momento (ex.: receita do mês, número oficial do ERP). Abaixo, cartões por rota no lugar dos cartões de cliente: iniciais da rota, chip de status, carro e motorista, e uma faixa com NFs, kg e entregues. Filtro Todas / Interior / JF em botões segmentados. | Média |
| 20 | Pílulas, cantos e elevação ao passar o mouse | Botões e itens de menu em pílula (`border-radius: 999px`), altura mínima 44 px; cartões com raio 22 a 28 px e borda de 1 px em vez de sombra pesada; ao passar o mouse o cartão sobe 3 px em 180 ms (`transform`). Sidebar por seções em maiúsculas pequenas (PRINCIPAL, OPERAÇÃO, FINANCEIRO), ativo em pílula vinho, badge âmbar/vermelho só quando é pendência real. | Média |
| 21 | **Movimento das tags (o que o dono mais gostou, 10/12)** | Prioridade da seção. Medido quadro a quadro no reel: (a) **pílula que desliza**: o fundo do item ativo do menu é UM elemento só que escorrega até o item clicado (`transform: translateY`, 380 ms, `cubic-bezier(.3,1.25,.5,1)`, um leve passar do ponto e voltar), o texto troca de cor junto; o mesmo nos filtros segmentados (Todas / Interior / JF, 3 meses / 6 meses) com `translateX`. Nunca recriar o fundo em cada item: um só elemento posicionado pela posição do item ativo. (b) **tags que pulam no lugar**: chips de status e de variação entram com escala 0,6 → 1 e opacidade, 420 ms, mola leve, uma depois da outra (70 ms entre elas, começando ~220 ms depois do cartão). (c) **cartões em cascata**: ao trocar o filtro, os cartões entram de baixo (14 px), de desfocado (blur 4 px) para nítido, 450 ms, 70 ms entre um e outro. (d) **números que rolam**: cada dígito é uma coluna 0-9 que desliza até o valor (900 ms, 70 ms de atraso por dígito), estilo contador de carro; leitor de tela recebe o número inteiro (`aria-label`). Tudo só com `transform`/`opacity`/`filter`; nada anima em atualização ao vivo, só em clique e na primeira carga; com `prefers-reduced-motion` tudo vira troca direta. | Alta |
| 22 | Cor (secundário, 10/12) | O dono deixou propor cor, como foco secundário, e ficou com **3 possibilidades** para o token `--acento` (âmbar descartado em 10/12): lima `#D4FF3A` com texto `#0B0D10` sobre grafite (a atual, aprovada na Busca), vinho `#7A1C3A`/`#A3305A` e petróleo `#0E4A5A`/`#1A6B7E`, os dois últimos com texto branco no cheio (no escuro o texto de destaque clareia: `#F0A9C0`, `#8FD3E3`). O texto sobre o destaque vem de um token (`--on`), porque lima pede texto escuro e vinho/petróleo pedem branco. **Pedido do dono (10/12): cada operador escolhe a cor**, igual ao claro/escuro: 3 bolinhas ao lado do botão de tema; o clique troca uma classe no `<html>` (`ac-lima`, `ac-vinho`, `ac-petroleo`) e salva na preferência do usuário, no mesmo lugar onde o tema já é salvo, sem recarregar a página. Antes de ligar: procurar cor de destaque solta no código (busca por `#D4FF3A`, `lime`, `rgb(212`), passar tudo para `var(--acento)`/`var(--on)` e conferir as 3 cores nos 2 modos (6 prints). Padrão de quem nunca escolheu: lima. | Média |
| 23 | **Regra 60-30-10: a cor do operador só onde importa** (reel @falandocomdaniel Dgiuq90q6Sh, 11/12) | 60% = fundo e superfícies neutras (`--bg`, `--sf`, `--sf2`); 30% = tinta e botão principal preto (`--ink`, `--btn`); **10% = `--acento`**, e só em: pílula do item ativo (menu e filtros), **um** KPI herói por tela, caixa marcada, círculo de iniciais e foco do teclado. Tela de login é exceção aprovada (painel de marca). **O acento nunca codifica dado:** barras, gráficos e faixas de valor usam `--ink`/`--mu` em tons de cinza, e cor só para status (`--ok`, `--at`, `--oc`, com bolinha e palavra, item 15). Dois tons do acento lado a lado para significar coisas diferentes é proibido (não se distinguem). Achados nas referências do layout master (11/12): **Faturas**, barra "A receber por vencimento" pinta "a vencer em 7 dias" e "8 a 30 dias" com dois limas quase iguais → trocar por cinza escuro e cinza médio, manter marrom/vermelho das vencidas; **Motoristas**, barras "Entregas por semana" em lima → cinza (`--mu`), só a semana atual em `--ink`, vermelho continua para resultado negativo. Contraste medido (WCAG): texto `--on` sobre `--vi` passa nas 3 cores (lima 16,8:1, vinho 10,2:1, petróleo 9,8:1). **Falha** em elementos cheios contra o fundo: lima sobre branco 1,2:1 (barra de dado some no sol/projetor; por isso não usar em dado) e vinho/petróleo sobre a superfície escura 1,8:1 → no modo escuro, pílula/caixa marcada/círculo de iniciais em vinho ou petróleo usam `--vi2` com contorno 1 px `--vit`, ou o próprio `--vit` como fundo com texto `--ink` escuro; meta 3:1 para formas (WCAG 1.4.11). | Alta |

**Não adotar do reel:** foto de fundo com vidro fosco (item 9), animação de abertura com logo, React/Framer Motion/Tailwind e o código oferecido por comentário (terceiro, não auditado). App do motorista: só os itens 14 e 15 (cores e status), com os alvos de toque da `tpklog-ux-motion`.

**Como conferir o item 23:** print de cada aba nas 3 cores e 2 modos; a área em `--acento` fica abaixo de 10% da tela (fora o login), nenhum gráfico ou barra de dado usa `var(--acento)`/`var(--vi)` (busca no CSS e nos `style=` das telas), e as formas cheias no modo escuro chegam a 3:1 contra `--sf`.

**Como conferir o tema:** contraste AA de `--mu` sobre `--sf` e `--bg` nos dois temas; texto branco sobre o vinho do herói; ninguém confunde "Ocorrência" com o vinho da marca numa olhada (pedir ao dono); troca claro/escuro sem recarregar; contagem e anel desligados com reduzir movimento ativo.

## Item 24: login sem "cara de IA" (reel @jorgedaweb Dg1CcgPszkw, 13/12/2026)

O reel refaz, em 7 passos, a tela de login genérica que a IA entrega (abas Entrar/Criar conta, cartão branco, "Bem-vindo de volta 👋", e-mail + senha soltos, ícones sociais pequenos). O login do TPKLOG **já tem referência aprovada pixel a pixel** (`referencias/layout-master/login.html` e README, decisão de 11/12: cartão sobre fundo escuro `#0B0D10`, opção B). **A referência vence o reel.** Placar:

| Passo do reel | TPKLOG | Veredito |
|---|---|---|
| 1. Apagar as abas Entrar/Criar conta | Referência não tem abas; "Criar meu acesso" é um link embaixo | Já feito |
| 2. Google e Apple primeiro | Acesso é criado pelo master da empresa (e-mail/CPF + senha); Google já existe como secundário. Apple: escritório em Windows, ninguém usa Apple ID para trabalho | Não se aplica (não adicionar Apple, não subir o Google) |
| 3. E-mail vira botão | Operador entra todo dia com e-mail/CPF; esconder o formulário atrás de um botão custa 1 clique a mais. O atalho de 1 clique já existe: "Entrar como <último usuário>" | Conflita |
| 4. Tirar o texto e a caixa | Cartão e saudação fazem parte da referência aprovada em 11/12 | Conflita |
| 5. Arte de verdade e descer tudo | Desktop: já feito (painel com a rota curva). **Celular (≤767 px): pertinente**, ver 24a | Pertinente só no celular |
| 6. Privacidade e termos continuam | Rodapé não tem o link. TPKLOG guarda CPF, CNH e telefone de motorista (LGPD) e vai ser vendido a outras transportadoras (termos de uso) | Pertinente, ver 24b |
| 7. Etiqueta de último acesso | "Entrar como <último usuário> / último acesso neste computador" já existe. Falta só marcar o **método** | Pertinente pequeno, ver 24c |

**24a. Login no celular, polegar embaixo.** Só dentro do `@media (max-width: 767px)` (regra do celular de 07/12: um código só, desktop não muda 1 pixel). O painel da marca vira faixa de arte no topo (cerca de 30% da altura, a mesma rota curva com as 4 paradas e o ponto andando, sem a frase de 44 px e sem as tags); o cartão desce e ocupa a parte de baixo, sem borda lateral, com o botão **Entrar** e "Entrar como <último usuário>" na metade de baixo da tela (zona do polegar), alvos de 48 px no mínimo (`tpklog-ux-motion`). Tudo cabe em 390×700 sem rolar com o teclado fechado; com o teclado aberto, o campo em foco fica visível (`scrollIntoView` no foco, sem pular a página). Se o protótipo do celular de 07/12 já define o login, ele vence este item.

**24b. Link "Privacidade e termos".** No rodapé de 12 px, depois de "Versão NNNN": `Privacidade e termos`, abrindo uma página simples do próprio TPKLOG (mesmo visual, sem sistema de terceiros). **O Terminal não escreve o texto jurídico.** Sem texto aprovado pelo Marcelo (e, se ele quiser, pelo contador/advogado), o link não vai para produção. O Terminal só prepara o lugar e lista, em rascunho para o Marcelo, quais dados pessoais o TPKLOG guarda de fato (busca no código e nas coleções: CPF, CNH, telefone, foto de canhoto com GPS, localização do motorista) e onde ficam.

**24c. Etiqueta "Último usado" no método.** Ao entrar, guardar no `localStorage`, junto do último usuário que já é guardado, só o método (`senha` ou `google`); nunca senha, token ou e-mail completo além do que já é guardado hoje. Na próxima vez, se o método foi Google, o botão "Entrar com Google" ganha um chip `Último usado` (chip do layout master: 12px/600, raio 999px, padding 3px 10px, fundo `--sf2`, sem `--acento`, regra do item 23) e o "Entrar como <usuário>" chama o Google em vez de pedir senha. "Lembrar neste computador" desmarcado = não guardar nada. Ao sair pelo menu "Trocar de usuário", apagar os dois.

**Como conferir o item 24:** prints do login em 390×700 (claro e escuro), 1366×768 e 1920×1080; o desktop tem que bater pixel a pixel com `login.html` antes e depois (diferença zero fora do `@media`). Entrar pelo Google, sair, voltar: o chip aparece só no Google; entrar por senha: o chip some. `localStorage` não tem senha nem token. Link de privacidade ausente enquanto não houver texto aprovado.

**Não adotar do reel:** botão Apple, formulário escondido atrás de botão, tirar o cartão, ilustração de banco de imagem (a arte do TPKLOG é a rota, que já é da marca).

## Regras

- Cores e raios em CSS custom properties num único arquivo de tokens; nada de cor solta no meio do código.
- Animações seguem a `tpklog-ux-motion`: 150 a 300 ms, só `transform`/`opacity`, respeitar `prefers-reduced-motion`.
- Kanban e listas longas: paginação/virtualização da `tpklog-performance`; arrastar precisa de alternativa por botão/menu (teclado e toque).
- App do motorista: só os itens 4 e 5 (selo de status e cor + texto), adaptados a alvos de toque grandes.

- **Não fazer:** animação de abertura do app (ex.: "revelação circular"), que atrasa o uso; nem copiar o código-fonte que autores de reels oferecem por comentário (terceiros, não auditado, e o TPKLOG é JS sem build: o estilo sai com CSS puro).

## Como conferir

- Nenhuma cor, raio ou sombra literal fora do arquivo de tokens (busca por `#`, `rgb(`, `px` de raio/sombra nos CSS das telas).
- Layout sem rolagem horizontal em 360 px de largura.
- Rolagem do painel sem queda de FPS com CPU 4x lenta no DevTools (`backdrop-filter` é o primeiro suspeito).
- Contraste AA nos textos sobre cores de status.
- Item 13: contar `alert(`, `confirm(` e spinners nas telas; cada um é candidato a toast, modal próprio ou skeleton.
- Contadores do cabeçalho (10), dos atalhos (11) e dos badges da sidebar (6) batem entre si: vêm da mesma consulta.

## Saída esperada

1. Tabela com os itens (1 a 22, incluindo 2b) classificados (arquivo:linha quando "Já feito").
2. Para os "Pertinente": tela alvo, esforço P/M/G e um esboço (HTML/CSS) só da tela piloto (itens 2b + 10 + 2 + 1; 11 e 12 se couberem) para aprovação.
3. Não alterar código do app sem aprovação; aprovados entram no `PLANO-SKILLS.md`.
