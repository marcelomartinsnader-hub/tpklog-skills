---
name: tpklog-fiscal-fonte
description: Acervo local das normas da Reforma Tributária e dos documentos fiscais (CT-e, NFS-e Nacional, MDF-e, Simples) para o Claude Code citar o artigo pelo texto do arquivo, nunca de memória. Usar antes de escrever ou revisar qualquer regra fiscal do TPKLOG (IBS, CBS, cClassTrib, CST, alíquota, crédito presumido, regime do emitente, layout de XML).
---

# TPKLOG: regra fiscal só com a norma aberta na mesa

Origem: post @advocacia100x DgF_M24gk88 (17/12/2026), propaganda do "Vade Mecum da Reforma Tributária para IA" (507 normas
em texto limpo para arrastar no Claude/ChatGPT/NotebookLM). O dono viu e disse: *"Vamos precisar disso."*

**A ideia que vale, com ou sem comprar o pacote:** a IA foi treinada antes de boa parte da reforma ser regulamentada
(decreto da CBS, resolução do IBS, notas técnicas que mudam a cada versão). Se o Claude escreve regra fiscal "de cabeça",
ele cita a reforma que decorou, não a que está em vigor. A cura é ter o texto oficial **dentro do repositório** e obrigar
toda regra fiscal do código a apontar para ele.

O TPKLOG não precisa das 507 normas. Precisa das ~12 que tocam o que ele emite (CT-e, NFS-e, MDF-e) e os dois regimes
das empresas do dono (TPK Transportes = Lucro Presumido; TPKLOG = Simples Nacional, com opção pelo regime regular do
IBS/CBS ainda em decisão).

## Regras

1. **Fonte primária, sempre.** Texto baixado do site oficial (planalto.gov.br, in.gov.br, portal do CT-e/NF-e/MDF-e da
   SVRS ou da SEFAZ Virtual, gov.br/nfse, site do Comitê Gestor do IBS). Pacote de terceiro (como o do post) serve no
   máximo para **conferir se faltou alguma norma**; nunca é a fonte citada no código.
2. **Nada de interpretação pelo Claude.** Qual `cClassTrib` usar, qual alíquota, se cabe crédito presumido no frete pago a
   TAC/MEI, se o TPKLOG opta pelo regime regular: isso é do **contador**. O Claude lê, cita o artigo e escreve a
   pergunta; quem responde é o contador, e a resposta vai para `docs/fiscal/DECISOES-DO-CONTADOR.md` com data e nome.
3. **Tela e código não afirmam o que não sabem** (regra 10 do CLAUDE.md). Se a norma não está no acervo, a resposta é
   "não está no acervo", e o próximo passo é baixar, não adivinhar.
4. **Toda constante fiscal carrega a fonte em comentário**, no padrão da casa (regra 30, "conferido em"):
   `// Fonte: LC 214/2025 art. NN, inc. X (docs/fiscal/normas/lc-214-2025.md, versão de DD/MM/AAAA) · conferido em DD/MM/AAAA`
   Vale para alíquota, CST, `cClassTrib`, código de rejeição, regra de validação de XML, data de vigência.
5. **Norma muda, arquivo ganha versão.** Nunca sobrescrever calado: o texto novo entra, o `INDICE.md` registra a data e o
   que mudou, e o Claude faz `grep` de todo comentário `Fonte:` que aponta para aquela norma para conferir se ainda bate
   (regra 4: consertou um padrão, procura o padrão).
6. **Nada de segredo e nada de material pago no repositório.** Lei é domínio público (Lei 9.610/98, art. 8º, IV); a
   curadoria de um pacote comprado não é. Se o dono comprar o pacote do post, ele fica no Dropbox
   (`TPKLOG APP\fiscal\acervo-terceiro\`), fora do `tpklog-app`, porque o sistema vai ser licenciado a outras transportadoras.

## Estrutura

```
docs/fiscal/
  normas/
    INDICE.md                 ← tabela: arquivo · norma · versão/consolidação · publicada em · baixada em · URL oficial · sha256 do original
    originais/                ← PDF/HTML exatamente como baixado (prova)
    lc-214-2025.md            ← texto limpo, um artigo por bloco, com âncora #art-NN
    ...
  DECISOES-DO-CONTADOR.md     ← pergunta · artigo citado · resposta · quem · quando
```

Texto limpo = sem cabeçalho de site, sem menu, com o número do artigo no começo de cada bloco, para o Claude achar com
`grep -n "^Art. 168"` e citar o trecho exato.

## O que entra no acervo (lista inicial, conferir número e versão no site oficial ao baixar)

| # | Norma | Por que o TPKLOG precisa |
|---|---|---|
| 1 | EC 132/2023 | base constitucional do IBS/CBS e da transição até 2033 |
| 2 | LC 214/2025, **texto compilado** | IBS, CBS e IS: transporte de carga, Simples, crédito presumido, documentos fiscais |
| 3 | LC 227/2026 e LC 235/2026 (citadas no post; conferir no Planalto o que cada uma altera) | alterações da LC 214 e Comitê Gestor |
| 4 | Decreto 12.955/2026 (regulamento da CBS, citado no post) | regra operacional da CBS |
| 5 | Resolução CGIBS nº 6/2026 (regulamento do IBS, citada no post) | regra operacional do IBS |
| 6 | LC 123/2006 compilada (Simples Nacional) | regime do TPKLOG e opção pelo regime regular do IBS/CBS |
| 7 | NT CT-e 2026.004 v1.02 e NT 2026.005 v1.01 + Manual de Orientação do Contribuinte do CT-e vigente | `vTPrest`, `vTPrestLiq`, `vTotDFe`, rejeição 531/1085, fim do EPEC e FS-DA, eventos 211110/211111 |
| 8 | Tabela oficial de CST e `cClassTrib` do IBS/CBS, versão vigente | o código que cada CT-e/NFS-e leva |
| 9 | Nota técnica vigente da NFS-e Nacional sobre IBS/CBS + leiaute | `emitir-nfse-nacional.js` |
| 10 | Manual e NTs vigentes do MDF-e | pendência aberta: a TPK ainda não emite MDF-e |
| 11 | Ajuste SINIEF do CT-e/MDF-e e a parte de transporte do RICMS/MG | o ICMS continua até a transição acabar |

Se o dono comprar o pacote do post, o único uso é: comparar a lista dele com esta tabela e acrescentar aqui o que faltar
e tocar em transporte.

## Passo a passo para o Claude Code

### Fase 1 (só levantamento, para e mostra ao dono)

1. Ler `functions/emitir-cte.js`, `functions/emitir-nfse-nacional.js`, `functions/nfse-nacional-eventos.js` e o que houver
   de MDF-e. Listar **toda** constante ou regra fiscal (alíquota, CST, `cClassTrib`, tag nova da reforma, código de
   rejeição tratado, data de vigência, `CRT`, `tpRegimeIBSCBS`).
2. Para cada uma, classificar: **Tem fonte** (comentário aponta para norma e artigo) · **Sem fonte** · **Fonte só de
   memória** (cita norma sem arquivo para conferir).
3. Conferir a tabela acima contra o que o código usa: alguma norma faltando? alguma sobrando?
4. Entregar `docs/relatorios/AAAA-MM-DD-fiscal-fonte-levantamento.md` com a lista e a contagem. **Não baixar nem mudar
   nada ainda.**

### Fase 2 (com o ok do dono)

5. Baixar cada norma do site oficial para `docs/fiscal/normas/originais/`, gerar o `.md` limpo, preencher o `INDICE.md`
   com URL, data e `sha256`.
6. Pôr o comentário `Fonte:` em cada constante fiscal levantada na fase 1. **Só comentário: nenhuma regra muda nesta
   etapa.** Onde o artigo lido contradiz o código, **não consertar**: anotar em `DECISOES-DO-CONTADOR.md` como pergunta
   aberta e avisar o dono (regra 1: relata, não conserta).
7. Trava (`testes/regra-fiscal-tem-fonte.test.mjs`, no estilo da casa, lendo o código-fonte): falha se uma constante
   fiscal em `functions/emitir-*.js` ou `functions/nfse-*.js` não tiver `Fonte:` logo acima, ou se o arquivo citado não
   existir em `docs/fiscal/normas/`.
8. Deploy: nenhum. Comentário e teste não mudam o que roda. Se a fase 2 for junto de uma versão do app, segue a ordem do
   CLAUDE.md (canal de teste, "pode publicar").

### Uso no dia a dia

- Pergunta fiscal ao Claude ("o CT-e de reentrega leva IBS?", "qual cClassTrib do frete para o Simples?"): abrir o
  arquivo, citar o trecho com o artigo, e terminar com "decisão do contador" quando for interpretação.
- NT nova publicada: baixar, versionar, `grep "Fonte: NT"` no código, listar o que muda. Prazo de produção da SEFAZ vai
  no `INDICE.md` em destaque.
- O mesmo acervo pode alimentar a área do contador e, no futuro, o Pedroca respondendo dúvida fiscal no bot, sempre
  citando o artigo. Isso é ideia, não está aprovado.

## Como testar em 3 passos

1. Abrir `docs/fiscal/normas/INDICE.md`: cada linha tem URL oficial, data de download e `sha256`.
2. Rodar `node testes/regra-fiscal-tem-fonte.test.mjs`: passa. Apagar um comentário `Fonte:` de teste: falha.
3. Perguntar ao Claude Code "qual artigo da LC 214 trata do crédito presumido no frete pago a autônomo?": ele responde
   com o trecho do arquivo e o caminho, ou diz que não está no acervo.
