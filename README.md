# DS2 Online Revival

Projeto independente para pesquisar e reconstruir serviços online de **Dark Souls II (Xbox 360)** em consoles Xbox 360 RGH.

> Estado atual: pesquisa e infraestrutura inicial. O plugin presente é somente um stub de diagnóstico para validar compilação/carregamento pelo DashLaunch. Ainda não restaura o online, não possui hooks de rede e não confirma compatibilidade de protocolo.

## Objetivo

Reconstruir, com base no protocolo realmente utilizado pelo jogo de Xbox 360, os serviços de presença, mensagens, fantasmas/manchas de sangue, matchmaking, cooperação, invasões e duelos.

## Pesquisa e arquitetura

- [Xbox 360 protocol research](docs/XBOX360_PROTOCOL_RESEARCH.md) — fatos confirmados e lacunas.
- [Xbox 360 message-symbol inventory](docs/X360_MESSAGE_INVENTORY.md) — inventário dos símbolos protobuf e APIs de rede identificados na extração de strings do executável; não contém ainda os campos protobuf nem framing de pacotes.
- [Build identification](docs/BUILD_IDENTIFICATION.md) — identidade da cópia Xbox 360.
- [Service architecture](docs/SERVICE_ARCHITECTURE.md) — componentes e critérios para cada recurso.
- [Protocol evidence workspace](protocol/README.md) — regras e modelo para registrar capturas.
- [Passive capture procedure](docs/CAPTURE_PROCEDURE.md) — sequência de captura controlada.
- [Router capture options](docs/ROUTER_CAPTURE_OPTIONS.md) — opções de captura pela rede existente.

A arquitetura é condicionada a evidências: nenhum endpoint, porta ou formato de pacote será inventado.

**Importante:** projetos de servidor para PC/Scholar of the First Sin não provam compatibilidade com o executável original de Xbox 360. Hostnames, portas, formatos e offsets encontrados em pesquisas de PC não serão reutilizados no plugin sem confirmação por captura/análise da versão de Xbox 360.

## Estrutura

- `plugin/plugin.c` — entrada C compilada pelo CMake/XSDK no workflow atual; permanece apenas diagnóstico, sem hooks ou redirecionamento.
- `plugin/ds2_plugin.cpp` — stub C++ legado, não é a fonte usada pelo CMake atual.
- `server/message-store.mjs` — modelo interno para publicação, consulta, avaliação e expiração de mensagens; ainda não é uma API compatível com o protocolo do jogo.
- `server/message-api.mjs` — API HTTP local de desenvolvimento, limitada a loopback quando iniciada por `listenLocal`; não é o protocolo do Xbox 360.
- `server/message-store.test.mjs` — testes automatizados do modelo de mensagens.
- `server/presence-store.mjs` — registro interno de presença com heartbeat, TTL e filtro por mundo/área.
- `server/presence-store.test.mjs` — testes automatizados do modelo de presença.
- `server/sign-store.mjs` — registro interno temporário de sinais para coop, invasão e duelo.
- `server/sign-store.test.mjs` — testes automatizados do registro de sinais.
- `server/world-event-store.mjs` — armazenamento interno temporário de eventos de manchas de sangue e shades.
- `server/world-event-store.test.mjs` — testes automatizados do registro de eventos.
- `server/protocol-observations.mjs` — validação estrutural do CSV de evidências de protocolo.
- `server/protocol-observations.test.mjs` — testes do validador de observações.
- `server/message-api.test.mjs` — testes HTTP de saúde, publicação, consulta, avaliação, JSON inválido e rota inexistente.
- `.github/workflows/server-tests.yml` — CI independente do XDK para executar os testes Node.js.
- `protocol/` — documentação de formatos e fluxos observados.
- `docs/` — pesquisa, compatibilidade e instalação.
- `tests/` — testes automatizados.
- `.github/workflows/xsdk-build.yml` — compila a toolchain XSDK fixada por commit, reutiliza cache do compilador e tenta gerar o XEX no GitHub Actions.
- `CMakeLists.txt` — configura o plugin usando `xsdk_add_plugin`.

## Compilação do plugin

O workflow atual usa o projeto **XSDK** (não o XDK oficial) em Linux no GitHub Actions. A revisão do XSDK é fixada por commit e a toolchain PowerPC é armazenada no cache do Actions.

**Limite atual:** um build bem-sucedido do stub não significa que o online foi restaurado. O plugin ainda não implementa hooks de rede, redirecionamento, handshake ou autenticação. Não há beta online funcional confirmada no console.
