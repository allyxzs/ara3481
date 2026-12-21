# Jardín de sombra · Calculadora de riego · ARA 3481

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Estima el riego de camas de sombra: litros por semana, por planta y en la temporada.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Estima el riego de camas de sombra: litros por semana, por planta y en la temporada. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Riego profundo y menos frecuente vence al rocío diario en la mayoría de las camas.
- La compensación de lluvia es una estimación: toca el suelo antes de saltar el riego.
- El acolchado es agua guardada; cubre el suelo desnudo cuando puedas.
- Regar por la mañana pierde menos por evaporación que al mediodía.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:34810> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Plantas / macetas** = `12.0`
- **Litros por planta por semana** = `2.5`
- **Semanas** = `8.0`
- **Compensación de lluvia (%)** = `10.0`

Salidas:

- **Litros en total**: `216.0`
- **Litros por semana**: `27.0`
- **Litros por planta (temporada)**: `18.0`
- **Promedio de litros por día**: `3.86`

```console
$ ./bin/ara3481 demo
Shade Garden Watering Calculator
{"agent": "ara3481", "name": "Shade Garden Watering Calculator", "inputs": [12.0, 2.5, 8.0, 10.0], "result": [216.0, 27.0, 18.0, 3.86]}
$ ./bin/ara3481 calculate 12.0 2.5 8.0 10.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3481","port":34810}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no recomendación agronómica profesional: espaciado, agua y fechas son estimaciones iniciales para un jardín casero. Suelo, clima, cultivar y plagas lo cambian todo: observa tus plantas, sigue el sobre de semillas y la guía local, y ajusta. Nada aquí sustituye a un agrónomo para cultivo comercial.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
