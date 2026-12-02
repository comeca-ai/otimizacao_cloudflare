# Plano de otimização Cloudflare: comeca.ai

*Auditoria só de leitura, feita em 02/12/2026. Nada foi alterado.*

> **Nota de 02/12/2026, depois do plano:** o envio de códigos do campus (`comeca-campus-gateway`) foi movido para o **Resend** em `acesso.comeca.ai` e o segredo `RESEND_API_KEY` foi configurado; teste para `delivered@resend.dev` entregue. O item 37 ("caminho Resend dormente") já não está dormente. Os demais Workers com `send_email` (escolas, tinhaprint, maquinaativos, toritamotor…) continuam bloqueados pelo Workers Free até a decisão do item 2. Ver `CHANGELOG.md`.

## Resumo executivo

1. **O que quebrou:** em 28/11 às 03:37 UTC a conta passou para o **Workers Free**. Desde então o cron do **comeca-escola** (modulos.comeca.ai) falha em 100% das execuções (96 de 96 por dia). O cron do **escola-classica** (comunidade/classica) ainda aparece como "sucesso", mas parou de fazer o trabalho: sincronização de aulas, transcrições, embeddings e notícias. As páginas públicas continuam no ar, sem erros para quem visita.
2. **Maior risco:** os **26 vídeos de aula no Cloudflare Stream**. A conta não tem mais assinatura do Stream (a confirmar no painel), mas os vídeos ainda tocam e podem parar sem aviso. Há um segundo risco: religar os crons sem corrigir o código faz o D1 voltar a ler **5,4 a 9,4 milhões de linhas por dia**. O limite do Free é 5 milhões por dia e vale para a conta inteira, então o banco travaria para todos, inclusive no login.
3. **Segurança:** o IP do servidor (187.110.162.79) está publicado no DNS. O "Always Use HTTPS" está desligado, então três sites de aula (modulos, pratica e comunidade) abrem em http:// sem redirecionar. O webhook de WhatsApp do comeca-atendimento aceita POST sem assinatura. Os arquivos das aulas (slidesaulas) estão abertos no r2.dev.
4. **Maior economia:** desligar o cron do **escola-classica-homolog**, que respondia por **62% das leituras D1** da conta (112 milhões de 181 milhões em 30 dias). Também ajudam: desligar os crons duplicados (escola-futuro e comeca-escola) e criar índices mais limpeza na tabela `noticias`, que era 76% das leituras do banco de produção. Com isso o D1 fica abaixo de 1 milhão de linhas por dia, mesmo com tudo religado.
5. **Decisão urgente do dono:** voltar ao Workers Paid (US$ 5/mês) ou continuar no Free e ajustar o código (detalhes na seção "Decisão Workers Free"). O Stream é uma decisão à parte nos dois casos.

---

## Decisão: Workers Free x Workers Paid

**O que mudou em 28/11 (observado):** às 03:37 UTC houve um crédito de US$ 0,79 e uma fatura de US$ 23,86. A conta passou a ter só planos gratuitos de zona mais R2 pago. Os limites do Free, conferidos na documentação (não lidos pela API):
- 10 ms de CPU por execução
- D1: 5 milhões de linhas lidas e 100 mil linhas escritas por dia, somando a conta inteira; no máximo 500 MB por banco e 5 GB no total
- 5 crons na conta inteira
- 100 mil requisições por dia

**Situação hoje:**
- **14 crons** ativos em 13 Workers (o limite do Free é 5). Todos ainda disparam.
- Crons do pratica e do futuro gastam **20 a 56 ms de CPU** (o limite é 10). Até agora a Cloudflare não bloqueou: não há nenhum `exceededCpu`.
- O D1 lê só 40 a 74 mil linhas por dia, mas é porque os crons quebraram, não porque algo foi otimizado.
- O banco radar-poc tem 3,43 GB, acima do máximo de 500 MB por banco do Free.

### Opção (a): voltar ao Workers Paid, US$ 5/mês

- **O que resolve:** acaba a pressão dos limites de CPU (deixa de haver risco de Error 1102), de crons (o Paid permite até 1.000) e de D1 (franquia mensal muito maior; radar-poc cabe no máximo de 10 GB por banco).
- **O que não resolve:**
  - O **Stream é um produto separado.** Voltar ao Paid não religa o Stream sozinho (a confirmar no painel se ele foi cancelado junto). Se o Stream voltar, a cadeia volta a rodar, e por isso os itens de código abaixo continuam recomendados.
  - Sem eles, o desperdício de D1 (varreduras completas de `noticias`, homolog e duplicatas) volta a acontecer, só que coberto pela franquia.
- **Esforço:** baixo, alguns minutos no painel de Billing.
- **Consequência:** custo fixo de US$ 5/mês mais uso excedente, que deve ser próximo de zero com os itens 6 a 10 da tabela.

### Opção (b): continuar no Free e mudar o código

O que precisa ser feito, nesta ordem:
1. **Crons:** a conta precisa ficar com no máximo 5. Remover os crons de escola-classica-homolog, escola-futuro e comeca-escola (a comeca.ai cai de 5 para 2). Também é preciso cortar crons de outros projetos (reembolsa-* dev/homolog/poc, maquinaativos, que já falha) ou juntá-los num cron "despachante".
2. **D1:** índices em `noticias`, limpeza diária, última coleta guardada em `ajustes` e upsert incremental, só do que mudou (itens 7 e 8).
3. **Cron do escola-classica:** etapas independentes com `Promise.allSettled`, e migrações de schema fora do cron (`wrangler d1 migrations`).
4. **CPU abaixo de 10 ms:**
   - trocar o scraping de HTML por RSS;
   - tirar 2 MB de transcrições e 0,5 MB de imagens do pacote de código;
   - remover as páginas /facaparte e /afiliados que nunca são usadas;
   - fazer a busca de trechos parecidos pelo Vectorize;
   - usar Cache API nas páginas públicas.
5. **Workers AI:** trocar o modelo removido. O Free dá 10 mil neurons por dia.
6. **radar-poc:** exportar para o R2 e apagar ou reduzir, porque passa de 500 MB.
7. **Stream:** decisão separada (item 1 da tabela).

- **Esforço:** médio a alto, cerca de 3 a 5 dias de desenvolvimento e testes, com novo deploy de 4 Workers.
- **Riscos:**
  - A Cloudflare pode começar a aplicar o limite de 10 ms sem aviso; o pratica.comeca.ai daria Error 1102.
  - Um novo deploy pode ser recusado enquanto a conta tiver mais de 5 crons (hipótese).
  - Qualquer dia acima de 5 milhões de leituras derruba o D1 de todos os apps até 00:00 UTC.

**Recomendação do arquiteto:** fazer (a) agora, porque é barato e tira o risco imediato. Os itens de código de (b) valem mesmo no Paid e podem ser feitos aos poucos. Ficar no Free só faz sentido depois que os passos 1 a 4 de (b) estiverem prontos e medidos por 7 dias.

---

## Tabela priorizada

Legenda: P0 = agora; P1 = esta semana; P2 = este mês; P3 = quando der.

### 1) O que está quebrado para os usuários agora

| # | Prioridade | Ação | Onde | Evidência (números) | Efeito esperado | Risco | Teste de aceitação | Como desfazer | Precisa decisão do dono? |
|---|---|---|---|---|---|---|---|---|---|
| 1 | P0 | **Confirmar no painel (Stream > Vídeos e Billing) se o Stream foi cancelado** (a confirmar). Enquanto isso, exportar os originais dos 26 vídeos para o R2 como backup e guardar a lista de IDs da tabela `aulas`. | Stream (customer-0b8q…), usado por escola-classica, comeca-escola, sensacionalista, futuro e homolog | Não há assinatura de Stream em /subscriptions. A API devolve 10002: primeiro "not enabled", na reverificação "Authorization Failure", então pode ser só falta de permissão no token. Os manifests ainda dão 200. 19 vídeos tiveram 986 minutos assistidos em 30 dias; última visualização em 29/11. | Garante que as aulas em vídeo não sumam. | Reativar o Stream custa dinheiro. Exportar para o R2 é barato (o R2 já é pago). | Painel mostra o Stream ativo, ou cada `aulas.uid` tem cópia no R2. | Não se aplica (só leitura ou acréscimo). | **Sim** |
| 2 | P0 | **Decidir entre Paid e Free** (seção acima). | Conta | Downgrade em 28/11 03:37 UTC; 14 crons; CPU de até 56 ms; D1 de até 9,4 milhões por dia antes. | Define o caminho de todos os outros itens. | Ver a seção. | Assinatura confirmada em /subscriptions. | Mudar o plano de novo. | **Sim** |
| 3 | P0 | Ler o **Workers Logs** do comeca-escola e do escola-classica (execuções depois de 28/11 03:45Z) para ver o erro exato. | comeca-escola, escola-classica | comeca-escola: 96 de 96 execuções com `scriptThrewException` por dia, cerca de 0,5 ms de CPU. escola-classica: 0 buscas externas desde 29/11; CPU caiu de cerca de 19 ms para 9 ms. | Confirma se a causa é o Stream (hipótese forte) antes de mexer no código. | Nenhum. | O erro fica registrado. | Não se aplica. | Não |
| 4 | P1 (**só depois dos itens 6 e 7**) | No escola-classica, rodar as etapas do cron de forma independente (`Promise.allSettled`). No comeca-escola, colocar `try/catch` na sincronização do Stream ou remover esse cron (item 8). | escola-classica, comeca-escola | Uma falha no `sincronizarStream` derruba toda a cadeia `.then()`. Notícias, transcrições e vetores pararam em 28/11. | O cron volta a fazer o que dá para fazer, sem parar em silêncio. | Religa a leitura de `noticias`. Sem o item 7, o D1 volta a passar de 5 milhões por dia. | `workersInvocationsScheduled` com sucesso **e** leituras D1 da conta abaixo de 1 milhão por dia durante 7 dias. | Voltar à versão anterior (Deployments > Rollback). | Não |
| 5 | P1 | Trocar o modelo do Workers AI `@cf/meta/llama-3.1-8b-instruct`, que saiu do catálogo, por um modelo atual (por exemplo llama-3.3-70b-instruct-fp8-fast) ou remover a chamada. Corrigir também a autenticação da Alibaba (aliyuncs devolve 400/403). | escola-classica, escola-classica-homolog | 5.020 de 5.020 chamadas falharam com erro 5028 em 30 dias, com 0 neurons. O recurso nunca funcionou nesse período. | A triagem por IA volta a funcionar ou some de vez. | Uma saída diferente do modelo. No Free há limite de 10 mil neurons por dia. | `aiInferenceAdaptiveGroups` sem erro e com neurons acima de 0, ou sem chamadas. | Rollback do Worker. | Não |
| 6 | P1 | **materiais** e **tagarelo**: apagar os 2 CNAMEs ou apontar para um túnel novo, Worker ou Pages. | DNS comeca.ai | O túnel "fr4desk" foi apagado em 04/09. materiais teve cerca de 220 requisições em 30 dias, 210 delas com erro 530; tagarelo cerca de 10, todas 530. Houve 1 visita real em cada. | Fim dos erros 530. | Links antigos passam a não resolver (NXDOMAIN). | `curl https://materiais.comeca.ai/` dá NXDOMAIN ou 200. | Recriar o CNAME para o túnel. | **Sim** |
| 7 | P2 | **apps, crm, membros e studio**: perguntar se algo ainda roda em 179.198.119.154 (Hostinger). Se não roda, apagar os 4 registros A. | DNS comeca.ai | Conexão resetada na porta 443 e timeout na 80 (pode ser efeito do proxy usado no teste). Registros sem mudança desde ago/set. | Limpeza, e evita que alguém assuma o IP liberado. | Se houver acesso restrito por IP (VPN), quebra esse acesso. | `dig +short apps.comeca.ai` vazio, ou o site responde 2xx/3xx. | Recriar os A records (somente DNS). | **Sim** |
| 8 | P2 | **sistemas**: criar o server block no nginx com certificado, ou apagar o registro. | sistemas.comeca.ai | No HTTPS aparece o certificado do balcao (CN não confere). No HTTP aparece "Welcome to nginx!". Registro criado em 24/11. | Para de mostrar erro de TLS e a página padrão do nginx. | Baixo. | O handshake TLS confere, ou o DNS some. | Recriar o registro ou remover o server block. | **Sim** |
| 9 | P3 | **prompts**: apagar o registro se o servidor da UpCloud foi desligado. | prompts.comeca.ai (209.50.63.223) | Erro 522 depois de 20 s; 0 requisições em 30 dias. | Limpeza. | Muito baixo. | Falha de DNS em vez de 522. | Recriar o A record (com proxy). | **Sim** |

### 2) Exposições de segurança

| # | Prioridade | Ação | Onde | Evidência (números) | Efeito esperado | Risco | Teste de aceitação | Como desfazer | Precisa decisão do dono? |
|---|---|---|---|---|---|---|---|---|---|
| 10 | P0 | Ligar **Always Use HTTPS** (SSL/TLS > Edge Certificates). | Zona comeca.ai | Está desligado. http://modulos e http://pratica dão 200 (modulos é a tela de login). comunidade redireciona para outra URL em http. Foram 6.736 requisições sem criptografia em 30 dias. | Login e páginas só por HTTPS. | POSTs feitos em http:// recebem 301 e podem perder o corpo. Conferir webhooks nos domínios dos Workers. | `curl -I http://modulos.comeca.ai/` dá 301 para https. | Desligar a opção. | Não |
| 11 | P1 | **Ligar o proxy (nuvem laranja)** em comeca.ai, microfranquia, faturas, painel e evolution, um de cada vez. Quando nenhum registro só-DNS apontar mais para o IP, liberar as portas 80 e 443 da origem só para IPs da Cloudflare. Pensar em trocar o IP. | 187.110.162.79 (EVEO) | Apex mais 5 subdomínios só-DNS publicam o IP. Isso anula o proxy de www, balcao, esteira e molde, que usam o mesmo IP. | Esconde a origem e coloca WAF e DDoS na frente. | Webhooks com lista de IPs permitidos; upload acima de 100 MB; requisições acima de 100 s dão 524; os logs da origem passam a ver IPs da Cloudflare (configurar real_ip). Testar o WebSocket do Evolution. O firewall entra por último. | `curl -sI` mostra `server: cloudflare` com o mesmo status de hoje; DoH devolve 104.21.x ou 172.67.x. | Voltar o registro para só-DNS. | **Sim** |
| 12 | P0 | **comeca-atendimento**: desligar o workers.dev (0 uso legítimo). Se o bot for usado um dia, cadastrar `WHATSAPP_APP_SECRET` e recusar com 403 quando faltar assinatura. | comeca-atendimento | O código só registra um aviso e processa o POST sem assinatura, gravando no D1. Cerca de 15 secrets que o código espera não existem. 0 invocações em 7 dias. | Fecha um vetor de abuso que poderia consumir a cota D1 da conta (no Free a cota é compartilhada). | Nenhum, porque não há uso. | GET /subdomain mostra `enabled:false`. | Religar o workers.dev. | **Sim** |
| 13 | P1 | Desligar o **workers.dev e as preview URLs** do escola-classica, comeca-escola e escola-sensacionalista. **Antes, conferir a URL do webhook Greenn.** | 3 Workers de produção | `enabled:true` e `previews_enabled:true`: login, magic link e webhook ficam duplicados fora do WAF da zona. | Uma única porta de entrada, protegida. | Integrações que usam a URL workers.dev quebram. | /subdomain com `enabled:false`; os domínios próprios continuam dando 200. | Religar. | **Sim** |
| 14 | P1 | Desligar o acesso público **r2.dev do slidesaulas**, depois de procurar "r2.dev" no código. Também desligar o r2.dev do **comeca-media** e tirar `*` e localhost do CORS. | R2 slidesaulas, comeca-media | slidesaulas: PDFs, clipes, transcrições e vetores baixáveis por qualquer um (BiografiadoInstrutor.pdf dá 200/206). comeca-media: o r2.dev passa por fora do cache, e o CORS tem `*`. | Conteúdo do curso só pelo Worker ou por media.comeca.ai, com cache e WAF. | Links externos para o r2.dev quebram. | O r2.dev dá 401; /tropa e as aulas continuam funcionando. | Religar o Public Development URL e recriar o CORS. | **Sim** (slidesaulas) |
| 15 | P1 | Restringir os bindings **send_email**: tirar do escola-futuro; no homolog, limitar `allowed_destination_addresses` a caixas de teste; nos demais, `allowed_sender_addresses`. | 5 escolas, campus-gateway, grupojhon-auditoria-email | Nenhuma restrição hoje. O homolog tem o `enviarDigestSemanal` para todos os alunos do banco de homolog, com remetente de produção (aulas@noreply). | Homolog não consegue mais mandar e-mail para aluno real. | Uma lista errada derruba o envio. Fazer primeiro no homolog. | Envio para endereço fora da lista dá erro; envio permitido chega com DKIM pass. | Redeploy da configuração anterior. | **Sim** |
| 16 | P1 | **DMARC** de comeca.ai: passo 1, adicionar `rua=` (o DMARC Management da Cloudflare é grátis), mantendo p=none. Passo 2, depois de 2 a 4 semanas, mudar para quarantine e depois reject. Incluir **acesso.comeca.ai** (Resend, forge.rmta.net, criado hoje) no inventário de remetentes. | _dmarc.comeca.ai | Está `p=none` sem rua, então nenhum relatório é coletado. Remetentes: Hostinger, Resend/SES (send.), Email Sending (noreply, já p=reject) e acesso. (novo, sem _dmarc próprio). | Visibilidade e depois proteção contra falsificação. | No passo 2, um remetente não alinhado vai para spam. | Os relatórios chegam em 24 a 48 h; testes no Gmail dão PASS. | Voltar o TXT para `v=DMARC1; p=none`. | **Sim** |
| 17 | P2 | Ligar **HSTS** na zona: max-age 6 meses, **sem** includeSubDomains e sem preload, depois de alguns dias com o item 10 estável. | Zona | HSTS desligado; os Workers não mandam o cabeçalho (só o nginx do apex e do www manda). | Navegador nunca mais tenta HTTP. | Difícil voltar atrás (fica em cache no navegador). | `curl -sI https://modulos.comeca.ai/ \| grep -i strict` mostra o cabeçalho. | max-age 0 por um período. | Não |
| 18 | P2 | **TLS mínimo 1.2.** | Zona | Hoje está em 1.0 (o TLS 1.3 já está ligado). Risco baixo na prática. | Higiene e conformidade. | Android 4.x e IE10 deixam de acessar. | `curl --tls-max 1.1` falha; `--tlsv1.2` dá 200. | Voltar para 1.0. | Não |
| 19 | P2 | Uma **regra de WAF personalizada** bloqueando caminhos de scanner (`/.env`, `/.git`, `.sql`, `/server.key`…), **excluindo /.well-known/**. | www, modulos, pratica, comunidade, classica | Cerca de 6.700 respostas 404 de scanners em 7 dias nos Workers; cerca de 2.520 erros 520 no www em 30 dias, a maioria scanner. Não existe nenhuma regra custom. | Menos ruído e invocações (não é questão de cota: a conta faz cerca de 3 a 9 mil requisições por dia). | Falso positivo em caminhos que começam com ponto. | `/.env` dá 403; `/.well-known/` não é bloqueado; as páginas dão 200. | Desligar a regra. | Não |
| 20 | P3 | **DNSSEC** (Cloudflare mais DS no GoDaddy). **CAA** opcional: pki.goog, letsencrypt.org, ssl.com. Avaliar transferir o domínio para o Cloudflare Registrar antes de 05/03/2027. | Zona e registrador | DNSSEC desligado; não há CAA. O registrador é GoDaddy e o domínio vence em 05/03/2027. | Protege contra falsificação de DNS. | Um DS errado derruba o domínio inteiro; um CAA sem pki.goog quebra os certificados. | DoH com AD=true; certificados continuam ativos. | Tirar o DS no GoDaddy, esperar o TTL e só então desligar. | **Sim** |

### 3) Cota e custo (D1, CPU, crons, Stream, R2)

| # | Prioridade | Ação | Onde | Evidência (números) | Efeito esperado | Risco | Teste de aceitação | Como desfazer | Precisa decisão do dono? |
|---|---|---|---|---|---|---|---|---|---|
| 21 | P0 | **Remover o cron do escola-classica-homolog** (executar só sob demanda). | escola-classica-homolog | 112,3 milhões de 180,6 milhões de linhas D1 lidas em 30 dias (62%); pico de 5,13 milhões por dia. Ainda dispara cerca de 96 vezes por dia. | Pré-requisito para religar qualquer coisa sem estourar o D1. Libera 1 cron. | O homolog deixa de testar o cron automaticamente. | Nenhuma linha do homolog no scheduled; o banco 9f621f8d perto de 0. | Recolocar o `*/15`. | **Sim** |
| 22 | P0 | Tabela **`noticias`**: `CREATE INDEX (escola, estado, publicada_em DESC)` e `(escola, coletada_em)`; limpeza diária de itens com mais de 21 dias; última coleta guardada em `ajustes` em vez de `MAX()`. | D1 escola e escola-homolog | Cerca de 16,4 milhões de 21,5 milhões de leituras por semana no escola (76%); cerca de 34 milhões por semana no homolog. Cerca de 17 a 20 mil linhas por consulta (varredura completa), crescendo todo dia. Não existe nenhum DELETE. | Cada consulta passa a ler 50 linhas ou menos; mais de 70% menos leituras quando a cadeia voltar. | Baixo. | `d1QueriesAdaptiveGroups` mostra 50 linhas lidas ou menos por consulta de noticias. | DROP INDEX; Time Travel do D1 (30 dias). | Não |
| 23 | P1 | **Uma sincronização por tabela:** remover o cron do **escola-futuro** (não tem domínio, rota nem workers.dev; dá para apagar o Worker) e o do **comeca-escola** (a sincronização de `aulas` fica no escola-classica). | escola-futuro, comeca-escola | `acervo` é gravado em duplicata (136 mil linhas por semana antes); `aulas` também (73 mil mais 72,7 mil). Hoje só o `acervo` duplica, cerca de 5,5 mil linhas por dia. | Metade das gravações e libera 2 crons. Também acaba com o erro 96 vezes por dia do comeca-escola. | O futuro pode ser lançado depois, aí é só recolocar o cron. | Nenhuma execução agendada do futuro ou do comeca-escola. | Recolocar `*/30` e `*/15`. | **Sim** |
| 24 | P1 (se ficar no Free) | Deixar a conta com **5 crons ou menos**: depois dos itens 21 e 23 sobram 11. Cortar ou juntar os de outros projetos. | Conta | 14 crons em 13 Workers, todos alterados em 28/11; limite de 5 no Free (documentação). | Permite novo deploy sem recusa (hipótese). | Desligar jobs de outros projetos. | Soma de /schedules de 5 ou menos. | Recolocar. | **Sim** |
| 25 | P2 | **Upsert incremental:** `ON CONFLICT … DO UPDATE … WHERE` só se o registro mudou, ou hash da listagem guardado em `ajustes`. Frequência por hora ou por dia, ou disparo pelo webhook do Stream. | escola-classica (aulas), sensacionalista (acervo) | Toda execução regrava todas as linhas: cerca de 54 aulas (2 gravações por linha) e cerca de 202 linhas de acervo por execução. | Gravações perto de 0 quando nada mudou. | É hipótese que o D1 não conte o upsert com WHERE falso; medir depois do deploy. | `rowsWritten` perto de 0 em execuções sem mudança. | Rollback. | Não |
| 26 | P2 | Tirar DDL e seeds do cron (`wrangler d1 migrations`); só chamar `prepararComunicacao` se o envio estiver ligado. Tornar o `ALTER … atualizado_em` idempotente (a confirmar). | escola-classica, homolog | Cerca de 20 comandos CREATE/PRAGMA/INSERT OR IGNORE por execução, por exemplo 1.542 `com_reguas` em 4 dias. 65 a 130 erros por dia de "duplicate column name: atualizado_em" (não reverificado). | Menos CPU por execução e sem erro recorrente. | Baixo. | Contagem de CREATE/PRAGMA perto de 0; 0 erros. | Rollback. | Não |
| 27 | P2 | Depois de decidir o item 1: se o Stream continuar, revisar **7 vídeos sem visualização em 30 dias** (confirmar se a aula está publicada). Se o Stream sair, migrar para **R2 + media.comeca.ai** (MP4 480p/720p, como o /tropa já faz). | Stream | 26 vídeos, 19 assistidos, 986 minutos em 30 dias. | Menos minutos armazenados, ou zero custo de Stream. | Apagar no Stream não tem volta. No R2 não há bitrate adaptativo. | Toda aula toca (200/206, HIT no cache). | Reenviar o vídeo ou voltar ao manifest do Stream. | **Sim** |
| 28 | P3 | Apagar o stack de homolog se não estiver em uso: exportar o D1 escola-homolog, apagar o bucket **slidesaulas-homolog** (os 26 arquivos são idênticos aos de slidesaulas/transcricoes, com o mesmo etag). | Homolog | 6,9 MB no D1 e 1,8 MB no R2. | Limpeza. | Perder dados que só existam no homolog (a exportação cobre isso). | O bucket some da lista; produção sem erro. | Reimportar a exportação e os arquivos. | **Sim** |
| 29 | P3 | **AI Gateway:** passar as chamadas da Alibaba pelo gateway "alibaba" (logs, cache e limite de uso, de graça), ou apagar os gateways sem uso e o secret `AIG_TOKEN`. | default, alibaba | 0 requisições em 30 dias; o escola chama aliyuncs direto. | Visibilidade ou limpeza. | Baixo. | O gateway mostra tráfego, ou some. | Recriar o gateway com o mesmo id. | **Sim** |

### 4) Desempenho

| # | Prioridade | Ação | Onde | Evidência (números) | Efeito esperado | Risco | Teste de aceitação | Como desfazer | Precisa decisão do dono? |
|---|---|---|---|---|---|---|---|---|---|
| 30 | P1 (Free) / P2 (Paid) | **Baixar a CPU para menos de 10 ms:** trocar o scraping de HTML por RSS (diário); tirar do pacote as transcrições embutidas (2,02 MB, já estão no R2) e o `semearDoBundle`; remover as páginas /facaparte e /afiliados que nunca rodam (cerca de 0,5 MB); fazer `parecidos()` pelo Vectorize. | escola-classica (pacote de 3,28 MB), sensacionalista, futuro, homolog | Cron p50: 20 a 27 ms (pratica), 21 a 24 ms (futuro); p99: 28 a 59 ms. 0 `exceededCpu` até hoje. | Fica dentro do Free com folga e deploys menores. | Médio: mudança de código. | CPU p99 abaixo de 10 ms por 7 dias. | Rollback. | Não |
| 31 | P2 | **Cache API** nas páginas anônimas (5 a 15 min, só sem cookie de sessão): /v2/facaparte, catálogo e transcrição renderizada. Guardar o número de trechos em `transcricoes` em vez de `COUNT`. | escola-classica, comeca-escola, sensacionalista | 0 uso de `caches.default`; /v2/facaparte vem com `no-cache` e consulta o D1 a cada acesso; o COUNT de trechos leu 584 mil linhas por semana. | Páginas mais rápidas e 0 consultas D1 na landing. | Catálogo desatualizado por até o TTL. Nunca fazer cache de página logada. | Cabeçalho de HIT; 0 consultas por acesso. | Remover o wrapper. | Não |
| 32 | P2 | **balcao, esteira e molde:** uma Redirect Rule grátis (302 direto para `https://www.comeca.ai/campus#solucoes`, **sem** a barra final), para a origem nunca ser chamada. Ajustar o nginx do apex também. | balcao, esteira, molde, apex | O redirecionamento hoje vem da origem e encadeia 302 e depois 308. Erros 520 em 30 dias: esteira 410, molde 230, balcao 280, mais alguns 522 reais. 2.513 redirecionamentos 308 de /campus/ em 7 dias. | Um salto a menos e fim dos 52x nesses hosts. | Baixo (o Free permite 10 redirect rules). | Location direta; 520 perto de 0. | Apagar a regra. | **Sim** |
| 33 | P3 | **Apex para www:** depois do item 11, um 301 de comeca.ai para www mantendo caminho e query, mais `<link rel=canonical>`. | comeca.ai, www | Mesma página nos dois, sem canonical; comeca.ai/plataforma não passa pelo Worker do campus. | SEO consolidado e Worker consistente. | Conferir OAuth e webhooks que usem o apex. | `curl -sI https://comeca.ai/plataforma` dá 301 para www. | Apagar a regra. | **Sim** |
| 34 | P3 | Opções grátis: managed transform `remove_x-powered-by`; smart tiered cache. **Não** ligar o Bot Fight Mode (no Free ele bloqueia webhooks); usar a regra do item 19 no lugar. | Zona | Cache só em 2,5% das requisições (33% dos bytes). | Pequeno ganho. | Baixo. | O cabeçalho some. | Desligar. | Não |

### 5) Limpeza

| # | Prioridade | Ação | Onde | Evidência (números) | Efeito esperado | Risco | Teste de aceitação | Como desfazer | Precisa decisão do dono? |
|---|---|---|---|---|---|---|---|---|---|
| 35 | P3 | Apagar a regra catch-all do **Email Routing** (encaminha para meajuda@comeca.ai) com o routing desligado. | Email Routing | Routing desligado, mas a regra está ativa; se o routing for ligado, cria um loop. | Evita loop futuro. | Nenhum. | A regra some da lista. | Recriar. | **Sim** |
| 36 | P3 | Identificar o **TXT de verificação sem rótulo** no apex (não é do Resend) e comentar ou apagar. | comeca.ai TXT | Sem comentário, de 09/08. | Inventário limpo. | Perder a verificação de algum serviço. | Só restam TXTs conhecidos. | Recriar o TXT. | **Sim** |
| 37 | P3 | Confirmar que o **acesso.comeca.ai** (Resend, 5 registros criados hoje, o DNS agora tem 44 registros) é intencional e qual app usa. O comeca-campus-gateway tem um caminho Resend dormente ("campus@acesso…"). | acesso.comeca.ai | MX, send, rsend e DKIM em forge.rmta.net; sem _dmarc próprio. | Inventário de e-mail correto (alimenta o item 16). | Nenhum. | Painel do Resend com o domínio verificado. | Não se aplica. | **Sim** |

---

## Inventário de hostnames da comeca.ai

| Host | O que serve | Status |
|---|---|---|
| comeca.ai | nginx na EVEO, 187.110.162.79, só DNS (landing "Imersão de IA") | ok, **exposto** (IP de origem) |
| www.comeca.ai | Mesma origem com proxy; rota /plataforma* vai para o Worker comeca-campus-gateway, que faz proxy de comeca-campus-ia.jhoneme.chatgpt.site | ok (sem canonical; 520 em cerca de 6%, maioria scanner) |
| balcao.comeca.ai | Origem com proxy, 302 para www/campus#solucoes | ok (só redireciona; 520 da origem) |
| esteira.comeca.ai | Igual ao balcao | ok (origem instável: 520, 522, 523) |
| molde.comeca.ai | Igual ao balcao | ok (origem instável) |
| comunidade.comeca.ai | Worker escola-classica; /facaparte* e /afiliados* vão para comeca-facaparte (estático) | ok (http não força https) |
| classica.comeca.ai | Worker escola-classica, 301 para comunidade | ok |
| modulos.comeca.ai | Worker comeca-escola (login) | site ok, **cron quebrado**; http sem redirecionamento |
| pratica.comeca.ai | Worker escola-sensacionalista | ok; http sem redirecionamento; CPU acima de 10 ms |
| media.comeca.ai | R2 comeca-media (domínio próprio, cache HIT); usado por www/tropa | ok (o r2.dev paralelo também está aberto) |
| materiais.comeca.ai | Túnel fr4desk, apagado em 04/09 | **quebrado** (530) |
| tagarelo.comeca.ai | Túnel fr4desk, apagado | **quebrado** (530) |
| prompts.comeca.ai | UpCloud 209.50.63.223, com proxy | **quebrado / abandonado** (522, 0 tráfego) |
| apps.comeca.ai | 179.198.119.154 (Hostinger), só DNS | **quebrado** (não responde) |
| crm.comeca.ai | 179.198.119.154, só DNS | **quebrado** |
| membros.comeca.ai | 179.198.119.154, só DNS | **quebrado** |
| studio.comeca.ai | 179.198.119.154, só DNS | **quebrado** |
| evolution.comeca.ai | nginx na EVEO (provável Evolution API / WhatsApp), só DNS | ok (403), **exposto** |
| faturas.comeca.ai | nginx na EVEO, /admin com 401, só DNS | ok, **exposto** |
| microfranquia.comeca.ai | nginx na EVEO ("Pré-seleção de operadores"), só DNS | ok, **exposto** |
| painel.comeca.ai | nginx na EVEO (403), só DNS | ok, **exposto** |
| sistemas.comeca.ai | nginx padrão na EVEO, sem vhost, só DNS | **mal configurado** (certificado errado, "Welcome to nginx!"), **exposto** |
| send.comeca.ai | Amazon SES / Resend (MX e SPF de retorno) | ok (só e-mail) |
| noreply.comeca.ai | Cloudflare Email Sending (cf-bounce, DKIM, DMARC reject) | ok (só e-mail) |
| acesso.comeca.ai (+ send./rsend.acesso) | Resend / forge.rmta.net (novo, 02/12) | a confirmar uso (só e-mail) |
| *.workers.dev dos Workers da comeca | escola-classica, comeca-escola, sensacionalista, homolog e atendimento expostos; futuro desligado | **exposto** (duplicam a superfície fora do WAF) |

**E-mail (resumo):** a caixa de entrada fica na Hostinger (MX e SPF com 3 consultas; DKIM a, b e c). O Resend usa DKIM em comeca.ai e retorno via SES em send.comeca.ai. O Cloudflare Email Sending usa noreply.comeca.ai, com DNS completo. O DMARC raiz está em p=none sem relatórios.

---

## Lacunas (o que não foi verificado)

- **Texto exato dos erros** do comeca-escola e do escola-classica: o Workers Logs exige POST e não foi consultado. A culpa do Stream é uma hipótese forte, não confirmada.
- **Estado real do Stream:** a API deu "not enabled" num momento e "Authorization Failure" em outro, então pode ser falta de permissão no token. Não foi possível ler o total de vídeos, os minutos armazenados nem o status da cobrança. **A confirmar no painel.**
- **Limites do Workers Free** (10 ms, 5 milhões e 100 mil linhas por dia, 500 MB e 5 GB, 5 crons): vêm da documentação, não da API. Não se sabe por que a CPU acima de 10 ms ainda não é bloqueada, nem se um deploy seria recusado com mais de 5 crons.
- **Page Rules** não puderam ser lidas (erro 1011 com token de conta).
- **Origem por IP:** o proxy de saída do teste refaz a resolução do nome, então não foi possível testar o certificado e o firewall da origem diretamente, nem dizer se 179.198.119.154 está desligado ou só bloqueado.
- **Analytics** são amostrados (cerca de 10x); hosts só-DNS não têm métrica nenhuma. Os tempos de resposta foram medidos dos EUA, não do Brasil.
- **Conteúdo do D1** (linhas por tabela, aulas publicadas) não foi consultado, porque POST /query não era permitido.
- **Jornadas logadas** (login, vídeo dentro do curso) não foram testadas.
- O erro recorrente "duplicate column name: atualizado_em" não foi reverificado (a confirmar).
- O efeito de um upsert com WHERE falso na contagem de linhas gravadas só pode ser medido depois do deploy.
- **Volume real de e-mail** e alinhamento DMARC: não há dados porque não existe `rua`.
- O uso real do r2.dev do slidesaulas por terceiros não pôde ser separado do acesso via Worker.
- Um item de armazenamento "us_aulas" (162,6 MB, 4 objetos) aparece no GraphQL do R2 mas não é um bucket válido na API. O dono deve conferir no painel se é cobrado.

## Fora do escopo (visto na mesma conta, fora da comeca.ai)

- **radar-poc (D1, 3,43 GB):** correção em relação à premissa da tarefa. Ele **não** consome a cota diária de leituras (lê 0 a 8 linhas por dia). O problema é **armazenamento**: passa do máximo de 500 MB por banco do Free e ocupa cerca de 69% dos 5 GB da conta, que são compartilhados com o escola. No Free, gravações nele tendem a ser recusadas. Exportar para o R2 e decidir se apaga.
- **Crons de outros projetos:** reembolsa-documentos-dev, homolog e poc (a cada 5 min), radar-dos-editais, radar-pb, tinhaprint e ultravis-server (2). Ocupam vagas do limite de 5 crons do Free.
- **maquinaativos:** o cron falha em todas as execuções desde 27/11, antes do downgrade. É o primeiro candidato a corte.
- **R2 da conta:** cerca de 23,5 GB, dos quais **cnpjs** tem 19,2 GB e reembolsa-backups 2,9 GB. Cerca de 13,5 GB acima da franquia são cobrados; a comeca usa só cerca de 0,47 GB.
- **r2.dev público** também no bucket **jhon-social-media**.
- **AI Gateway "indicie":** está sem autenticação.
- **grupojhon-auditoria-email:** envia como auditoria@noreply.comeca.ai sem restrição de destinatário. É de outro projeto, mas usa o domínio da comeca, então vale incluir no item 15.
- **Zona alcada.ia.br:** citada como ainda faltando, mas não foi verificada nesta auditoria. Conferir à parte.
