# Cronista de Preparo para Tempestades e Enchentes · ARA 5687

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5687/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5687/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Cronista de Preparo para Tempestades e Enchentes logo">

**Cronista de preparo para tempestades e enchentes com linha do tempo, marcos, anotações e retrospectiva.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Cronista de preparo para tempestades e enchentes com linha do tempo, marcos, anotações e retrospectiva. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Escreva o diário de segurança enquanto está quente: simulados feitos, alarmes testados, quase-acidentes anotados e o conserto que você agradecerá na próxima estação.
- Preparo para tempestade se decide em dia calmo: qual cômodo é o mais seguro, o que vai na mochila de emergência e a rota para o lugar alto conhecida antes de a água subir.
- Progresso é informação, não pressão: uma semana de segurança mais lenta é dado para o plano, e ensaiar com calma vem antes da pressa para o prazo. Em emergência, ligue primeiro para o número local de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, rotinas, saúde ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:56870> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Eventos de segurança a registrar (passos de preparo para tempestades)** = `38.0`
- **Já registradas** = `9.5`
- **Registradas por semana** = `3.0`
- **Semanas da retrospectiva** = `8.0`

Saídas:

- **Falta registrar**: `28.5`
- **Necessário por semana**: `3.56`
- **Projeção de registradas**: `33.5`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara5687 demo
Storm & Flood Preparedness Chronicler
{"agent": "ara5687", "name": "Storm & Flood Preparedness Chronicler", "inputs": [38.0, 9.5, 3.0, 8.0], "result": [28.5, 3.56, 33.5, 25.0]}
$ ./bin/ara5687 calculate 38.0 9.5 3.0 8.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5687","port":56870}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua casa, rotinas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Ensina só prevenção e preparo e não substitui serviços de emergência nem profissionais qualificados. Em emergência, ligue primeiro para o número local de emergência. Preparo para tempestade se decide em dia calmo: qual cômodo é o mais seguro, o que vai na mochila de emergência e a rota para o lugar alto conhecida antes de a água subir.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (56xx · Segurança & Primeiros Socorros, educativo).
