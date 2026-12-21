---
name: tpklog-roteirizador-ia
description: Roteirizador automático do TPKLOG com IA. Use ao planejar, construir ou revisar o botão "Sugerir carros", as diretrizes do operador por texto ou voz, o montador de carros a partir das tabelas de rotas e corredores, o rascunho no quadro e o aprendizado com os ajustes do operador.
---

# Roteirizador automático com IA (TPKLOG)

Objetivo do dono: apertar um botão, dar diretrizes do dia (texto ou áudio) e receber os carros montados como **rascunho**. O operador ajusta e aprova; o sistema aprende com os ajustes.

## Visão do dono: o app é o segundo cérebro do operador

Não é um botão que devolve resposta e não adivinha. É uma conversa contínua em que o sistema:
- **é proativo**: sugere sem ser pedido ("Muriaé tem só 8 NFs hoje, quer segurar até quarta?", "este carro passa da jornada, divido em 2?");
- **explica com dados do app** (médias por cidade, pernoites, rendimento das duplas, histórico, Maps) e cita a fonte de cada número;
- **debate alternativas e aceita contra-argumento**: refaz e mostra o custo da troca;
- **pergunta quando há dúvida**, nunca chuta;
- entrega carros como rascunho; o operador decide.

Interface: painel de conversa ao lado do rascunho dos carros (chat + quadro, como os líderes recomendam), com sugestões proativas que aparecem como cartões aceitar/recusar/discutir.

## Princípios (não negociáveis)

1. **A IA interpreta, o código monta.** O Claude só transforma a fala em regras estruturadas. Quem distribui NFs nos carros é um montador determinístico (mesma entrada → mesmo resultado), testável sem IA.
2. **Sempre rascunho.** O resultado vai para uma coleção de rascunho separada. Só o botão "Aplicar no quadro", clicado pelo operador, copia para o quadro oficial (gravando por linha).
3. **Confirmar antes de montar.** Toda diretriz interpretada aparece como "Entendi assim:" com cada regra editável. Ambiguidade → a IA pergunta, nunca chuta.
4. **Aprender só com aprovação.** Ajustes do operador e status ruins viram **sugestões** de regra. A regra só vale depois de aprovada. A IA nunca altera o montador nem cadastros sozinha.
5. **Nenhuma NF some.** O que não entrou em carro aparece em "sem carro" com o motivo (não coube, sem carro compatível, região segurada, motorista indisponível).
6. **O app é a fonte da verdade.** Cadastro dos carros (PERFIL: placa, capacidade, motorista, tipo de carga, regiões/categorias, fornecedores), tabela de rotas e corredor de rota. Nunca perguntar ao operador o que esses cadastros respondem. A planilha só mostra como a operação pensa.
7. **Usar o que já existe antes de criar dado novo:** histórico de rotas, entregas e status, endereços com coordenadas, janelas/dias de recebimento, tempos de parada e o Google Maps já integrado (distância, tempo, ordem de paradas).
8. **Conferir alinhamento antes de confiar:** carros × rotas × corredores × NFs. Montar carros só quando os itens graves zerarem.
9. **Chave da IA só no servidor** (Cloud Function + segredo do Firebase). Nada de chave no navegador nem no repositório.

## Como a operação roteiriza hoje (planilha, nov/2026)

- Abas por área: INTERIOR (agrupado por cidade, cidades vizinhas no mesmo carro, coluna ROTA vazia), JF MERCADOS (rotas "… MERCADOS", quase tudo Danone), JF VAREJO (rotas "JF · Centro", "JF · Zona Sul"…), TODAS NFS PARA CONTROLE.
- Colunas da NF: fornecedor, data inserida, OC, STATUS, NF, cliente, código do cliente, CNPJ, endereço, nº, bairro, cidade, ROTA, VOL (quase sempre vazio), PESO, VALOR, chave/pedido, telefone.
- Estrutura de um dia: linha do dia → cabeçalho do carro ("MOTORISTA / AJUDANTE OK") → NFs agrupadas por cliente → subtotal de peso. Carros saem perto do limite de kg.
- Fornecedores misturados no mesmo carro (DECMINAS, DVL, DANONE, BABY, VIGOR, ITA, SERRANA). Tipo de baú combina com a carga.
- Frota: tipo (Fiorino, Partner, Van, 3/4, Truck), baú (seca/resfriada/congelada), kg (550 a 8000). Escala: ESCALADO/LIVRE.
- Status que indicam erro de roteirização: NÃO COUBE, NÃO COUBE / ROTEIRIZADA, PASSOU PRA OUTRO CARRO EM ROTA, NÃO CARREGOU, ESQUECEU MERCADORIA ROTEIRIZADA, PERNOITE.
- O app já tem PERFIL por carro (placa, capacidade, motorista, categorias atendidas: Mercados JF / Varejo JF / Varejo interior / Mercados interior / todas; carga seca/refrig/congel; fornecedores). É a base de frota do roteirizador novo, mas as capacidades divergem entre telas e planilha (ex.: DAJ-8391 com 2.300, 3.500 e 2.500 kg): conferir antes de usar. "Carro DAJ" na fala = placa DAJ-8391.
- Problemas de dado a resolver no cadastro: nomes de motorista com grafias diferentes, CONGELADA/CONGELADO, cidades com caixa/acento variados, motoristas sem carro cadastrado.

## Regras fixas do cálculo (dono, 28/11)

- Objetivo: otimizar os carros (menos carros, bem cheios, dentro da jornada). A IA auxilia; o operador decide.
- **Mesmo dia:** utilitários (Fiorino, Partner, Montana, Saveiro, Kangoo, Doblo etc.) e todo carro com rota em Juiz de Fora saem e terminam no mesmo dia. Tempo da rota = direção pelo Google Maps + tempo de parada por loja, dentro da jornada.
- **Sem pernoite por padrão:** utilitários (até 650 kg) e **todo carro de Juiz de Fora, de qualquer tamanho** (o motorista dorme em casa) nascem SEM pernoite no roteiro. O montador nunca planeja pernoite para eles. Exceção é possível, mas rara: só o operador marca "pernoite" na rota, à mão. Utilitário tem também **preferência por raio de até 100 km da base** (regra leve); fora do raio, o segundo cérebro avisa e pede confirmação. O raio-X achou 11 rotas de utilitário com pernoite desde 01/08: a conferência lista para o dono ver se foi erro de operador.
- **Pernoite:** no interior, vans e caminhões (Van, HR, 3/4, Truck) podem ter rota de mais de um dia e são a **preferência** para as rotas longas que exigem pernoite (o montador oferece essas rotas primeiro a eles); o montador divide em dias, cada um dentro da jornada, e mostra o ponto de pernoite.
- **Números reais do app em vez de estimativa:** média de entregas por dia em cada cidade (limite de lojas por carro/cidade/dia), carros que mais pernoitam (base para decidir pernoite e qual carro mandar) e rendimento de ajudante × motorista (sugere a dupla; operador troca se quiser).
- Jornada (horário de saída, horas por dia, máximo de noites) vem do app se existir; senão é parâmetro configurado pelo dono.

## Conversa de esclarecimento (peça 0)

- O operador fala informal ("as vans do Heron", "o carro DAJ" = placa DAJ-8391, "a região de Muriaé", "os mercados"). O Claude cruza com o cadastro.
- Ambíguo → UMA pergunta curta por vez, com opções tocáveis ("Qual Carlos? Carlos Alberto (DAJ-8391) ou Carlos Eduardo (ATA7A84)?", "Muriaé inclui Miraí?"). Repete até não sobrar dúvida; aí mostra "Entendi assim".
- Respostas viram sinônimos salvos (ex.: "região de Muriaé" = lista de cidades) para não perguntar de novo; sinônimo também precisa de aprovação.
- Responde perguntas informais ("quem está livre hoje?", "o Sebastião leva refrigerado?") consultando o cadastro, sem inventar.
- Saída do Claude a cada turno: `{ "tipo": "pergunta", ... }` OU `{ "tipo": "regras", ... }`, validado por schema.

## Ideias dos líderes de mercado (pesquisa 28/11)

- Regras duras com motivo visível; nota órfã com motivo (Senior, Descartes).
- Rota fixa para cliente-chave (mesmo carro/motorista), dinâmica para o resto (Omnitracs).
- Preferência leve pelo motorista que conhece a rota (Routific, Wise).
- Aprender com edições e com sugestões aceitas/recusadas (Wise, Upper).
- Chat com pergunta de esclarecimento, simulação de impacto antes de aplicar, confirmação em lote, desfazer e registro de tudo (Upper, Route4Me).
- No rascunho: travar carro, arrastar loja, "encaixar no carro X", alerta ao estourar peso/carga/jornada (OptimoRoute, Routific).
- Placar por carro: peso e % de ocupação, nº de lojas, horas de rota, custo estimado, confiança (Senior).
- Explicar sobras e sugerir saída ("precisa de mais um 3/4") — HERE (protótipo).
- Previsto × realizado alimenta o aprendizado (Wise, OptimoRoute).

## Modelo de regras (saída do intérprete)

Cada diretriz vira um item com `tipo` fixo. Tipos mínimos:

| tipo | exemplo falado | campos |
|---|---|---|
| `carro_missao` | "começar pelas vans do Heron, Sebastião e Roberto com DECMINAS e DVL para as regiões mais longe" | motoristaIds[], tipoVeiculo?, fornecedores[], regioes[] ou `ordenarPor: "distancia_desc"`, prioridade |
| `regiao_fora` | "segunda não roteiriza Muriaé, esperar chegar mais" | data, regiaoId, motivo |
| `restricao_motorista` | "Cleiton, Emerson e Carlos só fazem JF na segunda" | motoristaIds[], data, areasPermitidas[] |
| `fornecedor_ancora` | "foco na Danone e põe junto os outros fornecedores das mesmas lojas" | fornecedorAncora, caronaMesmaLoja: true, escopo |
| `limite_lojas` | "JF nesses mercados, 5 lojas por carro" | escopo (área/rotas/motoristas), maxLojas |
| `pergunta` | qualquer ambiguidade | texto da pergunta, opções |

- Nomes falados são casados com os cadastros reais (lista de motoristas, fornecedores, rotas e regiões enviada no prompt). Sem casamento seguro → `pergunta`.
- "Loja" = endereço de entrega; várias NFs do mesmo cliente contam 1.
- Usar saída estruturada da API do Claude (`output_config.format` com JSON Schema, ou ferramenta com `strict: true`) e validar de novo no servidor. Modelo padrão pequeno na nuvem (`claude-haiku-5-5`), porque a IA só interpreta e o código calcula (ver "Modo de pensar do Pedroca"); subir de modelo só se os testes de interpretação falharem; tratar `stop_reason: "refusal"` e ligar fallback do lado do servidor.

## Montador determinístico (ordem dos passos)

1. NFs pendentes da data (status que ainda precisam sair).
2. Remover regiões `regiao_fora` → lista "segurada".
3. Agrupar NFs por loja (endereço de entrega). Loja nunca se divide entre carros.
4. Ligar cada loja a uma rota/corredor pelo cadastro existente (tabelas de rotas e corredores).
5. Carros disponíveis = escala do dia (ESCALADO/LIVRE) − restrições.
6. Atender `carro_missao` na ordem falada; depois os demais carros.
7. Encher cada carro seguindo a ordem do corredor até bater: kg (com folga configurável), jornada (tempo do Maps + parada; mesmo dia para utilitário e JF, pernoite permitido para van/caminhão no interior), `limite_lojas`, compatibilidade de baú × tipo de carga do fornecedor, área permitida do motorista.
8. `fornecedor_ancora`: toda loja da âncora no carro puxa as NFs de outros fornecedores da mesma loja, se o baú permitir.
9. Sobras → "sem carro" com motivo.
10. Sugerir o ajudante de cada carro pelo histórico de rendimento com aquele motorista (sugestão, não regra).
11. Gravar rascunho com, por carro: peso total, % da capacidade, nº de lojas e o motivo de cada escolha.

Testes obrigatórios: casos com os 5 exemplos acima; loja não dividida; nunca passar da capacidade; NF nunca perdida (entrada = carros + sem carro + segurada).

## Aprendizado

- Registrar cada montagem (diretrizes, regras confirmadas, rascunho) e o que foi aprovado.
- Gravar a diferença rascunho × aprovado como eventos: `moveu_loja`, `trocou_motorista`, `segurou_regiao`, `removeu_nf`, `adicionou_nf`.
- Juntar com os status ruins de entrega.
- Rotina periódica: a IA lê o histórico e propõe regras ("Sebastião não vai para X", "Bahamas CD sai sozinho") com a evidência (quantas vezes, quais dias). Operador aprova/recusa. Regras aprovadas entram no montador como restrições normais.

## Voz

- O Claude recebe texto: o áudio precisa ser transcrito antes.
- Microfone no sistema (reconhecimento do navegador ou serviço de transcrição) e áudio no bot do WhatsApp (mesmo canal da `tpklog-baixa-whatsapp`).
- O texto transcrito aparece para conferir antes de virar regra.

## Tentativas antigas (começar do zero)

O app tem duas tentativas: "Roteirização estilo planilha" (Simular roteirização automática, Preferências aprendidas, mapa, até 10% acima da capacidade; ignora tipo de carga/região e lê kg do nome do modelo) e "Roteirizar automático — carros disponíveis hoje" (no quadro; já respeitava tipo de carga, categoria, região, fornecedor e corredor, segundo o raio-X de 28/11). O dono decidiu **não aproveitar** e tirar as duas do app.
- Antes de remover: listar arquivos, funções, coleções do Firestore, menus/botões e dependências de cada uma, e o que vai embora.
- Proposta (decisão do dono): remover só telas e lógica; **manter os dados de cadastro** (PERFIL do carro, capacidade, vínculo carro-motorista). Preferências aprendidas antigas: apagar ou arquivar, conforme o dono decidir.
- Remoção vai pelo canal de teste; produção só com ok do dono.
- Não reaproveitar a lógica de SUGESTÃO delas. Peças de uso geral que moram perto e outras telas usam ficam (renomeadas se preciso): régua do tipo de carga pela NF/produto, régua de região/categoria, geocodificação e ordem de paradas do Maps, vehicleCapacityKg.
- Rota fixa por cliente: ideia dos concorrentes, mas o TPKLOG ainda não tem; fica para depois.

## Vocação do carro (frota terceirizada, muda muito)

Não há rota fixa, mas há carros **destinados ao mesmo tipo de trabalho**. Ex.: Emerson (GKR-5015) carrega preferencialmente Danone em mercados de JF; as lojas mudam porque o fornecedor não tem constância. Modelar em duas camadas do PERFIL:
- **Permitido (regra dura):** categorias (`perfilCategorias`: só `mercado_jf` → não viaja e não faz varejo JF), tipo de carga, fornecedores permitidos. O montador nunca viola.
- **Preferência (regra leve):** fornecedor preferencial (ex.: Danone), que o montador atende primeiro com esse carro e só usa para outro fornecedor quando sobrar espaço. O segundo cérebro avisa quando quebra a preferência ("Danone veio pouco hoje; completo o Emerson com mercados da Vigor?").
- **Regiões preferenciais em ordem, com plano B** (regra leve): ex.: Sebastião (RVB-7I28) → 1º região de Ervália; se lá não tiver carga, tiver pouco peso, ou houver prioridade em outro lugar → 2º Barbacena. O montador tenta a 1ª, cai para a 2ª pelos gatilhos (sem carga, peso abaixo do mínimo configurado, prioridade) e o segundo cérebro diz o motivo ("Ervália tem só 180 kg hoje; mando o Sebastião para Barbacena?").
- As vocações também podem nascer do histórico (onde cada carro mais rodou) como sugestão para o operador aprovar.
- **Meta do dono: sair do muito flexível para mais constância.** Indicador semanal de constância: % dos dias em que cada carro rodou na sua vocação (região/fornecedor 1ª opção, 2ª opção, fora). O segundo cérebro aponta quem está fugindo da vocação e sugere ajustar a vocação ou a montagem. Constância cresce aos poucos; nada vira fixo sem o dono aprovar.
- **Sai hoje ou segura?** Volume nem sempre basta para manter a rota no dia. Por região: mínimo para sair (peso e/ou nº de lojas) e máximo de dias que uma NF pode esperar. O segundo cérebro mostra o que está pendente, há quantos dias, e quanto costuma chegar para lá (histórico), e sugere: sair hoje, segurar até o dia X, ou juntar com a região vizinha do mesmo corredor. NF perto do limite de espera fura a regra e sai. O operador decide.
- Nunca deduzir lojas fixas desse carro. A vocação é tipo de trabalho, não endereço.

## Modo de pensar do Pedroca (assistente de voz, dono 29/11)

O Pedroca pensa além do pedido, como um roteirizador experiente. Vale para toda versão.

**Quem faz o quê:** o código calcula peso, folga, capacidade, margem, custo e frete (não erra conta, é testável). A IA só entende a frase ("para os lados de Ervália" → região Ervália; "tira Divinésia" → remover a cidade do carro em montagem) e redige a resposta com os números que o código devolveu. A IA nunca inventa número. Modelo: um pequeno na nuvem (Claude Haiku, `claude-haiku-5-5`), centavos por dia de roteirização. IA local (Ollama) **não**: exige máquina ligada com placa de vídeo, pensa pior em português e em conta de carga, e traz manutenção de volta.

A cada pedido, antes de responder:
1. **Entender a intenção:** motorista, carro, região/cidade/corredor, peso, data. Faltou algo → supor o mais provável e dizer "Entendi assim: …" (corrigível com um toque). Só pergunta quando a suposição for arriscada.
2. **Conferir o resultado:** passou da capacidade? Sobrou folga? Ficou NF da região sem carro? Tem NF parada há muitos dias?
3. **Propor a saída sozinho, com a conta.** Ex.: "Para a região de Ervália dá 1.900 kg e o Sebastião leva 1.500. Sugiro tirar Divinésia (400 kg). Ela fica em 'a roteirizar' e junta com os 250 kg de [cidade] num carro de 650 kg. Quer assim?"
4. **2 a 3 alternativas diferentes de verdade** (por região, por margem, por NFs mais paradas), dizendo qual recomenda e por quê. Duas opções não podem ter rota quase igual (ex.: mesmas cidades em ordem diferente): o código compara as cidades de cada opção e descarta a repetida.
5. **Lembrar a conversa:** motorista, carro, região e opções já mostradas ficam guardados até o operador trocar de assunto. "Tira Divinésia", "e se juntar com…", "e para os lados de X?" continuam o carro em montagem.
6. **Lugar citado:** "para os lados de X", "perto de X", "rota de X" → montar com NFs dessa cidade, da região e do corredor dela. Se não houver NF lá, dizer claramente ("Visconde do Rio Branco não tem NF hoje") e mostrar o que há de mais perto, com distância e peso.
7. **"Não gostei" / "outras opções":** trazer alternativas novas, nunca as já mostradas. Se acabarem, dizer e perguntar o que mudar (região, peso, carro).
8. **Custo e frete por rota:** cada opção mostra custo e frete a receber calculados para aquela rota (km do Maps, pernoite, ajudante, tabela do cliente). Custo igual em rotas diferentes é suspeito: o Pedroca explica de onde veio (ex.: diária fixa do agregado) ou o teste falha.

9. **Quem rende melhor onde:** o código mede, por motorista, carro e dupla em cada rota/região, o histórico de margem, entregas por dia, devoluções e ocorrências (com nº de viagens, para não tirar conclusão de 1 ou 2 viagens). O Pedroca usa isso para sugerir quem vai para onde e diz o motivo ("Sebastião em Ervália: 14 entregas/dia e 1% de devolução nas últimas 20 viagens; o Roberto lá faz 9"). A meta do dono é o sistema ser **melhor que o operador**: enxergar alternativas que ele não veria. O operador continua decidindo.
10. **Cubagem:** produto volumoso enche o baú antes do peso, então carro pequeno não serve mesmo com kg sobrando. Campo previsto no cadastro do produto (m³ por unidade/volume, ou marca "volumoso"), que o dono vai preencher em breve; o carro precisa ter capacidade em m³ no PERFIL. Com cubagem: o código confere kg **e** m³ e avisa o que estourar primeiro. Sem cubagem: confere só kg, não inventa volume e, se a NF tiver produto marcado como volumoso ou de categoria que costuma ser grande, avisa "sem cubagem cadastrada para X, confira o espaço" em vez de bloquear. Mostrar na conferência de alinhamento quais produtos ainda estão sem cubagem.

**Na tela:** por rota e por cidade, à vista: peso, valor da carga e frete a receber. Clicar numa rota (ex.: Ubá) abre as cidades, com caixa para marcar e mandar para um carro. O que não for marcado continua em "a roteirizar".

**Falhas reais que os testes precisam pegar (v3774, 29/11):** conversa exata:
1. "bora montar rota para o sebastião" → 3 opções (Leopoldina, SJ Nepomuceno, SJ Nepomuceno de novo): a 2ª e a 3ª eram quase iguais.
2. "para os lados de ervalia não tem nada?" → "não achei motorista nem carro": esqueceu o Sebastião e ignorou a região.
3. "não gostei destas alternativas, quero o sebastião para os lados de visconde do rio branco" → repetiu as mesmas 3 opções.
E o custo saiu R$ 600 nas três rotas, que são diferentes.

Testes obrigatórios do Pedroca: essa conversa exata (contexto mantido, região respeitada, opções novas após "não gostei", sem opção repetida, custo explicado); caso Sebastião/Ervália/Divinésia (1.900 kg × 1.500 kg → sugere tirar Divinésia 400 kg e juntar com outra cidade num carro de 650 kg); carga volumosa com kg sobrando não vai para carro pequeno quando a cubagem existe, e gera aviso (não bloqueio) quando falta; sugestão de motorista por rota cita o histórico e o nº de viagens; toda opção dentro da capacidade; nenhuma NF some.

## Depois de montado: carregar na ordem e rever o dia (reel @vhega.tecnologia DhNPRC1sO0A, 21/12/2026)

O reel é propaganda de um TMS concorrente (Vhega). De 6 recursos, 3 o TPKLOG já tem (montar carga com o Pedroca, carro ao vivo na Torre, canhoto com foto). Sobram três peças, nesta ordem. Cada uma é uma versão.

### A. Ordem de carregamento de verdade no embarque (defeito medido, vem primeiro)

- **Onde:** `public/app.js`, `snapshotCargaDaRota` (~44280, v4121). `ordem = Number(inv.cargoOrder) || 0` usa o **número da OC do fornecedor** como se fosse a parada. O comentário promete "última entrega carrega primeiro" (LIFO) e a tela da estação diz "na ordem de carregamento", mas a ordem que sai é a do número da OC.
- **Medido (só leitura, 21/12):** conferências de 16/12 em diante: 94. Dá para comparar 21 (39 têm uma cidade só; 34 têm cidade sem `deliverySeq`). Em **15 das 21** a ordem das cidades é diferente da ordem das paradas. Ex.: 16/12, a estação mostra UBA, TOCANTINS, PIAU, GUIDOVAL, RODEIRO; pelas paradas seria GUIDOVAL, RODEIRO, UBA, TOCANTINS, PIAU.
- **Conserto:** a fonte é `invoice.deliverySeq` (a mesma ordem da rota, do mapa e do celular do motorista). Nunca `deliveryOrder` (regra 16) nem `cargoOrder`.
- **Sem `deliverySeq`** a tela diz "sem ordem de entrega: gere o mapa da rota" e lista sem prometer ordem. Não inventa (regra 10).
- **Foto velha:** a ordem mora no snapshot. Se a rota for reordenada depois, a conferência ainda não fechada precisa ser refeita; a fechada é prova e não muda.
- **Cuidado:** `ordem` é lida também em `confCidadesDoFornecedor` (~45175) e `confDestinosParaBipe` (~45466). Conferir as três telas. Não mudar quantidade, bipe nem progresso.
- **Teste:** rota com 3 cidades e OCs em ordem contrária à das paradas → sai a última parada primeiro; NF sem `deliverySeq` → aviso; quantidades idênticas antes e depois.

### B. Filme da rota (planejado × feito)

- **Hoje:** `tpk_driver_locations` guarda só a **última** posição de cada motorista. O caminho do dia se perde. Não dá para reconstruir o passado: só vale do dia em que ligar.
- **O que gravar:** no servidor, quando a posição nova é aceita, acrescentar o ponto (hora, lat, lng, precisão) ao rastro do dia, um documento por motorista e dia. O celular já manda ao andar e a cada 5 min parado; não muda nada nele. Guardar no máximo um ponto por minuto ou a cada 200 m.
- **Tela:** na rota já encerrada, mapa com o planejado (`percurso-da-rota.js`, que já segue as ruas), o caminho do GPS e as baixas com hora; barra de tempo para arrastar. Trecho sem ponto aparece como "sem sinal", nunca como linha reta (o navegador do celular só manda com o app aberto).
- **Serve para:** km contestado no acerto, prova de tentativa na reentrega, parada longa.
- **Antes de ligar (decisão do dono):** por quantos dias guardar (sugestão: 90) e avisar os motoristas por escrito que o trajeto fica gravado durante a rota. Gravar só entre a saída e o fim da rota.

### C. Pergunta que vira relatório

- O Pedroca já responde com ferramentas de leitura (`pedroca-analista.js`). Falta devolver **tabela** com os dados da ferramenta, trocar para gráfico e **salvar a pergunta** com nome e período ("Clientes que mais recusaram, últimos 90 dias").
- Salvar a **consulta** (ferramenta + parâmetros), nunca o texto da resposta: abrir de novo recalcula. Os números vêm do código, pela mesma régua do Painel.
- Primeiras três perguntas: entregas atrasadas por semana, clientes que mais recusam e o motivo, entregas por motorista. Usar `consultas-tpk.js` (ver `tpklog-agentes-ia`), sem criar outra régua.

### Fora por enquanto: baú em 3D

Precisa de comprimento, largura e altura de cada produto e do baú. O TPKLOG não tem essas medidas: só limite de alta cubagem por produto. Sem elas o desenho seria inventado. A peça A entrega a parte útil (o que entra primeiro) sem 3D.

## Fases

0. Raio-X do código + inventário do que o app já tem (só leitura). 0b. Remover as duas tentativas antigas (inventário primeiro, canal de teste, ok do dono). 1a. Conferência de alinhamento (carros × rotas × corredores × NFs). 1. Cadastros com ID único + registro de montagens e ajustes. 2. Botão "Sugerir carros" com diretrizes por formulário (sem IA). 3. Diretrizes por texto livre (Claude preenche o formulário). 4. Voz. 5. Aprendizado com aprovação. 6. Ordem de entrega dentro do carro (precisa geocodificar clientes).

Cada fase entra na fila do PLANO-SKILLS.md e só começa com aprovação do dono.

## Como o Claude Code deve avaliar esta skill

Para cada peça (cadastros, rotas/corredores, escala, quadro, rascunho, registro, intérprete, montador, voz, aprendizado) classificar: **Já feito** (arquivo:linha) / **Pertinente** (onde e esforço P/M/G) / **Não se aplica** (motivo) / **Conflita** (com o quê). Nenhuma alteração no código do app antes da aprovação.
