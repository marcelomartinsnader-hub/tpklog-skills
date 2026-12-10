---
name: tpklog-engenharia-real
description: Usar ao consertar bug, lentidão ou erro do TPKLOG (diagnóstico com prova antes do conserto), ao planejar mudança grande (perguntas e glossário do negócio) e ao decidir se dois terminais podem editar o código ao mesmo tempo (git worktree).
---

# TPKLOG: engenharia de verdade (diagnóstico, glossário e terminais em paralelo)

Origem: reel @inema.tds DfVYQGcBP3R (05/12/2026), lista de 10 repositórios do GitHub. O que serve ao TPKLOG veio de
`mattpocock/skills` (skills `diagnosing-bugs`, `grill-with-docs`/`domain-modeling`, `retro`) e de `max-sixty/worktrunk`
(ideia de git worktree para agentes em paralelo). **Nada é instalado**: o método foi traduzido para cá.
Os outros 8 repositórios ficaram de fora (ver o final).

Ligação com as regras do dono: **só solução definitiva, nunca rollback nem paliativo.** A Parte A é o jeito de cumprir isso:
nenhum conserto entra sem a causa provada.

## Regras

- Avaliar primeiro (Já feito / Pertinente / Não se aplica / Conflita), com arquivo:linha. Nada muda no código sem aprovação.
- Itens aprovados entram na fila do `PLANO-SKILLS.md`. Não pular a fila.
- O app é JS puro sem build: não há lint nem type check. O retorno vem de teste, do console e do navegador.
- Nunca colar segredo, token ou dado de cliente em log, relatório ou commit: escrever `<REDACTED>`.

## Parte A. Diagnóstico com prova (para todo bug, erro ou lentidão)

1. **Circuito vermelho primeiro.** Antes de ler código para criar teoria, montar **um comando ou roteiro** que fica vermelho
   exatamente com o sintoma que o usuário relatou e verde quando consertar. Ordem de preferência no TPKLOG:
   1. teste automatizado na função que tem o defeito (cálculo de frete, acerto, teto de km, montagem de rota);
   2. `curl`/script contra o backend (Cloud Run/função) no canal de teste ou no emulador do Firebase;
   3. Playwright no canal de teste, conferindo DOM, **marcos do console** e IndexedDB;
   4. repetir um pedido real gravado (payload do WhatsApp, NF, ZIP da OC) só pelo trecho do código que falha;
   5. comparar duas versões (`git bisect run` entre a última versão boa e a ruim, ex.: v3842 × v3869);
   6. último caso: roteiro guiado para o Marcelo clicar, com o que anotar em cada passo.
   O circuito precisa ser **rápido** (segundos), **sempre igual** e **rodável sem pessoa**. Sem circuito, parar e dizer o que
   foi tentado e o que falta (acesso, um HAR, um print com horário). Não seguir para hipótese.
2. **Reproduzir e enxugar.** Rodar, ver vermelho, confirmar que é o mesmo sintoma (bug errado = conserto errado). Cortar
   dados e passos um por vez até sobrar só o que faz falhar.
3. **3 a 5 hipóteses em ordem**, cada uma com previsão: "se a causa for X, mudar Y faz sumir". Mostrar a lista ao Marcelo
   antes de testar (ele costuma saber o que mudou), mas não esperar se ele estiver fora.
4. **Instrumentar uma variável por vez.** Todo log de investigação leva prefixo único, ex.: `[DEBUG-a4f2]`, para sair
   inteiro com um `grep` no fim. Lentidão: medir primeiro (`performance.now()`, aba Performance), depois cortar.
5. **Teste de regressão antes do conserto**, no ponto onde o defeito acontece de verdade. Se não houver ponto certo para
   testar, isso é um achado (o código não deixa travar o bug) e vai para o relatório.
6. **Limpeza obrigatória:** circuito original verde, teste passando, nenhum `[DEBUG-` sobrando, protótipos apagados, e a
   **causa confirmada escrita no commit**, para o próximo que mexer ali aprender.

Conferir na avaliação: os últimos consertos (ex.: lentidão da planilha, pulo ao escolher motorista, avisos presos) seguiram
esses passos? Algum foi paliativo (esconder o sintoma, `try/catch` vazio, `setTimeout` para "dar tempo")?

## Parte A2. Antes de editar um arquivo (ideia do ECC, sem instalar)

Na primeira edição de cada arquivo da sessão, antes de mudar, escrever na resposta:
1. quem usa o que vai mudar: buscar no código (grep) as chamadas da função, campo ou tela alterada e listar arquivo:linha;
2. o pedido do Marcelo que justifica a mudança, copiado como ele escreveu.
Se a busca mostrar uso que o pedido não cobre (ex.: a mesma função serve o bot e o desktop), parar e avisar antes de editar.
É uma regra de comportamento, não um hook: não instalar plugin para isso.

## Parte B. Glossário do negócio e decisões do dono

1. Criar `GLOSSARY.md` na raiz do app: **uma linha por termo**, como o Marcelo fala, e o nome usado no código.
   Começar por: OC, picking, DEC, NF/CT-e, canhoto, baixa, rota, carro, utilitário, pernoite, motorista, ajudante, acerto,
   teto de km, frete, corredor, vocação do carro, bonificação, empresa (cliente do SaaS), Pedroca.
   Termo com dois sentidos no código vira pendência para o Marcelo decidir.
2. Criar `docs/decisoes/` com uma nota curta por decisão do dono que não está óbvia no código (ADR de 5 linhas: decisão,
   motivo, data). Exemplos: nunca rollback nem paliativo; nada de sistema de terceiros; PIN para emitir; numeração de
   CT-e/NF respeitada; bot do WhatsApp só manda comandos.
3. Antes de mudança grande, o Claude Code faz **no máximo 5 perguntas, uma por vez, curtas**, usando o glossário, e grava
   a resposta no glossário ou numa decisão. Nomes de variáveis e funções novas seguem o glossário.
4. `CLAUDE.md` passa a mandar ler `GLOSSARY.md` e as decisões da área antes de mexer.

## Parte C. Dois terminais editando ao mesmo tempo (só com ok do dono)

Hoje a regra é: **só o Terminal 1 edita o repo; o Terminal 2 só lê.** Isso evita um apagar o trabalho do outro, mas faz o
Terminal 2 esperar. O git já resolve isso sozinho, sem instalar nada:

```bash
# Terminal 2 ganha a própria pasta e o próprio branch, a partir da main atual
git worktree add ../TPKLOG_T2 -b t2/<tarefa>
# ao terminar e mergear
git worktree remove ../TPKLOG_T2 && git branch -d t2/<tarefa>
```

- Cada terminal trabalha na sua pasta; o merge na main continua **um por vez** e passa pelo canal de teste.
- Só uma pasta publica em produção. Arquivos fora do git (`.env`, certificado) não vão para a pasta nova: copiar à mão
  ou apontar para o original, nunca commitar.
- Avaliar e propor ao Marcelo (custo: conflito de merge quando os dois mexem no mesmo arquivo grande). **Não mudar a
  regra atual sem o ok dele.**

## Parte D. Fim de sessão

Ao fechar uma tarefa grande, listar até 3 melhorias para o próximo trabalho ser mais rápido (um teste que faltou, um termo
para o glossário, uma regra para o `CLAUDE.md`), a mais grave primeiro. Aprovadas, entram no `PLANO-SKILLS.md`; validadas,
voltam para a `tpklog-padrao-base`.

## Saída esperada

1. Tabela das partes A a D classificadas, com evidência.
2. Rascunho do `GLOSSARY.md` (só os termos achados no código) e lista de termos ambíguos para o Marcelo.
3. Proposta da Parte C com prós e contras, sem aplicar.

## Ficou de fora (reel de 05/12)

- `vercel-labs/agent-desktop`: controla programas do PC pela acessibilidade. O TPKLOG é web e já é testado no Chrome.
- `thedotmack/claude-mem`: memória com serviço próprio e sincronização em nuvem de terceiros. Já temos `CLAUDE.md` e memória do projeto.
- `github/spec-kit`: já coberto por `tpklog-autopilot` e `tpklog-harness-ia`.
- `floci-io/floci`: imita a AWS; o TPKLOG é Firebase, que tem emulador próprio.
- Plugin ECC (Everything Claude Code, `affaan-m/ECC`, reel @classaction.ia DgnHLZMoyOM, 06/12): 72 agentes, 328 skills
  genéricas e ~28 hooks em toda ferramenta. Avaliado e reprovado para o TPKLOG (estudo em `estudos/reel-classactionia-DgnHLZMoyOM.md`).
  Só a ideia da Parte A2 foi aproveitada.
- `D4Vinci/Scrapling` (raspagem em Python), `NVIDIA/auto-ontology`, `DiscImageStudio`, `MoneyPrinterTurbo`: sem relação com o app.
