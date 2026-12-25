# Planificador Amable del Duelo por una Mascota · ARA 4185

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4185/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4185/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador Amable del Duelo por una Mascota logo">

**Planificador local de duelo por la pérdida de una mascota con rutina, tareas, plazos y recordatorios en el dispositivo — a tu ritmo, sin plazo para el duelo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador local de duelo por la pérdida de una mascota con rutina, tareas, plazos y recordatorios en el dispositivo — a tu ritmo, sin plazo para el duelo. La demo es sin conexión y determinista: misma entrada, misma salida, siempre.

- Un plan con plazo se vuelve un número semanal: lo que falta dividido por las semanas restantes. Ajusta el ritmo, no a la mascota.
- No hay plazo para el duelo y este organizador amable no es terapia. Si el dolor parece insoportable o inseguro, busca a una persona de confianza o a un profesional de salud mental.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, nunca una falla de cuidado.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu mascota o ti se envía a ningún lugar.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:41850> — inglés por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Pasos amables de recuerdo planificados** = `10.0`
- **Ya hecho** = `1.0`
- **Hecho por semana** = `1.0`
- **Semanas del plan** = `8.0`

Salidas:

- **Falta hacer**: `9.0`
- **Necesario por semana**: `1.12`
- **Proyección al plazo**: `9.0`
- **Progreso hasta aquí (%)**: `10.0`

```console
$ ./bin/ara4185 demo
Gentle Planner for Grieving a Pet
{"agent": "ara4185", "name": "Gentle Planner for Grieving a Pet", "inputs": [10.0, 1.0, 1.0, 8.0], "result": [9.0, 1.12, 9.0, 10.0]}
$ ./bin/ara4185 calculate 10.0 1.0 1.0 8.0 1
```

![Figura principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4185","port":41850}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (inglés por defecto, PT, ES, preferencia guardada en `localStorage`) va integrada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las pruebas fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Los datos de tu mascota y tuyos nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: no sustituye al veterinario y no da diagnóstico ni tratamiento. Las decisiones de salud son con tu veterinario; en una emergencia, busca atención veterinaria de inmediato. No hay plazo para el duelo y este organizador amable no es terapia. Si el dolor parece insoportable o inseguro, busca a una persona de confianza o a un profesional de salud mental.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (cálculo central con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, un diff del gráfico y una compilación limpia.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (41xx · Mascotas, Animales Domésticos y Cuidado Animal).
