---
name: tpklog-ui-visual
description: Padrão visual dos painéis web do TPKLOG (gestor/operação) inspirado em dashboards modernos - KPIs, kanban de cargas por etapa, cards de status, sidebar com badges, tokens e grid bento, detalhe em modal, documento com carimbo de status, tema branco + vinho (tokens claro/escuro, card herói, números que contam), acabamento V63 aprovado (6 cores com sub-cor, fundo desfocado, cartões de vidro, degradê, letra Geist, pílula que desliza, números caça-níquel), proporção calculada (raio e espaço saem da altura). Use ao criar ou redesenhar painéis, listas de cargas/viagens, telas de fatura/CT-e/comprovante. Não usar para o app do motorista sem adaptar às regras da tpklog-ux-motion.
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

## Item 31: Torre com "previsto × realizado do dia" e "em risco" num clique (reel @logistica.code DhLHnwLDrFI, 20/12/2026)

Origem: demonstração de uma "Torre de Controle" de armazém (dados fictícios, voz de IA, oferta de venda por Direct). Mostra 8 cartões de número do dia, a curva **expedição acumulada: planejado × realizado (hoje)** hora a hora, um clique que abre só a lista de **pedidos em risco / atrasados** ("2 vencem em 1 h · 2 atrasados"), **Modo TV**, claro/escuro e cores por operação.

**O que o TPKLOG já tem (não refazer):** Torre de Controle com carros, paradas e previsão por rota (`app.js`, régua "média dos intervalos entre as entregas de hoje × o que falta"); login **Telão** só-leitura que abre só a Torre e baixa só o que ela precisa (`papelTelao`, `TELAO_LOAD_SHARD_KEYS`, v2248) e o **modo telão** de letra grande do coletor (v1983/v2969); 6 cores × claro/escuro (itens 25 a 28); clique abre só o recorte clicado (item 29); cartões de KPI (itens 2, 10 e 12).

**O que é novo e vale (Pertinente, aba Torre e Telão):**

- **31a. Curva do dia "previsto × realizado" das entregas.** Um gráfico de linha na Torre (e no Telão), do início da operação até agora: **realizado** = paradas com desfecho de entrega, acumuladas por hora, pela hora gravada no evento (regra 18: derivado dos eventos, uma função só); **previsto** = a mesma frota, com a saída de cada carro e o **ritmo medido** que a Torre já usa (nunca uma meta digitada). Linha prevista tracejada, realizada cheia com a sub-cor (item 26), sem `--acento` no dado (item 23). Rótulo de cada linha escrito, e hora no eixo (regra 19). Carro sem saída ou sem ritmo medido fica **fora da previsão e contado** embaixo ("3 carros sem previsão"), nunca entra como zero (regras 10 e 24).
- **31b. Cartão "Em risco" que abre a lista.** Um número só: paradas que, pela previsão de 31a, chegam **depois** do horário que o cliente aceita (janela de recebimento do cadastro) ou carros parados há mais de X minutos fora de parada; legenda "N vencem na próxima hora · N já passaram". O clique abre **só essa lista** (item 29), com NF, cliente, carro, motorista e o motivo de estar em risco. Sem janela de recebimento cadastrada, a parada não está "em risco": está "sem janela" e é contada à parte.
- **31c. Telão com os dois.** O login Telão ganha 31a e 31b no topo, letra grande, sem nenhum campo e sem gravar nada (`PAPEIS_QUE_SO_OBSERVAM`), e continua lendo só os pedaços da Torre (não baixa NF inteira, regra 36). Atualiza com o pulso que a Torre já tem; nada anima quando o dado chega ao vivo (item 28).

**Não adotar do reel:** a barra lateral de WMS (recebimento, armazenagem, ocupação, inventário: o TPKLOG não é armazém de estoque), "acuracidade de inventário" e "ocupação do armazém" como KPI, o "simular operação ao vivo", e o código ou o pacote que o autor vende pelo Direct (terceiro, não auditado).

**Antes de codar, medir (regras 5 e 37):** quantas paradas de hoje têm hora de entrega gravada no evento; quantas rotas de hoje têm saída do carro e ritmo medido; quantos clientes têm janela de recebimento no cadastro. Se a janela não existir na maioria, 31b sai primeiro só com "carro parado" e "previsão passou do fim do expediente", e a falta da janela vai para o dono como pendência contada.

**Como conferir o item 31:** abrir a Torre num dia com rotas na rua (Playwright, login de teste, só leitura) e comparar: a soma do realizado no último ponto da curva = o total "entregue" dos cartões da Torre no mesmo minuto; o previsto no fim do dia = paradas programadas com previsão; os "sem previsão" somados batem com o total de paradas. Clicar em "Em risco" abre exatamente as N linhas do número. Abrir o Telão: nenhuma gravação no console (`[save] papel TELÃO: nada a gravar`) e nenhuma leitura de `invoices` inteiro na aba Rede.

## Item 32: revisão de "painel que a IA fez" (reel @jorgedaweb DhG-U0sSdcj, 20/12/2026)

O reel pega um painel financeiro gerado por IA (fundo azul neon, faixa "Bem-vindo de volta", espaços de 32 px num bloco e 8 px no outro, fileira de cartões repetindo números) e arruma em 10 passos, falados em 46 s. Para o TPKLOG, **quatro passos viram checklist de revisão de qualquer tela nova ou redesenhada** (antes do print para o dono). O resto é gosto do autor ou app de finanças pessoais.

| # | Passo do reel | Tradução para o TPKLOG | Veredito |
|---|---|---|---|
| 32a | "Por que aqui tem 32 px e ali 8? Deixa tudo igual" | Já é o item 30f (espaço em múltiplos de `--passo`). Entra no checklist: medir no DevTools o respiro de cada cartão da tela e a distância entre cartões; **dois valores diferentes para o mesmo papel = defeito**. | Já coberto, vira conferência |
| 32b | "Essa fileira inteira pode sumir: o saldo já aparece embaixo" | **Um número, um lugar por tela.** Se o mesmo valor (ex.: faturado do mês, NFs em rota) aparece no herói E numa fileira de KPI E no título do gráfico, fica no lugar onde ele é mais útil e sai dos outros. Faixa decorativa sem informação também sai. ⚠️ Não confundir com o item 10: a saudação do TPKLOG traz "o que precisa da sua atenção hoje" com contagens clicáveis, isso é ação e **fica**. | Pertinente |
| 32c | "Botões importantes pra cima; passar o mouse em Criar relatório já mostra o mês" | As 1 a 3 ações mais usadas da tela ficam no topo, à direita do título; as outras no menu ⋮ (item 13). Todo botão que gera algo (relatório, PDF, exportação, cobrança) diz **o recorte** antes do clique: no rótulo ou no `title` ("Gerar relatório · Novembro/26 · DANONE"), lido do filtro atual, a mesma régua do item 29 ao contrário. Botão que não sabe o recorte não afirma (regra 10 do app). | Pertinente |
| 32d | "Tira o azul neon, letras mais simples, uma cor de volta" | Já é o item 23 (60-30-10) + 27e (Geist). Checklist: nenhum brilho/neon (`text-shadow`/`box-shadow` colorido) fora do herói, nenhuma cor fora dos tokens. | Já coberto, vira conferência |
| — | Degradê laranja no herói | Já existe no 27c com a cor do operador. Laranja não vira regra. | Já feito |
| — | Tirar a barra lateral e pôr o menu em cima | Conflita com o item 6 e com a referência do layout master (sidebar com seções e badges). | Não adotar |
| — | Cartões empilhados com logos de banco | App de finanças pessoais. No máximo, mais adiante, a sigla/logo do banco (Sicoob, Caixa, Santander) na conciliação de extrato, só se o dono pedir. | Não adotar agora |
| — | "Mais detalhe no gráfico" | Eixo com valores e tooltip já estão nos itens 7 e 29. | Já coberto |

**Como conferir o item 32 (por tela, antes de mandar print ao dono):** (1) lista dos respiros medidos, todos múltiplos de `--passo` e iguais por papel; (2) lista dos números da tela com o lugar de cada um, nenhum repetido; (3) as ações do topo com o rótulo/`title` mostrando o recorte, conferido trocando o filtro (o texto muda junto); (4) busca por `text-shadow`, `box-shadow` com cor e hexadecimal solto no CSS da tela, zero fora dos tokens e do herói.

## Acabamento V63: efeitos, 6 cores, sub-cor e movimento (APROVADO pelo dono em 16/12/2026)

Origem: reel @falandocomdaniel Dg2k2MLJYRy (violeta, 60-30-10) + reel @code.xr Dgj0ZD8tVR9 (V63) revisto rodando a 30 quadros/s em câmera lenta. Protótipo aprovado: `referencias/acabamento-v63/prototipo-movimento-e-cores.html` (abrir no Chrome, clicar no menu, nos filtros e nas cores) e vídeo `prototipo-movimento-v3.mp4`. **O que o dono quer são os efeitos, não uma cor nova:** "não se apegue à cor, se apegue aos efeitos", "mudar de patamar". Cor chapada e barra listrada foram reprovadas ("desenho 2D de 1970").

**Este bloco vale acima dos itens 8, 9, 21 e 23 onde eles conflitarem** (só no painel web desktop; o app do motorista continua sem vidro e sem degradê pesado).

| # | O quê | Como (CSS puro, sem dependência nova) | Prioridade |
|---|---|---|---|
| 25 | **6 cores do operador + sub-cor de cada uma** | Cor (10%, `--vi` + texto `--on`) e sub-cor (30%, `--sub`: escura no claro / clara no escuro; texto sobre ela `--subt`): Lima `#D4FF3A`/`#0B0D10` → sub `#3F5200` / `#C8E86A`; Vinho `#7A1C3A`/`#FFF` → `#5E1530` / `#E7A1B8`; Petróleo `#0E4A5A`/`#FFF` → `#0A3A47` / `#8FD3E3`; **Violeta** `#846FEB`/`#0B0D10` → `#3C1765` / `#B9AAF7`; **Coral** `#E85D26`/`#0B0D10` → azul-noite `#1F3A5F` / `#9CC3F0` (azul, para não confundir com âmbar/vermelho de status). **Rosa** (volta a pedido do dono, 16/12; o vinho fica) `#FF5CA8`/`#0B0D10` (6,8:1) → sub amora `#5A1048` (11,7:1 no claro) / `#FFB3D6` (11,4:1 no escuro); classe `ac-rosa`. Tom intermediário de série 2: `--mid: color-mix(in srgb, var(--vi) 62%, var(--sub))`. Todas as sub-cores passam 7:1 no fundo. Seletor com as 6 bolinhas (bolinha da sub-cor no canto) onde hoje estão as 3. | Alta |
| 26 | **Sub-cor no lugar do preto** | Tudo que hoje é preto/cinza escuro de dado passa para a sub-cor: barras, gráficos, rosca, sparkline, barra de progresso, link de ação ("Montar rotas →"), botão principal e pílula do filtro segmentado. Barra empilhada: série 1 em `--sub`, série 2 em `--mid` (nunca listrado). Barras horizontais: degradê `--mid → --sub`. Vermelho/âmbar/verde **continuam só para status** (vencida, prejuízo, pior dia), de preferência como bolinha/etiqueta "pior dia" em cima da barra, não pintando a barra inteira. O que muda em cada uma das 9 telas: `referencias/acabamento-v63/PAGINA-POR-PAGINA-subcor.md`. | Alta |
| 27 | **Acabamento: fundo, vidro, degradê, brilho, letra** | (a) **Fundo**: camada `body::before` fixa com 4 manchas `radial-gradient` grandes (tons quentes bege + `--vi` + `--sub`) e `filter: blur(70px)`; no escuro as mesmas manchas bem escuras. (b) **Cartões de vidro**: fundo `linear-gradient(160deg, rgba(255,255,255,.62), rgba(255,255,255,.40))`, `backdrop-filter: blur(22px) saturate(1.5)`, borda 1px `rgba(255,255,255,.65)`, brilho de 1px no topo (`inset 0 1px 0 rgba(255,255,255,.7)`), sombra longa e suave; raio 24 a 26 px. Escuro: branco 9% → 4%, borda 10%. (c) **Herói**: degradê 135° da cor (clara no canto de cima à esquerda, escura embaixo à direita) + reflexo de luz diagonal (`linear-gradient(105deg, rgba(255,255,255,.16), transparent 38%)`) + sombra colorida; anel de progresso branco que se desenha; botões pílula branca + contorno. (d) **Barras e botões**: degradê vertical (mais claro em cima), brilho de 1px no topo e sombra colorida embaixo; raio 14 px. (e) **Letra**: Geist (Google Fonts, gratuita) 600 nos títulos com `letter-spacing: -.025em`, números `tabular-nums`; uma palavra por tela em Instrument Serif itálica. (f) Ícones em círculo tingido da cor nos KPIs; chip de alta em verde suave (`↑ 27% vs média`). Medir FPS: se `backdrop-filter` pesar no PC do escritório, cair para o mesmo degradê sem blur (fallback já previsto). | Alta |
| 28 | **Movimento medido de novo (corrige o item 21)** | (a) Pílula do menu: **um** elemento que desliza `translateY` em **~160 ms** `cubic-bezier(.2,.8,.2,1)`, sem passar do ponto (o item 21 dizia 380 ms com mola: errado). Mesmo efeito no filtro segmentado com `translateX` + `width`. (b) Troca de página: conteúdo velho desfoca e some (`opacity 0` + `blur(6px)`, **170 ms**); o novo entra em cascata, **70 ms** entre cartões, cada um **220 ms** de `blur(8px) translateY(8px) scale(.97)` para nítido. (c) Tags/chips pulam no lugar (`scale .6 → 1`, 380 ms, mola leve), 70 ms entre elas. (d) **Números caça-níquel**: cada dígito é uma coluna que gira várias voltas e para, um dígito depois do outro, da esquerda para a direita, 0,7 a 1,1 s; `aria-label` com o número inteiro. (e) Barras crescem de baixo (`scaleY`, 480 ms, leve passar do ponto), 80 ms entre elas; barras horizontais enchem da esquerda (520 ms); anel se desenha (900 ms). (f) Regras que não mudam: nada anima em atualização ao vivo (só em clique e na primeira carga da tela); a tela fica clicável na hora; `prefers-reduced-motion` = troca direta; só `transform`, `opacity` e `filter`. Medição completa: `referencias/acabamento-v63/MOVIMENTO-V63-medido-16DEZ.md`. | Alta |
| 29 | **Clique abre o recorte clicado** (dono, 17/12: "quero ver o que eu clicar") | Em todo gráfico, KPI e linha, o clique abre exatamente o pedaço clicado: mês, série, fornecedor, carro. O título do popup diz o recorte ("Frete por fornecedor · Novembro/26") e tem seletor para trocar (‹ mês ›, "Todos os meses"). Nunca abrir o total geral a partir do clique num pedaço (defeito achado no Painel financeiro: barra do mês abria todos os tempos). Conferir: inventário de todos os cliques de gráfico do app, um print por clique com o título certo. | Alta |

**Ordem de execução:** tokens (25) → fundo e vidro (27a, b) numa tela piloto (Busca / Operação de hoje) → herói, barras e letra (27c a f) → sub-cor nos gráficos da piloto (26) → movimento (28) → print e aprovação do dono → demais 8 telas na ordem do arquivo página por página.

**Como conferir 25 a 29:** prints da tela piloto nas 6 cores × 2 modos, lado a lado com os prints do protótipo (`v3-*.png`); nenhum preto de dado sobrando (busca por `var(--ink)` em barra, gráfico e rosca); contraste do texto sobre `--sub` e sobre `--vi` acima de 4,5:1; gravação de tela do clique no menu medida no DevTools (Performance): pílula ≤ 180 ms, cascata 70 ms, nada animando quando o dado chega ao vivo; rolagem sem queda de FPS com CPU 4x lenta.

## Item 30: proporção calculada, "bonito é conta" (reel @josecarlosamorim.ai Dg8KOA3Obme, 18/12/2026)

Origem: o autor mostra que o botão em pílula que o Claude costuma escrever (`padding: .5em 1em; border-radius: 999px`) parece certo, mas erra: o ícone fica fora do centro da ponta redonda e a curva "come" os cantos, então o texto parece a 12 px da borda em vez de 16. Um erro de 1,6 a 4 px por peça; com muitas peças na tela o olho sente que algo está errado sem saber o quê. A saída dele: **o raio sai da altura, o espaço sai do raio, e cada ponta calcula o que precisa.**

Medido no TPKLOG (código do GitHub, v3994, 18/12): **48 valores diferentes de `border-radius`** nos CSS, ~1.160 escritos à mão e só 48 por `var()`; mais **764** `border-radius` dentro do `app.js`/`index.html`; **197 combinações diferentes de `padding`** só no `styles.css`. Os tokens `--r-sm/--r/--r-lg/--r-pill` existem (styles.css ~6505), mas quase ninguém usa. É exatamente o "cada peça erra um pouquinho" do reel.

| # | Regra | Como fazer no TPKLOG (CSS puro, sem build) |
|---|---|---|
| 30a | **Altura é o token; o raio sai dela.** | Poucas alturas de controle em tokens (`--h-sm: 32px; --h: 40px; --h-lg: 44px`; motorista/PDA `--h-toque: 48px`). Pílula: `border-radius: calc(var(--h) / 2)`, **nunca `999px`** (com 999 não dá para fazer a conta das linhas abaixo). Corrige o item 20, que mandava `999px`. |
| 30b | **Ícone no centro da ponta redonda.** | O centro da curva fica a `r` da borda. Ícone de tamanho `--ic` na ponta: `padding-inline-start: calc((var(--h) - var(--ic)) / 2)`, o que dá o mesmo espaço em cima, embaixo e do lado (ex.: 40 px de altura, ícone 24 → 8 px em volta). |
| 30c | **Texto compensa a área que a curva come.** | Área comida por canto = `r² × (1 − π/4)`; espalhada pela altura dá uma faixa de `r × (1 − π/4) ≈ 0,215 × r`. Na ponta com texto: `padding-inline: calc(var(--pad-txt) + var(--h) / 2 * 0.2146)` (40 px → +4,3 px; o texto *parece* a 16 px). |
| 30d | **Cada ponta decide sozinha.** | Ícone na frente, atrás ou nenhum: a ponta com ícone usa 30b, a ponta com texto usa 30c. Classe `.com-icone-ini` / `.com-icone-fim` (não depender de `:has()` enquanto o navegador do PDA não for conferido). Assim o mesmo componente fica certo nas três formas. |
| 30e | **Raio de dentro = raio de fora − espaço entre eles.** | Peça dentro de cartão (barra, botão, chip, imagem): `border-radius: calc(var(--r-cartao) - var(--pad-cartao))`, mínimo 4 px. Cartão 24 com respiro 12 → peça de dentro 12, não os 14 fixos do item 27d. |
| 30f | **Espaço sai do raio, não de número solto.** | Respiro interno do cartão e distância entre peças em múltiplos de um passo só (`--passo: 4px`), escolhidos a partir do raio (cartão raio 24 → respiro 12 ou 16). Nada de `padding: 13px 17px`. |

**Como aplicar sem quebrar a operação:** não é varredura das ~1.900 ocorrências de uma vez. Entra junto com os tokens do item 25 e com a tela piloto do acabamento V63: primeiro os componentes base (botão pílula, chip/tag, filtro segmentado, cartão, campo), depois cada aba que o acabamento for espalhando passa a usar só esses componentes. Regra 4 do CLAUDE.md: ao trocar um componente, `grep` dos raios literais daquela tela.

**Como conferir o item 30:**
- Script de medição (só leitura): quantos valores distintos de `border-radius` e de `padding` existem antes e depois de cada aba (meta: só os tokens). Número entra no relatório da versão.
- No navegador, num botão com ícone: medir no DevTools a distância do ícone até o topo, base e borda; as três iguais (±0,5 px).
- Print em 200% dos botões pílula com ícone na frente, atrás e sem ícone, lado a lado com o antes.
- App do motorista e PDA: mesma conta com `--h-toque`; nenhum alvo de toque menor que 48 px.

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

1. Tabela com os itens (1 a 30, incluindo 2b) classificados (arquivo:linha quando "Já feito").
2. Para os "Pertinente": tela alvo, esforço P/M/G e um esboço (HTML/CSS) só da tela piloto (itens 2b + 10 + 2 + 1; 11 e 12 se couberem) para aprovação.
3. Não alterar código do app sem aprovação; aprovados entram no `PLANO-SKILLS.md`.

## Item 33: ícones no lugar de emoji e revisão dos "11 indícios" (reel @spheris.lab DhbV-uOzXJn, 27/12/2026)

O reel lista 11 sinais de tela feita por IA. Placar medido no main v4157:

| Indício | TPKLOG | Veredito |
|---|---|---|
| Emoji no lugar de ícone | cerca de 640 botões com emoji em `index.html` + `app.js` | Pertinente, ver 33a |
| Caixas cinzas enquanto carrega / conteúdo que pula | nenhum skeleton | Pertinente, já é o item 13 |
| Textos explicativos | cerca de 90 textos longos no `index.html` | Pertinente em tela nova ou redesenhada: título basta, explicação só onde a pessoa age |
| Login só com senha | segundo fator pronto em `functions/segundo-fator.js`, desligado por padrão | Decisão do dono, não ligar sozinho |
| Fonte genérica; botão em degradê | Inter e degradê aprovados pelo dono | Conflita, manter |
| Saudação | a do TPKLOG traz as pendências clicáveis (item 10) | Manter |
| Pontinhos separando tudo | usado em muitas linhas | Em tela nova, dar destaque ao dado que importa em vez de enfileirar com ponto |
| Botão sem a ação; badge "Novo" fixo; bolinhas piscando | casos isolados ou ausentes | Conferir na revisão da tela |

**33a. Ícones.** Em botão, menu, título e rótulo, usar ícone de linha em SVG no padrão do menu (`viewBox="0 0 24 24"`, `stroke="currentColor"`, sem preenchimento, traço 1,8, 16 px), um arquivo só de ícones reaproveitado em todas as telas, sem biblioteca externa. O ícone acompanha o texto, nunca o substitui. **Não trocar** emoji que vai em mensagem de WhatsApp, e-mail em texto puro ou `<option>` (não aceitam SVG), nem os de comentário de código. Antes de trocar, procurar teste ou código que compara o texto do botão com o emoji dentro.

**Situação (27/12):** o dono pediu para ver o antes e depois (tela Faturas). Codar no app só com o ok dele.

**Como conferir:** print antes e depois em claro e escuro; a altura dos botões não muda; a suíte passa.

