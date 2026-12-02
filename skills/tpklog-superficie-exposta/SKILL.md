---
name: tpklog-superficie-exposta
description: Conferir o que do TPKLOG fica exposto na internet (Cloud Run, Firebase Hosting, Storage, Firestore, domínios públicos e o PC do escritório), só leitura, antes de vender o sistema para outras transportadoras.
---

# TPKLOG: o que está aberto para a internet

Origem: reel @douglasmaccord DgZ_RUVxPbc (02/12/2026). O reel fala de VPS (portas, SSH, UFW, Docker). O TPKLOG **não roda em VPS**:
roda em Firebase/Google Cloud (Cloud Run, Hosting, Firestore, Storage, Secret Manager). Então a lista foi traduzida para essa stack.
A ideia central vale igual: **robôs varrem todos os endereços da internet em menos de uma hora e todo domínio com HTTPS fica num
registro público (Certificate Transparency).** "Ninguém sabe que existe" não protege nada.

## Regras

- **Só leitura.** Listar e testar de fora com pedidos sem login. Nada de mudar configuração, regra, IAM ou deploy sem aprovação.
- Testes que gravam ou derrubam algo: proibidos em produção. Itens aprovados entram no `PLANO-SKILLS.md`.
- Não colar segredos no relatório (só o nome do arquivo/variável e onde está).

## Itens (classificar: Já feito / Pertinente / Não se aplica / Conflita)

| # | Reel (VPS) | Tradução para o TPKLOG | Como conferir |
|---|---|---|---|
| 1 | Abrir só as portas que precisa | **Cada serviço do Cloud Run e cada função**: quem pode chamar sem login? Listar os que têm `allUsers` como invoker / ingress "all". Os que só o bot, o agendador ou o próprio app chamam deveriam exigir token (ID token, App Check ou segredo do webhook). | `gcloud run services list` + `gcloud run services get-iam-policy <svc>`; `curl` sem token em cada URL e anotar o código (200 = aberto). |
| 2 | Entrar por chave SSH, não senha | Contas com acesso ao projeto Google Cloud/Firebase: 2 fatores em todas, ninguém com "Proprietário" sem precisar, chaves de conta de serviço baixadas em JSON (o ideal é zero). | IAM do projeto; `gcloud iam service-accounts keys list` por conta de serviço (chave `USER_MANAGED` = arquivo solto em algum lugar). |
| 3 | Liberar SSH primeiro, depois ligar o firewall | Ao fechar um serviço (item 1), primeiro garantir que quem precisa (bot, agendador, desktop) já manda o token, **depois** fechar. Senão o bot para. | Plano de troca com ordem e teste no canal de teste. |
| 4 | Tirar o `.env` da pasta do site | O que sobe no **Firebase Hosting** é público: procurar `.env`, JSON de conta de serviço, certificado A1 (`.pfx`), backups, `.map`, planilhas, pastas de teste. Conferir o `ignore` do `firebase.json`. Chave de API web do Firebase pode ser pública, **desde que restrita** por domínio e por API. | Listar a pasta pública do deploy; `curl -I https://<dominio>/.env` e afins devem dar 404; restrições das chaves em APIs e serviços › Credenciais. |
| 5 | Docker publica porta e pula o UFW | Equivalente: regra do **Firestore/Storage** que libera mais do que parece (`allow read: if true`, `if request.auth != null` sem checar a empresa). Para SaaS multiempresa é o risco nº 1: empresa A lendo dados da B. Liga com o piloto Strix da `tpklog-kit-ia`. | Ler `firestore.rules` e `storage.rules`; testes de regra no emulador com usuário de outra empresa. |
| 6 | API do Docker aberta sem proteção | **Painéis e portas de administração**: bucket do Storage público (anexos, canhotos, backups dos 35 GB), webhook do WhatsApp que aceita qualquer pedido sem checar assinatura, endpoints de debug/teste esquecidos. | `gsutil iam get gs://<bucket>` (sem `allUsers`); webhook confere assinatura da Meta; procurar rotas `test`, `debug`, `admin` no backend. |
| 7 | Domínio vai para registro público | Ver o que o mundo já sabe: subdomínios do TPKLOG e da Transportech em crt.sh. Subdomínio velho apontando para algo apagado pode ser sequestrado. | Consultar crt.sh pelo domínio e conferir se cada nome ainda é usado. |
| 8 | (extra) Servidor esquecido ligado | **PC do escritório**: algum programa escutando porta aberta para a internet (área de trabalho remota com senha, servidor local de teste, redirecionamento no roteador)? | `netstat -ano` no PC, olhar só portas em `0.0.0.0`; redirecionamentos no roteador (perguntar ao dono, não mexer). |

## Saída esperada

1. Tabela dos 8 itens classificados, com evidência (comando e resultado resumido, ou arquivo:linha).
2. Lista "aberto hoje" em ordem de risco, com o que quebraria ao fechar e a ordem segura (item 3).
3. Nenhuma mudança aplicada; aprovados vão para a fila do `PLANO-SKILLS.md`.
