# Heat Tags (`elixir-evaluation-microservice`)

Microsserviço em Elixir/Phoenix do NLW Heat (Rocketseat): recebe mensagens
via API, grava no PostgreSQL (Ecto) e, a cada segundo via Quantum (cron),
conta a frequência das palavras das mensagens do dia (`HeatTags.Tags.Count`,
com `Task.async_stream`) — a ideia é gerar as "tags" mais faladas do evento.

## Stack (como está no repo)

- Elixir `~> 1.12` / Phoenix `~> 1.6.2` (API JSON, sem LiveView nas rotas)
- Ecto SQL `~> 3.6` + Postgrex (PostgreSQL)
- Quantum `~> 3.0` (agendador), Swoosh `~> 1.3` (mailer local),
  Phoenix LiveDashboard `~> 0.5` (dev/test), Gettext, Jason, Plug.Cowboy,
  Telemetry

## Como rodar

Pré-requisitos: Elixir/Erlang compatíveis com o `mix.exs` e PostgreSQL local
(credenciais de dev em `config/dev.exs`).

```bash
mix deps.get
mix ecto.setup        # cria o banco, roda migrations e seeds
mix phx.server        # ou: iex -S mix phx.server
```

Servidor em `http://localhost:4000`. Em dev: LiveDashboard em `/dashboard`
e mailbox do Swoosh em `/dev/mailbox`.

Endpoint: `POST /api/message` com os parâmetros da mensagem
(`message`, `username`, `email` — ver `HeatTags.Message.changeset/1`).

Testes: `mix test` (pasta `test/`, com `test/support`).

## Estrutura

```
lib/
  heat_tags/                 # domínio
    application.ex           # árvore de supervisão (Repo, PubSub, Endpoint, Scheduler)
    message.ex               # schema/changeset da mensagem
    messages/                # Create (insere) e Get (mensagens do dia)
    tags/count.ex            # contagem de palavras (job do Quantum)
    repo.ex / mailer.ex / scheduler.ex
  heat_tags_web/             # web (Phoenix)
    router.ex                # POST /api/message (+ dashboard/mailbox em dev)
    controllers/messages_controller.ex
    views/                   # MessagesView, ErrorView
    endpoint.ex / telemetry.ex / gettext.ex
config/                      # config.exs (job do Quantum), dev/test/prod/runtime
priv/repo/migrations/        # create_messages
test/
```

## Status e plano de atualização

Projeto de estudo parado desde o NLW Heat (2021). Em 2026-12-21 este README
foi completado a partir do código real, mas as dependências **não** foram
atualizadas: o ambiente de atualização não tem Elixir/Erlang instalado,
então não há como compilar/testar (`mix test`) uma migração com segurança.

Plano sugerido (com Elixir atual instalado):

1. Atualizar Elixir/OTP e o requisito no `mix.exs` (`~> 1.12` → versão atual).
2. Phoenix 1.6 → 1.7/1.8: `mix phx.new` de referência para diff de
   `endpoint.ex`/`router.ex`, views → controllers com JSON modules
   (`*_json.ex`), LiveDashboard atual, remoção do `compilers: [:gettext]`
   (Gettext novo usa backend).
3. Ecto SQL 3.6 → 3.12+, Postgrex, Swoosh, Quantum, Telemetry nas versões
   atuais (`mix deps.update --all` após ajustar os constraints).
4. Rodar `mix test` e `mix ecto.setup` contra um PostgreSQL local antes de
   mergear; revisar `config/runtime.exs` (segredos só via ambiente).
