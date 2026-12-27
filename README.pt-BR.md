# Organizador de Minimalismo Aplicado · ARA 4981

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4981/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4981/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Minimalismo Aplicado logo">

**Organizador de minimalismo aplicado com fichas, coleções, registros e divisão de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Organizador de minimalismo aplicado com fichas, coleções, registros e divisão de responsabilidades. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Tudo na sua prateleira: etiquete materiais, retalhos e ferragens uma vez e a preparação para de comer a primeira meia hora na bancada.
- Minimalismo é edição, não vazio: remova até quebrar, devolva uma coisa e dê ao que resta espaço, luz e um motivo.
- Progresso é informação, não pressão: uma semana de oficina mais lenta é dado para o plano, e o tempo de cura e o descanso de mãos e olhos vêm antes da pressa para a entrega.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, suas plantas, suas fotos da casa ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:49810> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Itens a organizar (cantos minimalistas)** = `28.0`
- **Já organizados** = `7.0`
- **Organizados por semana** = `2.0`
- **Semanas disponíveis** = `7.0`

Saídas:

- **Falta organizar**: `21.0`
- **Necessário por semana**: `3.0`
- **Projeção de organizados**: `21.0`
- **Progresso até aqui (%)**: `25.0`

```console
$ ./bin/ara4981 demo
Applied Minimalism Organizer
{"agent": "ara4981", "name": "Applied Minimalism Organizer", "inputs": [28.0, 7.0, 2.0, 7.0], "result": [21.0, 3.0, 21.0, 25.0]}
$ ./bin/ara4981 calculate 28.0 7.0 2.0 7.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara4981","port":49810}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas plantas e fotos da casa nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho, e plantas e fotos da casa ficam só neste aparelho. Respeite direitos autorais de design; use plantas comerciais sob a licença delas. Estrutura, elétrica e gás são trabalho de profissionais habilitados. Minimalismo é edição, não vazio: remova até quebrar, devolva uma coisa e dê ao que resta espaço, luz e um motivo.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (49xx · Design, Objetos & Interiores).
