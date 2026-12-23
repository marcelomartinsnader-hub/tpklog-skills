---
name: tpklog-hiperautomacao
description: Estudar um sistema concorrente pelo que ele publica (sem copiar código nem entrar em área fechada) e trazer a automação útil para o TPKLOG, com a fila de automações do financeiro já conferida contra o código. Usar quando o dono mandar propaganda ou link de outro sistema e pedir "engenharia reversa", ou ao mexer em cobrança de vencidos, extrato, pagamento pelo banco e perguntas do financeiro no WhatsApp.
---

# Hiperautomação: estudar o concorrente e trazer o que falta

Origem: propaganda do ERP **WK Radar** (@wksistemas, DdrIez4ApbA), estudada em 22/12/2026. Pedido do dono: *"qual skill chamar pra
fazer a engenharia reversa desse sistema e a gente ter a hiper automação?"*. Esta skill faz o estudo e a fila; quem constrói é a
`tpklog-autopilot`.

## Parte 1. Como estudar outro sistema

1. **Só fonte aberta:** página do produto, tabela comparativa, blog, vídeo com transcrição, notícia. Página que recusa leitura automática
   (robots) fica de fora, e o relatório diz isso.
2. **Parar na porta:** cadastro, formulário, conta, teste grátis com login ou aceite de termos é decisão do dono. Nunca usar dado da TPK.
3. **Estudar o que faz, nunca copiar** código, texto, marca ou desenho de tela.
4. **Desmontar cada automação em 4 respostas:** o que entra, o que decide sozinho, o que sai, onde pede gente.
5. **Separar propaganda de fato.** Se o anúncio promete e a tabela do produto não mostra, escrever as duas coisas.
6. **Conferir contra o código, com arquivo e função**, em quatro baldes: já temos, temos em parte, falta, não serve.
7. **Ordenar por ganho para a TPK** (dinheiro parado, horas, erro evitado), não pelo que é bonito no concorrente.

## Parte 2. O que o TPKLOG já tem (conferido no main em 22/12/2026; conferir de novo)

| Automação | Onde |
|---|---|
| Extrato do Sicoob entra sozinho, 7h e 19h, duas empresas | `functions/sicoob-agendado.js` |
| Baixa do que entrou, 7h30 e 19h30, só o inequívoco; o resto vira fila | `functions/esteira-recebimento.js` |
| Nota contra nós vira conta a pagar com as parcelas, 6h e 18h | `functions/nfe-distribuicao.js` |
| Baixa do que saiu, por identidade e valor exato | `baixasNoServidor` em `nfe-distribuicao.js` |
| "Todo pagamento para este CNPJ é isto" | aba Conciliar, `erpVinculosPagador` |
| Contas que vencem hoje, no WhatsApp e no e-mail | `functions/aviso-contas-fixas.js` |
| Caixa projetado de 30 dias | `fluxoDeCaixa` em `erp-conciliacao.js` |

Não recriar nenhuma delas.

## Parte 3. A fila (cada item é uma versão, pela `tpklog-autopilot`)

1. **Vencidos a receber.** Toda manhã o servidor lista, por fornecedor (raiz do CNPJ), o que passou do prazo, há quantos dias e o texto
   da cobrança pronto. **Nada sai sozinho** (regra 21): o dono aprova item a item. O prazo vem da regra de recebimento de cada fornecedor,
   não do campo único de 28 dias da tela "A receber". Documento sem prova de pagamento aparece como "sem depósito achado", nunca como
   "não pagou" (regras 10 e 23). Antes de cobrar, rodar a baixa: extrato atrasado gera cobrança errada.
2. **Extrato da Caixa sem importar à mão.** Depende do banco: perguntar ao gerente se há API ou extrato eletrônico para a conta PJ.
   No Santander há API de saldo e extrato, com certificado A1 e liberação do gerente, mas a conta estava sem movimento desde 19/11.
   O robô só traz; quem dá baixa é a esteira, com a mesma chave de lançamento do app.
3. **Pagamentos do dia prontos no Sicoob.** O Sicoob lista as APIs "Pix Pagamentos" e "Cobrança Bancária - Pagamentos", sem custo
   adicional para cooperado. Hoje o nosso acesso é `cco_consulta`, só leitura, **de propósito**. Ampliar é decisão do dono e só com:
   PIN por lote, teto por dia, favorecido já cadastrado, trava de pagamento em dobro no servidor, resposta incerta segue travada e nunca
   é reenviada, linha em `tpk_auditoria`, e "pago" só quando aparece no extrato. Começar pelo boleto e só depois o PIX.
4. **Perguntas do financeiro no WhatsApp.** "Quanto vence amanhã?", "quem está atrasado?", "o que falta conciliar?". Só leitura, só para
   quem tem acesso ao financeiro, com os números do Painel (nunca uma segunda conta). Molde: `consultas-tpk.js`, que hoje só fala de
   notas e rotas. Ver `tpklog-agentes-ia`.
5. **Aviso só do que saiu do normal.** Caixa projetado negativo, conta sem extrato (`contasParadas` já calcula), possível pagamento em
   dobro. Uma mensagem por assunto, só para quem pode agir (regra 29), sem repetir todo dia.

## Fora

- **Emitir boleto:** no estudo, o recebimento achado era depósito e PIX, com CT-e e NFS-e. Rever se um cliente pedir boleto.
- **Montador de fluxos de arrastar** (WK Flow AI): serve a quem vende ERP para muitas empresas. Aqui a regra mora no servidor, com teste.
- **Bloquear cliente inadimplente sozinho:** fere a regra 6.

## Como testar em 3 passos (item 1, para o dono)

1. Abrir a lista de vencidos e escolher um fornecedor.
2. Conferir três documentos no extrato do banco: nenhum pode ter depósito.
3. Aprovar um só e ver que apenas aquele foi enviado, com o seu nome e a hora.
