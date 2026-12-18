---
name: tpklog-agentes-ia
description: Abrir o TPKLOG para agentes de IA (Claude, ChatGPT) por um servidor MCP no modelo "Nubank para IAs" - consulta com escopo escolhido, ação só preparada e aprovada por gente no app, acesso revogável e registrado. Usar ao ligar o consultas-tpk.js a um MCP, ao dar acesso de IA a cliente/fornecedor ou ao Pedroca pelo WhatsApp.
---

# TPKLOG para IAs (servidor MCP)

Origem: reel @augdayrell DhBhTwaBWTM (18/12/2026) sobre o **"Nubank para IAs"**, lançado em 14/12/2026: o cliente liga a conta
ao Claude/ChatGPT por MCP. A tese do reel: **quando o dado chega direto pela IA, o sistema por assinatura que só mostra tela perde
função.** Para quem vai vender o TPKLOG como licença, isso é risco (cliente pergunta à IA dele, não abre o portal) e oportunidade
(o TPKLOG ser a fonte que a IA do cliente consulta).

A fala inteira (transcrita em 18/12) aponta três apostas: **(1) soluções feitas para agentes como clientes**, (2) soluções locais
e de hardware, (3) serviços. E faz a própria ressalva: ainda há empresa faturando milhões numa planilha, a adoção é lenta porque
trocar o que funciona custa caro, e essa demora é a janela de quem começa antes. Para o TPKLOG: a aposta 1 é esta skill; a 2 já
existe em parte (coletor/PDA, celular do motorista, fila no aparelho); a 3 é a própria TPK, que vende transporte e usa o sistema.

O Nubank entrega um **desenho pronto e testado com 100 milhões de clientes** que casa com as regras do CLAUDE.md:

| Nubank para IAs | Regra equivalente no TPKLOG |
|---|---|
| O cliente escolhe o que a IA pode ver (saldo, extrato, cartão...) | Escopo por perfil e por empresa; fornecedor só vê o que é da **raiz do CNPJ** dele (regra 32) |
| A IA **prepara** o Pix; cada pagamento é aprovado no app, com senha | Regra 6 (nada automático decide pelo humano), regra 21 (cobrança nunca automática) |
| Não faz Pix para pessoas, não pega empréstimo, não investe | Lista fechada do que a IA pode pedir; o resto não existe no MCP |
| Limite definido pelo cliente, atividade visível, revoga quando quiser | Token por pessoa/empresa com validade, painel de acessos, linha em `tpk_auditoria` por chamada |
| Começa com uma parte dos clientes, lista de espera | Piloto com o dono (Marcelo) antes de qualquer cliente |

## O que já existe (medir antes de codar)

- `functions/consultas-tpk.js` (17/11/2026, *"bot do WhatsApp respondendo pergunta em frase livre + servidor MCP"*): 4 consultas
  **só leitura** (`notas_por_texto`, `falta_entregar_no_dia`, `situacao_da_ordem_de_carga`, `notas_do_fornecedor_na_cidade`) e a
  lista `CONSULTAS` de onde o bot e o MCP montam as ferramentas. Na fotografia v3994 do GitHub **não estava ligado a nada**.
  Conferir na versão atual: `grep -rn "consultas-tpk" functions/`.
- O próprio arquivo avisa: **permissão por perfil não mora ali** - expor a um fornecedor sem filtrar pela empresa dele é vazamento.
- ⚠️ `notas_do_fornecedor_na_cidade` recebe o fornecedor **por nome**. Pela regra 32 a chave tem que ser a raiz do CNPJ. Relatar.

## Passos (cada um é uma versão, com o "pode publicar" do dono)

1. **Medir e relatar** (só leitura): o que o bot e o Pedroca já consultam, se `consultas-tpk.js` foi ligado depois da v3994, quais
   perguntas o dono mais faz. Sair com a lista de 5 a 10 perguntas que valem ferramenta.
2. **Servidor MCP só leitura, só para o dono.** Uma Cloud Function `mcp` (rota `/api/mcp`, Streamable HTTP) que expõe a lista
   `CONSULTAS` - uma fonte só, o bot e o MCP nunca têm réguas diferentes (regra 18). Entrada pelo login do TPKLOG (OAuth), nunca chave
   fixa em arquivo. Toda chamada grava em `tpk_auditoria`: quem, qual ferramenta, quais filtros, quantos registros, de que IA.
   Prazo em toda leitura; "não achei" ≠ "não consegui olhar" (regra 10); resposta cortada diz que cortou.
3. **Escopo por empresa** antes de qualquer pessoa de fora: o servidor (não a IA, não o cliente) aplica o filtro pela raiz do CNPJ
   (regra 7, defesa no servidor). Teste obrigatório: usuário da empresa A pergunta da empresa B e recebe zero. Liga com o item 5 da
   `tpklog-superficie-exposta` e o piloto Strix da `tpklog-kit-ia`.
4. **Ações = só preparar.** Se um dia a IA puder "pedir" algo (montar rascunho de rota, separar CT-e para cobrança), ela grava um
   **rascunho** e o humano aprova na tela do TPKLOG, com o PIN que o faturamento pelo WhatsApp já usa. Nunca emitir CT-e/NFS-e,
   cobrar, dar baixa ou apagar direto pelo MCP. Escrita sempre como fato (`__apagar: []`, regra 25).
5. **Painel de acessos** na Gestão de acessos: quem tem IA ligada, desde quando, última chamada, botão revogar.
6. **Cliente/fornecedor** (portal por NF, DEC, Vigor): só depois de 1 a 5 rodando com o dono. Às claras (regra do dono de 17/12):
   o cliente sabe o que a IA dele vê.

## Lado banco (o que NÃO fazer)

- O Nubank para IAs é de **pessoa física** (começou por clientes Croma/Ultravioleta); conta PJ não foi anunciada. O TPKLOG já lê o
  extrato **Sicoob** e **Santander** por API direta (`banco-sicoob.js`, baixa automática 7h/19h), que é melhor que passar por uma IA.
- Não trocar a integração bancária por MCP de banco. Se um dia o banco PJ oferecer MCP, só serve para o **dono** perguntar ao Claude
  dele; a baixa no extrato continua no servidor (regra 22: "recebemos" só da baixa no extrato).

## Como testar em 3 passos (para o dono)

1. No Claude do computador, adicionar o conector do TPKLOG e entrar com o seu login.
2. Perguntar: "o que falta entregar hoje?" e "onde está a OC 12057486?" e comparar com a tela de Rotas e a Busca.
3. Abrir a Gestão de acessos e ver a sua pergunta registrada, com hora; clicar em revogar e ver o Claude perder o acesso.
