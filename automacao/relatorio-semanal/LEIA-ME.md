# Relatório semanal por e-mail

Toda **sexta às 16h30 (Brasília)** o GitHub dispara `relatorio-semanal.mjs`, que gera tudo e **envia o e-mail às 16h45** (espera dentro da execução; a folga de 15 minutos absorve pequenos atrasos do GitHub). O e-mail traz no rodapé o aviso "E-mail automático, enviado toda sexta às 16:45h...". Para mudar o horário: o `cron` do workflow e `HORA_ENVIO` no script. Se o GitHub atrasar o disparo e passar das 20h, o robô **não envia** e a execução termina com erro explicando o motivo. Execuções à mão (Run workflow) enviam na hora. O robô:

1. **Atualiza os dados com o Tiny**, um sistema de cada vez (todos usam o mesmo token do Tiny):
   notas da Expedição (últimos 14 dias, as 3 filiais), baixa automática das caixas da SP (hoje e 2 dias anteriores)
   e pedidos da Separação (hoje e ontem, uma chamada por dia, com pausa entre elas por causa do limite da API do Tiny).
2. **Gera os PDFs** abrindo os painéis publicados num navegador sem tela, escolhendo "últimos 7 dias" e clicando nos
   mesmos botões "Relatório PDF" de sempre. Expedição e Separação saem **separadas por filial** (SP, SUL e Comp Trade, 6 PDFs) e Controle de Caixas e Insumos sai para SP e Comp Trade (2 PDFs): **8 PDFs no total**.
3. **Envia um e-mail só** com os PDFs anexados, pela conta Gmail da empresa.

Se uma atualização do Tiny falhar, os relatórios saem mesmo assim e o e-mail traz um bloco "Atenção" dizendo o que pode estar
desatualizado. Os PDFs só ficam guardados (1 dia, aba Actions > execução > Artifacts) se você marcar "guardar_pdfs" ao rodar à mão; como o repositório é público, nas execuções de sexta nada fica guardado. O log mostra os destinatários com o endereço parcialmente escondido (ru***@dominio).

## Configuração (uma vez só, no GitHub: Settings > Secrets and variables > Actions)

**Secrets** (aba "Secrets"):

| Nome | O que é |
|---|---|
| `GMAIL_USER` | o endereço Gmail/Workspace que envia |
| `GMAIL_APP_PASSWORD` | "senha de aplicativo" criada em `myaccount.google.com/apppasswords` (16 letras, sem espaços) |

**Variables** (aba "Variables"):

| Nome | O que é |
|---|---|
| `RELATORIO_DESTINOS` | e-mails que recebem toda sexta, separados por vírgula (direção, financeiro e qualidade) |
| `RELATORIO_COPIA` | e-mails em cópia (Cc), separados por vírgula (opcional; não vai nos envios de teste) |
| `RELATORIO_TESTE_DESTINO` | e-mail que recebe o envio de teste |

## Testar

Actions > "Relatório semanal por e-mail" > **Run workflow**. Com a caixa "teste" marcada (padrão), o e-mail vai
só para `RELATORIO_TESTE_DESTINO`, com `[TESTE]` no assunto. Desmarque a caixa para enviar a todos na hora.
A execução agendada de sexta sempre envia a todos.

## Disparo pontual (cron-job.org) e trava contra duplicidade

O agendador do GitHub **não garante horário** (já atrasou 6 horas). Por isso o disparo principal é um serviço externo gratuito (cron-job.org) que, toda sexta às 16h30 (fuso America/Sao_Paulo), faz um `POST` em
`https://api.github.com/repos/ronaldo640/painel-paulicomp/actions/workflows/relatorio-semanal.yml/dispatches`
com o cabeçalho `Authorization: Bearer <token>` (token fine-grained só deste repositório, permissão **Actions: leitura e escrita**, validade 1 ano; **renovar antes de vencer**), `Accept: application/vnd.github+json` e o corpo
`{"ref":"main","inputs":{"teste":"false","automatico":"true"}}`.

O cron do GitHub continua como **reserva**. Se os dois rodarem, só um e-mail sai: numa execução automática o robô olha as execuções de hoje (o título "ENVIO REAL" vem do `run-name`) e, se já houver um envio real mais antigo em andamento ou concluído, não envia de novo. Execução à mão nunca é barrada.

## Observações

- O horário no GitHub é em UTC (`30 19 * * 5` = 16h30 de Brasília). O GitHub pode atrasar execuções agendadas (em 27/11/2026 atrasou 6 horas, por isso o disparo sai 15 minutos antes do envio). Os dados do Tiny são os de ~16h35; pedidos feitos depois disso entram só na semana seguinte.
- No Controle de Caixas, o ranking e a "Referência" do relatório seguem os últimos 7 dias; a tabela de modelos e os
  insumos continuam com a janela de 30 dias, que é a base do ponto de reposição.
- Para mudar quem recebe, edite `RELATORIO_DESTINOS`. Para trocar o dia ou a hora, edite o `cron` em
  `.github/workflows/relatorio-semanal.yml`.
- Se a senha de aplicativo for revogada ou trocada, atualize o secret `GMAIL_APP_PASSWORD`.
