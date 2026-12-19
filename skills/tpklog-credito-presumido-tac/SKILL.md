---
name: tpklog-credito-presumido-tac
description: Crédito presumido de CBS/IBS no frete pago a caminhoneiro autônomo (TAC pessoa física não contribuinte ou MEI) a partir de 2027. Usar ao mexer no acerto do carro/agregado, no custo e na margem da rota, no cadastro de proprietários de frota, na tabela de frete ou no relatório ao contador.
---

# TPKLOG: crédito presumido do frete pago a autônomo (2027)

Origem: reel @funcional_empresarial DhGoXLkTBDC (18/12/2026), transcrito. Conferido na fonte oficial no mesmo dia.

## O que a norma diz (conferido em 19/12/2026, ✍️ à mão)

| Ponto | Valor | Fonte |
|---|---|---|
| Direito ao crédito | quem contrata frete de **transportador autônomo pessoa física não contribuinte** ou **MEI** | LC 214/2025, art. 169 |
| Percentual 2027 | **CBS 4,48 %** (coeficiente 0,0448) · **IBS 0,054 %** (coeficiente 0,00054) | Portaria Conjunta MF/CGIBS nº 16, de 16/12/2026, DOU extra de 17/12/2026, vale de 01/01/2027 |
| Fórmula | `crédito = valor do frete × C ÷ (1 + C)`, **não** `valor × C` | Decreto 12.955/2026, art. 253 (CBS) e Resolução CGIBS 6/2026 (IBS) |
| Qual percentual usar | o vigente na **data da contratação do frete**, mesmo que o pagamento caia no ano seguinte | Portaria 16/2026 |
| Revisão | percentuais novos todo ano (ato publicado até setembro, vale em 1º de janeiro) | LC 214, art. 169 §4º |
| Condições (segundo o reel e as notícias; **conferir no texto da lei**) | contratante no **regime regular** do IBS/CBS; operação **documentada fiscalmente**; **pagamento do frete confirmado** | LC 214, art. 169 |

Exemplo (o mesmo do reel): frete de R$ 10.000,00 pago a autônomo → CBS 10.000 × 0,0448 ÷ 1,0448 = **R$ 428,79**; IBS
10.000 × 0,00054 ÷ 1,00054 = **R$ 5,40**; total **R$ 434,19** (4,34 % do frete, não 4,53 %).

Antes de usar qualquer número desta tabela no código, baixar o texto oficial para o acervo da `tpklog-fiscal-fonte`
(`docs/fiscal/normas/`): a Portaria Conjunta 16/2026 entra como item novo do acervo. Esta skill não substitui a fonte.

## Por que importa para a TPK

- **TPK Transportes** é Lucro Presumido, portanto já no regime regular: tem direito, desde que cumpra as condições.
- **TPKLOG Logística** (CNPJ 43.215.699) tem exclusão do Simples marcada para **31/12/2026** (BrasilAPI, 18/12/2026).
  Se isso se confirmar, em 2027 ela também fica no regime regular e também tem direito. **Confirmar com o contador.**
- A TPK paga frete a agregado TAC e MEI todo dia (acerto do carro). Hoje esse custo entra cheio na margem. Em 2027,
  cerca de 4,3 % dele volta como crédito, mas **só** do que for pago a quem se enquadra e **só** com a prova.

## O que o TPKLOG já tem (medido na v3994, a cópia do GitHub; produção está à frente, conferir antes)

- `fleetOwners` (app.js, normalização em ~6038): `proprio` (próprio × terceiro/TAC agregado), `doc` (CPF ou CNPJ),
  `rntrc`, `pix`. **Não existe** campo que diga "TAC pessoa física não contribuinte" × "MEI" × "PJ comum".
- Acerto do carro (`renderAcertoCarro`, `custoRealDaLinhaDoAcerto`, `routeTemAcerto`): custo real por rota e por dono.
- Nenhum cálculo de crédito presumido, nenhum `cCredPres`, nenhum evento 211110 no código da v3994. O prompt de
  07/12 (`PROMPT-cte-reforma-NT2026-004-005.md`) já pediu o evento 211110/211111 e o dono decidiu registrá-lo:
  **conferir em produção o que já foi feito** antes de escrever qualquer linha.

## Regras

1. **Ausência de dado nunca gera crédito** (regra 24 do CLAUDE.md, ao contrário): dono sem enquadramento marcado, frete
   sem pagamento confirmado ou sem documento fica **fora** e aparece numa pendência contada ("12 fretes sem prova,
   R$ X de crédito parado").
2. **Pago só com a baixa do extrato** (regra 22): "pagamento confirmado" é a saída no extrato Sicoob/Santander casada
   com o acerto, nunca o acerto marcado como pago à mão.
3. **Percentual por ano, em tabela, com `Fonte:`** (regra 4 da `tpklog-fiscal-fonte`). Nada de 0,0448 solto no código.
   A data que escolhe a linha é a **data da contratação** (data da rota/viagem), rotulada como tal (regra 19).
4. **Fórmula numa função só** (`creditoPresumidoDoFrete(valor, data)` ou nome da casa), usada pela tela, pelo relatório
   e pelo servidor. Duas contas iguais em dois lugares é defeito (regra 18).
5. **Interpretação é do contador.** Enquadramento do dono, documento fiscal aceito, o que conta como confirmação de
   pagamento, se cabe para agregado que contrata outro motorista: tudo vai para `docs/fiscal/DECISOES-DO-CONTADOR.md`.
6. **Nada automático que decida pelo humano** (regra 6): a tela pode mostrar "custo líquido do crédito" na margem e
   na tabela de frete, mas **não** baixa preço de frete sozinha.
7. **Tela não afirma crédito que não sabe** (regra 10 e 23): a palavra é "crédito estimado"; "crédito apropriado" só
   depois que o contador confirmar a apuração.

## Passo a passo para o Claude Code

### Fase 1: levantamento (só leitura, para e mostra ao dono)

1. Ler o que produção já tem de 211110/211111, `cCredPres` e regime do emitente (saída do prompt de 07/12).
2. Medir na base, por empresa tomadora (TPK Transportes × TPKLOG Logística): quantos donos não próprios existem,
   quantos têm CPF, quantos têm CNPJ (e desses, quantos parecem MEI), quantos sem documento.
3. Somar o frete pago a esses donos em 2026, mês a mês, e simular o crédito de 2027 com os coeficientes acima
   (simulação, rotulada como tal). Isso dá ao dono o tamanho do assunto em reais.
4. Entregar `docs/relatorios/AAAA-MM-DD-credito-presumido-tac-levantamento.md` com os números e a lista de perguntas
   ao contador (abaixo). **Não mudar nada.**

### Fase 2: com o ok do dono e as respostas do contador

5. Cadastro de proprietário: campo **enquadramento** (`tac_pf_nao_contribuinte` · `mei` · `pj` · `proprio` ·
   `nao_sei`), padrão `nao_sei`. Gravado como fato (`__apagar: []`, regra 25) e com união/lápide no servidor se for
   lista (regra 34).
6. Tabela de coeficientes por ano em um lugar só, com `Fonte:`; função única da fórmula; teste com o exemplo do reel
   (10.000 → 428,79 + 5,40) e com a virada do ano (frete contratado em 30/12/2027 e pago em 05/01/2028 usa 2027).
7. Acerto do carro e "Histórico e margem": colunas **custo bruto · crédito estimado · custo líquido**, e a pendência
   contada do que ficou de fora e por quê.
8. Relatório mensal ao contador, por empresa tomadora: dono (nome, CPF/CNPJ, enquadramento, RNTRC), rota e data da
   contratação, valor, data e prova do pagamento (linha do extrato), CBS e IBS calculados. Exporta planilha.
9. Evento 211110 no CT-e só se o contador disser que é por ali, e pelo caminho do prompt de 07/12, nunca em paralelo.

### Perguntas para o contador (vão no relatório da fase 1)

1. A TPKLOG Logística sai mesmo do Simples em 31/12/2026 e entra no regime regular em 2027?
2. Qual documento fiscal comprova a contratação de um TAC pessoa física (contrato com CIOT? RPA? outro)?
3. "Pagamento confirmado" é o pagamento eletrônico de frete da ANTT, ou PIX/TED no extrato basta?
4. O crédito é apropriado por evento no CT-e (211110) ou na apuração assistida da CBS/IBS?
5. Agregado PF dono do caminhão que põe outro motorista para dirigir continua "não contribuinte"?
6. Dono com CNPJ de MEI que passa do limite do MEI no ano: como tratar?

## Como testar em 3 passos

1. Abrir o relatório da fase 1: ele mostra quantos donos são TAC/MEI e quanto de crédito 2027 isso daria, em reais.
2. Na fase 2, rodar o teste da fórmula: R$ 10.000 dá R$ 428,79 de CBS e R$ 5,40 de IBS.
3. Abrir o acerto de um agregado marcado como `nao_sei`: o crédito aparece zerado e o motivo na pendência.
