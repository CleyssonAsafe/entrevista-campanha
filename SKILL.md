---
name: entrevista-campanha
description: Entrevista obrigatoria antes de montar QUALQUER campanha de trafego pago, de qualquer uma das 4 agencias. Faz as perguntas em botoes, uma por vez, na ordem certa, investimento, diario, estrutura, destino, publico, geografia, nicho restrito e criativos, e devolve a ficha da campanha pronta pra montar. Use sempre que pedirem campanha nova, subir criativos, "sobe a Estrutura 1, 2 ou 3", refazer campanha ou mudar verba de cliente. Nao monta nada sozinha, so prepara a ficha e pede o ok.
---

Regra de origem: "Nenhuma campanha sem a entrevista: investimento, diario, estrutura, destino e publico".

> Dados da SUA agencia (clientes, servidor, planilhas): se existir `~/.claude/fichas-clientes/notas/entrevista-campanha.md`, ler antes. Fica fora do repositorio publico.


# entrevista-campanha


Cofre: `/Users/cleyssonvieira/.claude/projects/-Users-cleyssonvieira/memory`. Caminhos abaixo sao relativos a ele.

## O que esta skill NUNCA faz
- Nao cria, ativa, pausa nem muda nada na Meta, no GHL, no Typly ou no WhatsApp. So pergunta, monta a ficha e, com o sim, grava a ficha no cofre (secao "Gravar a ficha aprovada"). Quem monta depois e outra etapa, com o sim do Cleysson.
- Nao manda nada pro cliente. Texto pro cliente so com o "pode enviar" dele no texto exato, `05-Regras/F10-WhatsApp-e-Atendimento/fb_envio_cliente_pela_evolution.md`.
- Nao pergunta otimizacao de campanha que ja roda. Isso e decisao tecnica, decide e avisa, `05-Regras/F04-Trafego-Pago/fb_decisao_nao_pergunta.md`.

## Antes da primeira pergunta
1. Ler o cartao do cliente no Trello e a nota dele em `01-Clientes/<Cliente>/`. O que o checklist e o funil padrao ja definem NAO se pergunta, entra na ficha como "ja definido". Fonte: `05-Regras/F01-Operacao-e-Comando/fb_trello_define_nao_perguntar.md`.
2. Confirmar que a campanha e NOSSA. Campanha que nao criamos nao se mexe nem se sugere, `05-Regras/F04-Trafego-Pago/fb_nao_mexer_campanha_alheia.md` e `06-Referencias/F04-Trafego-Pago/ref_escopo_campanhas_por_cliente.md`.

## Como perguntar
- Botao, AskUserQuestion, UMA pergunta por vez, esperar a resposta antes da proxima. Opcoes que podem se somar (publico, posicionamento combinado, criativos, angulos) vao com `multiSelect: true` ("pode marcar mais de uma"), so as que se excluem ficam de escolha unica (10/12/2026). Fonte: `05-Regras/F01-Operacao-e-Comando/fb_perguntar_opcoes.md` e `05-Regras/F01-Operacao-e-Comando/fb_ask_one_question.md`.
- A recomendacao vem SEMPRE como PRIMEIRA opcao, marcada como Recomendado, tirada da regra abaixo. Se ele responder com outra pergunta ou outro pedido, vale a Recomendada, `05-Regras/F01-Operacao-e-Comando/fb_pergunta_respondida_nao_repetir.md`.
- Pergunta que o cartao ou a nota ja respondeu, pular.

## As perguntas, nesta ordem

**0. Conta certa.** Mostrar a conta de anuncio, a Pagina e o Instagram pelo NOME e pedir o ok. ID so se ele pedir ou em nota tecnica. Nunca criativo de um cliente em ativo de outro. Fonte: `05-Regras/F04-Trafego-Pago/fb_meta_ads_client.md` e `05-Regras/F04-Trafego-Pago/fb_mostrar_nome_nao_id.md`.

**1. Investimento.** Quanto o cliente vai investir. Botoes: "Cliente ja deu o valor, digitar" | "Sem verba definida, seguir o padrao da Estrutura 1".
- Sem verba dita: todos os criativos sobem a R$10 cada, todos ativos, sem inventar teto. `05-Regras/F04-Trafego-Pago/fb_estrutura1_todos_ativos.md`.
- Conta pre-paga: falar so de SALDO, nunca limite nem teto. `05-Regras/F04-Trafego-Pago/fb_prepaga_sem_limite.md`.
- "Teto" do Cleysson e referencia de investimento, nao spend_cap. `05-Regras/F04-Trafego-Pago/fb_meta_ads_targeting.md`.

**2. Diario.** Botoes: "10 criativos a R$10, R$100 por dia, o resto de reserva" Recomendado quando tem mais de 10 criativos | "R$10 por criativo, todos ativos" | "Outro valor".
- Na Estrutura 1 sem verba dita TODOS os criativos sobem a R$10 e nascem ativos. A sugestao de 10 a R$100 por dia e o que vai pro cliente como ativacao sugerida, escolhendo 10 mensagens diferentes. Se o cliente der outra verba, vale a dele. Fonte: `05-Regras/F04-Trafego-Pago/fb_sugerir_10_criativos_100_dia.md` e `05-Regras/F04-Trafego-Pago/fb_estrutura1_todos_ativos.md`.
- Verba dividida abaixo do minimo do conjunto: sobe todos a R$10 e ativa so o que cabe. `05-Regras/F04-Trafego-Pago/fb_orcamento_minimo_conjunto.md`.
- Avisar se o diario por conjunto ficar abaixo de 2x o CPL esperado, senao fica em Learning Limited. `06-Referencias/F04-Trafego-Pago/ref_abo_cbo_2026_orcamento.md`.

**3. Estrutura.** Botoes, fonte `06-Referencias/F04-Trafego-Pago/ref_meta_ads_campaign.md`:
- Estrutura 1: varios conjuntos, 1 anuncio por conjunto, verba no conjunto, ABO. Pra testar criativo.
- Estrutura 2: 1 conjunto com todos os anuncios, verba na campanha, CBO. Pra escalar.
- Estrutura 3: 2 conjuntos, Aberto com Advantage+ contra Cargo, mesmos criativos nos dois, ABO dividido IGUAL.
- Formulario instantaneo: OUTCOME_LEADS, CBO, um conjunto so. Modelo de protecao veicular, `06-Referencias/F04-Trafego-Pago/ref_meta_estrutura_form.md`.
- Catalogo amplo por TAG, se ele citar outra: `06-Referencias/F04-Trafego-Pago/ref_meta_ads_estruturas.md`.

**4. Destino.** Botoes:
- Formulario do Typly/Typebot, campanha `[typebot] [lead] - DD/MM`, Recomendado quando o cartao segue o funil padrao. Lead do pixel so no FIM do formulario e so pro qualificado, `05-Regras/F04-Trafego-Pago/fb_lead_event_qualified.md`.
- WhatsApp: copy de consciencia ALTA, nada de topo de funil, e cada campanha tem o seu publico conforme o produto, `05-Regras/F04-Trafego-Pago/fb_lead_whatsapp_consciencia_alta.md`.
- Formulario instantaneo da Meta: CTA SIGN_UP. Nos outros o CTA e sempre Saiba Mais, `05-Regras/F04-Trafego-Pago/fb_meta_ads_cta_saiba_mais.md`.
- Todo destino leva as 5 UTMs da casa e elas tem que chegar no CRM, `05-Regras/F04-Trafego-Pago/fb_meta_ads_utm_padrao.md`.

**5. Publico.** Botoes:
- Cargo. OBRIGATORIO na Estrutura 1 e na 2, `06-Referencias/F04-Trafego-Pago/ref_meta_ads_campaign.md`. Recomendado como primeira opcao nelas. Cargo vai SEMPRE dentro de `flexible_spec`, nunca solto no topo com Advantage+, senao a Meta aprova e nao entrega, `05-Regras/F04-Trafego-Pago/fb_cargo_dentro_flexible_spec.md`. Cargo de nicho pequeno: conferir o tamanho pelo delivery_estimate antes e deixar a decisao com ele, `05-Regras/F04-Trafego-Pago/fb_meta_ads_check_audience.md` e `06-Referencias/F04-Trafego-Pago/ref_meta_cargo_nicho.md`.
- Aberto com Advantage+.
- Lookalike: so com semente verificada, senao nao oferece, `05-Regras/F04-Trafego-Pago/fb_lookalike_so_com_semente_verificada.md`.
- Lista de contatos: so com ordem explicita dele, caso a caso, `05-Regras/F04-Trafego-Pago/fb_lista_cliente_sempre.md`.
- Idade padrao 25 a 65 duro, 25 a 55 de sugestao, `05-Regras/F04-Trafego-Pago/fb_meta_ads_targeting.md`.

**6. Geografia.** Botoes: "Brasil" | "Geo do cliente, digitar".
- Conferir o pais antes de ativar, `05-Regras/F04-Trafego-Pago/fb_sempre_verificar_geo.md`.
- Cidade sem raio pega so a cidade, raio minimo de cidade 17 km, `06-Referencias/F04-Trafego-Pago/ref_meta_geo_cidade_sem_raio.md`. Raio curto com Advantage+ entrega pro vizinho, `06-Referencias/F04-Trafego-Pago/ref_meta_raio_pequeno.md`.

**6b. Posicionamento.** Botoes: "Facebook e Instagram" Recomendado | "So Instagram". Nao existe outra opcao: Messenger, Audience Network, Threads e qualquer outro ficam SEMPRE fora, nem como Advantage+ posicionamentos. Na API, `publisher_platforms` explicito: `["facebook","instagram"]` ou `["instagram"]`. Fonte: `05-Regras/F04-Trafego-Pago/fb_sem_audience_network.md`.

**7. Nicho restrito.** Botoes: "Nao" | "Sim, qual". Se sim, NADA do nicho dentro da Meta: nome de campanha, conjunto, anuncio, titulo e texto. Formulario, pagina e CRM podem falar. Fonte: `05-Regras/F04-Trafego-Pago/fb_nicho_restrito_sem_palavra.md`.

**8. Criativos.** Quantos tem e se ha criativo NOVO entrando em campanha que ja roda.
- Criativo novo vai em conjunto SEPARADO com verba propria, e se julga so por custo por lead qualificado na janela recente, `05-Regras/F04-Trafego-Pago/fb_criativo_novo_conjunto_separado.md`.
- Video minimo 720x1280, `05-Regras/F04-Trafego-Pago/fb_meta_video_resolucao.md`.
- Leva diferente de verdade, `05-Regras/F06-Criativos-e-Design/fb_leva_criativos_diversificar.md`. Copy pela skill `copy-anuncio`.

## A ficha que sai

Mostrar no chat como tabela markdown fora de bloco de codigo, sem travessao e sem ponto e virgula:

| Campo | Resposta | Fonte |
|---|---|---|
| Cliente e agencia | | |
| Conta, Pagina e Instagram | pelo nome | |
| Investimento | | |
| Diario | total e por conjunto | |
| Estrutura | 1, 2, 3 ou formulario | |
| Destino | Typly, WhatsApp ou formulario, com as 5 UTMs | |
| Evento otimizado | | |
| Publico | cargo em flexible_spec, aberto ou outro | |
| Idade e geografia | | |
| Posicionamento | Facebook e Instagram, ou so Instagram. Nunca Messenger, Audience Network nem Threads | |
| Nicho restrito | sim ou nao, palavras vetadas | |
| Criativos | quantos na pasta, quantos sobem, quantos ativos e quanto em cada | |
| Nomes | campanha, conjunto e anuncio no padrao de `05-Regras/F04-Trafego-Pago/fb_meta_ads_campaign.md` | |
| Pendencias | o que ainda falta pra ativar | |

## Depois da ficha, travas que continuam valendo
- Meta SO por API, nunca navegador, nem pra ler, `05-Regras/F04-Trafego-Pago/fb_meta_ads_browser.md`. Sem rajada, 1 escrita a cada 8s, `05-Regras/F04-Trafego-Pago/fb_meta_ads_api_rate.md`.
- So pausar, nunca apagar nada, `05-Regras/F04-Trafego-Pago/fb_meta_ads_never_delete.md`.
- A campanha nasce PAUSADA (na Estrutura 1 os conjuntos podem nascer ativos, a campanha e que segura). So ativa com o funil inteiro testado ponta a ponta, o checklist do cartao pronto e o sim dele, `05-Regras/F04-Trafego-Pago/fb_so_ativar_campanha.md` e `05-Regras/F04-Trafego-Pago/fb_estrutura1_todos_ativos.md`.
- Nao mexer em automacao do GHL, nem abrir fluxo, `05-Regras/F09-Funil-CRM-e-Automacao/fb_nao_mexer_automacoes.md`. Nada em lote no GHL, `05-Regras/F09-Funil-CRM-e-Automacao/fb_ghl_never_bulk.md`.
- Gasto novo so com o sim dele, `05-Regras/F01-Operacao-e-Comando/fb_unapproved_costs.md`.

Ultimo passo: botao "Ficha aprovada, pode montar com a campanha PAUSADA" | "Ajustar algum campo". Sem o sim, para aqui.

## Gravar a ficha aprovada (so depois do sim)

Com o "Ficha aprovada", e so com ele, a ficha vira arquivo no cofre. Ficha em ajuste ou sem resposta NAO se grava.

- Caminho: `01-Clientes/<Cliente>/trafego/fichas/AAAA-MM-DD-<campanha>.md`.
  - `<Cliente>` e a pasta que JA existe em `01-Clientes/` (ex `Academia-Exemplo`). Conferir com `ls` antes. Nao achou a pasta: perguntar em botao qual e, nunca criar pasta de cliente nova por conta propria.
  - `AAAA-MM-DD` e a data do sim, fuso de Sao Paulo.
  - `<campanha>` e o nome da campanha da ficha em minusculo, sem colchete, sem acento, espaco vira hifen e sem a data do fim. Ex `[typebot] [lead] - 08/12` vira `typebot-lead`.
  - Cria `trafego/fichas/` se nao existir.
- Nunca sobrescreve. Ja existe arquivo com o mesmo nome: grava com `-2`, `-3` no fim. Ficha ajustada depois do sim e ficha NOVA, com linha "Substitui" apontando a anterior.
- Conteudo: o modelo `~/.claude/skills/entrevista-campanha/modelo-ficha.md` (cabecalho com cliente, agencia, data e hora do sim, a frase EXATA do sim entre aspas e o status "aprovada, aguardando montagem"), depois a mesma tabela que foi mostrada no chat, sem mudar resposta.
- Conta, Pagina e Instagram pelo NOME. ID so na secao "Nota tecnica" do fim. Nunca chave, token ou senha.
- Sem travessao e sem ponto e virgula, igual a tabela do chat.
- Ficha de cliente com nicho restrito pode citar o nicho no arquivo (e cofre, nao e a Meta), mas a linha "Palavras vetadas na Meta" fica preenchida.
- Depois de gravar, dizer o caminho no chat numa linha. A skill **trafego-meta** le esse arquivo antes de montar e registra o que fez em `01-Clientes/<Cliente>/trafego/decisoes.md`.
