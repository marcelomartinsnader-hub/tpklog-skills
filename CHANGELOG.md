# Changelog

## 2026-12-30 (reel @herykrogues Dhi_2YbP1dv, Fast Anything)
- `tpklog-performance` Fase 3: prova de que ficou mais rápido e continua igual (saída idêntica, várias medições, memória). A ferramenta não entra.

## 2026-12-30 (reel @zeusporai DhihqnaAEdB, 9 regras para o app parecer rápido)
- `tpklog-ux-motion` Parte 5: as 9 regras conferidas no app. A maioria já existe ou só vale com as regras 6, 10 e 27. Achado: campo de dinheiro sem a máscara lê `150.50` como 15.050.

## 2026-12-30 (reel @douglasbonanza.digital DhiY5hQRHiC, "iceberg do Claude Code", 30 termos)
- `tpklog-harness-ia` 2b: dividir o `CLAUDE.md` do app (506 linhas) por pasta com `.claude/rules/` e tirar a regra antiga de publicação. Os outros termos já são usados, já foram avaliados ou não se aplicam. A "biblioteca de skills" por direct não foi pedida (regra de skill de terceiro).

## 2026-12-28 (reel @alexandrebroggio DhbKZsDBMr_, MCP do WhatsApp Business)
- `tpklog-kit-ia`: o MCP oficial da Meta não entra no app nem no Claude Code do TPKLOG; se o dono conectar no Claude dele, só consulta. Lista do que nunca usar (webhook, número, modelos, envio).

## 2026-12-27 (reel @spheris.lab DhbV-uOzXJn, 11 indícios de sistema feito por IA)
- `tpklog-ui-visual`: item 33, ícones de linha no lugar de emoji (33a) e placar dos 11 indícios. O dono aprovou o antes e depois; aplicado no app pela fonte de ícones (sem mexer nos textos). Conflitam com o aprovado e ficam como estão: fonte Inter e botão em degradê.

## 2026-12-24 (reel @igao.ia DhTJvoPsgDM, find-skills)
- `tpklog-kit-ia`: `find-skills` não é instalada. Entra a regra para skill de terceiro (nada pelo skills.sh, que está sob ataque desde dezembro/2026) e o que fazer se algo de lá já foi instalado.

## 2026-12-23 (reel @igao.ia DhRMM2XuT9v, 20 plugins do Google)
- `tpklog-kit-ia`: nenhum plugin instalado. Entra só o roteiro de 7 perguntas para conferir `firestore.rules` e `storage.rules`, adaptado da skill oficial do Firebase.

## 2026-12-22 (propaganda @wksistemas DdrIez4ApbA, ERP WK Radar)
- Nova skill `tpklog-hiperautomacao`: método para estudar um concorrente só por fonte aberta e a fila de 5 automações do financeiro conferida contra o código. O TPKLOG já faz extrato do Sicoob, baixa dos dois lados e nota virando conta; falta cobrar vencidos, extrato da Caixa, pagamento preparado com PIN, perguntas do financeiro no WhatsApp e aviso de exceção. Fora: boleto, montador de fluxos, bloqueio automático de cliente.

## 2026-12-20 (reel @jorgedaweb DhG-U0sSdcj, painel "que a IA fez")
- `tpklog-ui-visual`: item 32, checklist de revisão de tela antes do print ao dono. Novo: 32b um número, um lugar por tela (sai a fileira de KPI que repete o herói; a saudação com pendências clicáveis do item 10 fica); 32c ações principais no topo e todo botão que gera algo diz o recorte antes do clique ("Gerar relatório · Novembro/26"). Viram conferência do que já existia: 32a espaços iguais (item 30f) e 32d sem neon, cor só por token (itens 23 e 27e). Fora: menu em cima no lugar da sidebar, degradê laranja como regra, logos de cartão.

## 2026-12-20 (reel @logistica.code DhLHnwLDrFI, Torre de Controle de armazém)
- `tpklog-ui-visual` item 31: na Torre e no Telão, curva do dia "previsto × realizado" das entregas (previsto pelo ritmo medido, nunca meta digitada) e cartão "Em risco" que abre só a lista. O resto do reel (Modo TV, claro/escuro, cores, KPIs) o TPKLOG já tem; a barra de WMS não se aplica.

## 2026-12-19 (reel @funcional_empresarial DhGoXLkTBDC, crédito presumido do autônomo)
- Nova skill `tpklog-credito-presumido-tac`: Portaria Conjunta MF/CGIBS 16/2026 fixou para 2027 CBS 4,48 % e IBS 0,054 % de crédito presumido no frete pago a TAC pessoa física não contribuinte ou MEI. Fase 1 só mede (donos por enquadramento, frete pago em 2026, crédito simulado) e leva 6 perguntas ao contador; fase 2 cria o enquadramento no cadastro de proprietário, a função única da fórmula, colunas custo bruto/crédito/líquido no acerto e o relatório mensal ao contador. Sem prova (enquadramento, documento, baixa no extrato) não há crédito.

## 2026-12-18 (reel @josecarlosamorim.ai Dg8KOA3Obme, "bonito é conta")
- `tpklog-ui-visual` item 30: proporção calculada. Altura vira token e o raio sai dela (`altura/2`, nunca `999px`, corrige o item 20); ícone no centro da ponta redonda (`(altura − ícone)/2`); texto compensa a área que a curva come (`+ 0,215 × raio`); cada ponta calcula o que precisa; raio de dentro = raio de fora − espaço. Medido na v3994: 48 raios diferentes e 197 combinações de padding. Aplica junto com os tokens e a tela piloto do acabamento V63, nunca numa varredura só.

## 2026-12-18 (reel @augdayrell DhBhTwaBWTM, Nubank para IAs)
- Nova skill `tpklog-agentes-ia`: ligar o `consultas-tpk.js` (já existe, só leitura) a um servidor MCP no desenho do Nubank: escopo pela raiz do CNPJ no servidor, ação só como rascunho aprovado com PIN, painel de acessos com revogar, toda chamada em `tpk_auditoria`. Integração bancária (Sicoob/Santander por API) não muda.

## 2026-12-17 (pedido do dono: "quero ver o que eu clicar")
- `tpklog-ui-visual` item 29: todo clique em gráfico, KPI ou linha abre exatamente o recorte clicado (mês, série, fornecedor, carro), com o recorte no título do popup. Veio do defeito do Painel financeiro (barra do mês abria o total de todos os tempos).

## 2026-12-17 (pedido do dono: o rosa volta)
- `tpklog-ui-visual` item 25: 6ª cor do operador, **rosa** `#FF5CA8` (texto escuro), sub-cor amora `#5A1048` no claro e `#FFB3D6` no escuro. O vinho continua. Seletor com 6 bolinhas; conferir 6 cores × 2 modos.

## 2026-12-16 (reels @falandocomdaniel Dg2k2MLJYRy e @code.xr Dgj0ZD8tVR9, acabamento V63 APROVADO)
- `tpklog-ui-visual`: itens 25 a 28, aprovados pelo dono ("bora mudar de patamar"). 25: 5 cores do operador (lima, vinho, petróleo + violeta e coral) com sub-cor cada. 26: sub-cor no lugar do preto em barras, gráficos, rosca, links e botão principal; status continua vermelho/âmbar/verde. 27: acabamento do V63 (fundo desfocado quente, cartões de vidro, herói em degradê com reflexo, barras com brilho, letra Geist + uma palavra em serifa itálica). 28: movimento medido de novo a 30 quadros/s; corrige o item 21 (pílula ~160 ms sem mola; troca de página 170 ms + cascata 70 ms; números caça-níquel; barras crescendo). Valem acima dos itens 8, 9, 21 e 23 no painel desktop. Protótipo, vídeo, prints e página por página em `referencias/acabamento-v63/`.

## 2026-12-13 (reel @ricaaferreira Dg4qlprP92p, "9 repositórios de IA em alta")
- `tpklog-kit-ia`: nova seção com veredito dos 9. Só o Claude-BugHunter entra, e sem instalar: 5 skills (idor, llm-ai, race-condition, business-logic, triage-validation) viram lista de ataques do piloto Strix, com foco em empresa A × B, injeção no Pedroca/bot, numeração de CT-e/NF em paralelo e acerto do motorista. ARTEX, CLI-Anything e MiniMind descartados; T3 Code e Superpowers já cobertos; webapp-testing (Anthropic Skills) opcional; last30days e Lemo-Opuscar só fora do app.

## 2026-12-13 (reel @jorgedaweb Dg1CcgPszkw, login "sem cara de IA")
- `tpklog-ui-visual`: item 24, placar dos 7 passos do reel contra o login aprovado do layout master (a referência vence). Já feito: sem abas, arte da marca no desktop, "Entrar como <último usuário>". Conflita/fora: Google e Apple primeiro, e-mail escondido atrás de botão, tirar o cartão. Pertinente: 24a login no celular com arte em cima e botões na zona do polegar (só no @media ≤767 px); 24b link "Privacidade e termos" no rodapé, só com texto aprovado pelo Marcelo; 24c chip "Último usado" no método de entrada (senha ou Google).

## 2026-12-12 (reels @pedrozanatta1 Dgn4ThJgSBx e @jorgedaweb Dg06bz9Mhxk, animações "pelo nome")
- `tpklog-ux-motion`: nova Parte 4 com veredito de cada nome. Regra principal: o que o operador usa dezenas de vezes por dia (menu do botão direito, dropdowns, combos, filtros) abre na hora, sem animação. Entram: botão que afunda ao clicar, hover em até 120 ms, ícone que vira ✓ ao copiar/salvar, véu escuro atrás de modal. Conferir: cabeçalho da planilha fixo, dropdown com teclado, voltar ao topo só em lista longa. Fora: botão magnético, luz no cursor, cartão que inclina, cursor próprio, scroll reveal, efeito elástico.

## 2026-12-11 (reel @claudia.explica.ia DgnMVxMtLFo, "5 efeitos de site caro")
- `tpklog-ux-motion`: nova Parte 3. Dos 5 efeitos, só a **view transition** entra (troca de aba do layout master e linha → detalhe de NF/carro/motorista, até 250 ms, API nativa, nunca em atualização ao vivo, fallback seco). Smooth scroll com inércia, texto por máscara, foto viva e scrollytelling ficam fora do app (sequestram a rolagem ou atrasam a leitura); os dois últimos guardados para uma futura página de venda.

## 2026-12-11 (reel @falandocomdaniel Dgiuq90q6Sh, paleta 60-30-10)
- `tpklog-ui-visual` item 23: regra 60-30-10 aplicada ao layout master. Acento do operador só na pílula ativa, um KPI herói, caixa marcada, iniciais e foco; nunca em gráfico ou barra de dado (achados em Faturas e Motoristas). Contraste medido das 3 cores: texto sobre o acento passa; formas vinho/petróleo no escuro (1,8:1) e lima sobre branco (1,2:1) falham, com correção. As 3 paletas do reel (advocacia, glamping, hamburgueria) não se aplicam.

## 2026-12-10 (cores)
- `tpklog-ui-visual` item 22: âmbar descartado pelo dono; ficam 3 possibilidades para o `--acento` (lima atual, vinho, petróleo), com token `--on` para o texto sobre o destaque. Cada operador escolhe a cor (3 bolinhas ao lado do claro/escuro), salva na preferência dele.

## 2026-12-10 (retorno do dono sobre o reel Dashboard V63)
- `tpklog-ui-visual`: item 21, movimento das tags (o que ele mais gostou): pílula única que desliza no menu e nos filtros, chips que pulam no lugar em cascata, cartões que entram desfocados → nítidos, dígitos que rolam; tempos e curvas medidos no reel. Item 22: três opções de cor para o `--acento` (vinho, petróleo, âmbar), foco secundário. Protótipo clicável no mesmo link.
- `tpklog-ux-motion`: pílula que desliza e tags que pulam.

## 2026-12-10 (reel @code.xr Dgj0ZD8tVR9, "Dashboard V63")
- `tpklog-ui-visual`: seção "Tema vinho" (itens 14 a 20): tokens branco + vinho em claro e escuro, vinho só como marca (status com cores próprias e texto), card herói com palavra em serifa itálica, números que contam e anel que se desenha (até 900 ms, respeita reduzir movimento), semana em faixa + agenda, KPIs com um destaque, cartões por rota, pílulas e cantos redondos. Vidro fosco e foto de fundo continuam fora. Protótipo: https://claude.ai/artifact/VLpeE6i9pX3W7vrXgda8JV (aguarda aprovação do dono).
- `tpklog-ux-motion`: número que conta / anel que se desenha na Parte 2.

## 2026-12-06 (reel @classaction.ia DgnHLZMoyOM, plugin ECC "Everything Claude Code")
- `tpklog-engenharia-real`: nova Parte A2, antes da primeira edição de cada arquivo listar quem usa o que vai mudar (arquivo:linha) e copiar o pedido do Marcelo; se houver uso não coberto, avisar antes. Ideia do hook "fact-forcing gate" do ECC, como regra e não como plugin. O plugin em si foi reprovado (motivo na skill e no estudo).

## 2026-12-05 (reel @inema.tds DfVYQGcBP3R, 10 repositórios do GitHub)
- Nova skill `tpklog-engenharia-real`, do `mattpocock/skills` e da ideia do `worktrunk`: (A) diagnóstico com prova, circuito que fica vermelho no sintoma antes de qualquer teoria, 3 a 5 hipóteses, logs `[DEBUG-xxxx]`, teste de regressão e causa no commit, para cumprir "só solução definitiva"; (B) `GLOSSARY.md` com os termos do negócio e notas curtas das decisões do dono; (C) proposta de git worktree para o Terminal 2 também editar, só com ok do dono; (D) melhorias no fim da sessão. Outros 8 repositórios descartados (motivo na skill).

## 2026-12-02 (reels @douglasmaccord DgZ_RUVxPbc e @claudia.explica.ia DgaRzPIRCFd)
- Nova skill `tpklog-superficie-exposta`: checklist de servidor exposto (portas, SSH, UFW, `.env`, Docker) traduzido para Firebase/Cloud Run: quem chama cada serviço sem login, chaves de conta de serviço, arquivos públicos no Hosting, regras do Firestore/Storage por empresa, buckets e webhook, subdomínios no crt.sh, portas abertas no PC do escritório. Só leitura.
- `tpklog-ui-visual`: item 13, vocabulário de componentes (toast, skeleton, breadcrumb, accordion, menu kebab) e troca de `alert()`/spinner.

## 2026-11-29 (reel @igao.ia DekOoMJt1dq, "5 plugins para o Claude Code")
- `tpklog-kit-ia`: nova seção com veredito dos 5. Strix (teste de invasão por IA) entra como piloto prioritário, focado no risco de SaaS multiempresa: empresa A ver dados da empresa B; só no emulador ou projeto de teste, nunca produção, e com testes fixos das regras do Firestore. agent-skills só para copiar ideias; Context7 e grafo do código já cobertos; 21st.dev descartado (React, o TPKLOG é JS puro).

## 2026-11-29 (modo de pensar do Pedroca)
- `tpklog-roteirizador-ia`: nova seção "Modo de pensar do Pedroca": entender a intenção (supor e dizer "Entendi assim"), conferir sobra e estouro, propor a saída com a conta, 2 a 3 alternativas diferentes de verdade com uma recomendada, lembrar a conversa, entender lugar citado, "não gostei" traz opções novas, custo por rota explicado; tela por rota/cidade com peso, valor e frete e caixa para mandar cidades a um carro; falhas reais da v3774 e caso Sebastião/Ervália/Divinésia como testes obrigatórios. Rendimento histórico por motorista/carro/dupla em cada rota (margem, entregas por dia, devoluções, ocorrências) para sugerir quem vai para onde; cubagem do produto como campo previsto (com cubagem confere kg e m³; sem ela, só aviso). Arquitetura: o código calcula, a IA só interpreta; modelo pequeno na nuvem (Claude Haiku), sem IA local (Ollama).

## 2026-11-28 (raio-X do roteirizador)
- `tpklog-roteirizador-ia`: corrigido o texto das tentativas antigas (a do quadro já respeitava carga e região) e o "não reaproveitar" vale só para a lógica de sugestão; rota fixa adiada; nova seção "vocação do carro" (permitido = regra dura, fornecedor preferencial e regiões preferenciais em ordem com plano B = regra leve); indicador de constância por carro; decisão "sai hoje ou segura" por região; utilitário e todo carro de JF nascem sem pernoite (só o operador marca) e utilitário prefere raio de 100 km.

## 2026-11-28 (roteirizador: começar do zero, pesquisa e regras do dono)
- `tpklog-roteirizador-ia`: visão "segundo cérebro" (proativo, explica com dados, debate com o operador); o app é a fonte da verdade (cadastro de carros, tabela de rotas, corredor); inventário do que já existe (inclui Google Maps); conferência de alinhamento (fase 1a); conversa de esclarecimento informal → regras; regras fixas de jornada (utilitário e JF no mesmo dia, pernoite para van/caminhão no interior); médias reais do app (entregas por cidade, pernoite, rendimento ajudante × motorista); ideias da pesquisa de roteirizadores líderes.
- `tpklog-roteirizador-ia`: nova fase 0b para tirar do app as duas tentativas antigas de roteirização automática (inventário antes, canal de teste, produção só com ok do dono), mantendo os dados de cadastro do PERFIL do carro; registro de que o app já tem perfil por carro e das divergências de capacidade.

## 2026-11-28 (pedido do dono: roteirizador automático)
- Nova skill `tpklog-roteirizador-ia`: a IA interpreta as diretrizes do dia (texto ou áudio) em regras estruturadas que o operador confirma; um montador determinístico usa as tabelas de rotas e corredores, frota e escala para montar os carros como rascunho; o operador aprova; ajustes viram sugestões de regra. Base: estudo da planilha de roteirização atual. Fases 0 a 6.

## 2026-11-25 (reel @code.xr DfeTS2Jzcgx, "Glassy Dashboard V24")
- `tpklog-ui-visual`: novos itens 10 (cabeçalho "o que precisa de você hoje" com pendências clicáveis), 11 (ações rápidas com contador) e 12 (card do dia: anel de entregas concluídas + agenda de coletas/entregas); item 7 ganha seletor de período. Vidro fosco e fundo pêssego do reel continuam fora (itens 8 e 9).

## 2026-11-25 (post @laeltecnologia DgDtJi-AK0c)
- Nova skill `tpklog-baixa-whatsapp`: baixa de canhoto por foto no WhatsApp como canal extra ao app, usando a mesma função de baixa. Cascata de identificação configurável por cliente (QR próprio do TPKLOG, código de barras da chave, OCR, pontuação por contexto, escolha do motorista, fila no painel), fase 1 sem auto-aprovar, trilha de auditoria e travas de custo do Google.

## 2026-11-25 (reels de dashboard: @_code_and_chill_ DejdH-cvBKB, @code.xr DfcQ2TrTbGV e DgC6ruhT2NZ)
- Nova skill `tpklog-ui-visual`: padrão visual dos painéis web do gestor (tokens CSS, grid bento, KPIs, quadro de cargas por etapa, modal de detalhe, selo de status em documento, sidebar com badges). Vidro fosco e degradê pastel ficam fora das telas operacionais e do app do motorista. Começa por uma tela piloto.

## 2026-11-23 (aprendizado validado no TPKLOG · v3620)
- `tpklog-padrao-base`: 1º aprendizado validado — prazo em toda chamada de rede em uma peça só (front) + prazo por fetch no backend, com o prazo do cliente sempre maior que o do servidor nas operações fiscais; teste que varre o backend. Item 1 da avaliação de 23/11, aprovado pelo dono e publicado.
- Avaliação completa das skills contra o TPKLOG real (arquivo:linha, 4 classificações) feita no projeto; as skills instaladas lá foram adaptadas à stack (JS puro + Firebase).

## 2026-11-23 (reel @matheusgomes DgBXEBeMEu7, transcrito)
- Nova skill `tpklog-autopilot`: comando `/autopilot` com fluxo padronizado de 10 etapas; merge na main com aprovação por padrão.
- `tpklog-harness-ia` aponta para o `/autopilot`.

## 2026-11-23 (reels @matheusgomes e @othyagoromeiro)
- `tpklog-harness-ia`: motivo do teto de 350 linhas, ordem dos 3 prompts (setup, portões, quebra por responsabilidade) e trava no commit/push como opção a aprovar.
- Reel @othyagoromeiro (31 pedidos de velocidade) conferido item a item: a `tpklog-performance` v2 já cobre os 31, sem mudança.

## 2026-11-23
- Criado o repositório com `tpklog-performance` (v2), `tpklog-ux-motion` e `tpklog-kit-ia`.
- Criada a skill mestra `tpklog-padrao-base`, que consolida as três e recebe os aprendizados validados.
- Nova skill `tpklog-harness-ia` (método do vibe-coding-toolkit de @matheusgomes) e `tpklog-kit-ia` com os candidatos extras do toolkit (Context7, RTK, Ponytail, Caveman, Graphify, agent-browser).
