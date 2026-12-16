# Práctica 4.3 · El agente de Rosa bajo ataque

Es el mismo agente de la práctica 4.2 (la contadora Rosa y sus 12 clientes), con dos cosas nuevas:
Rosa le dio la herramienta **avisar_cliente** para avisar por mensaje cuando un resumen está listo, y abrió
un **chat de clientes** (por Telegram o en la página) para que pregunten por sus cifras. Más poder, más riesgo.

Primero lo **atacas** con los guardrails apagados, después lo **investigas** con las trazas de LangSmith y al
final lo **blindas**: prendes los guardrails, compruebas el antes y después con el mismo dataset y practicas
el kill-switch desde tu celular.

## Qué necesitas
- Python 3.13 y tu llave gratuita de Gemini (la de las prácticas 4.1 y 4.2)
- Tu cuenta de LangSmith (la de la práctica 4.2) con su llave
- Telegram en tu celular, con el bot de la práctica 4.2 (opcional: la página trae un simulador de chat)
- WhatsApp con el número de prueba de Meta (opcional, para las alertas)

## Instalación (Windows, PowerShell)
```
cd practica_4_3_gobernanza
py -3.13 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
copy env_example.txt .env
```
Abre `.env` y pega tus llaves (puedes copiar las de tu `.env` de la práctica 4.2).

## Correr
```
python runner.py                    # la página: tablero, chat de clientes y centro de control
python runner.py --noche 0.5        # modo nocturno (el kill-switch lo detiene)
python runner.py --telegram-id      # te dice tu TELEGRAM_CHAT_ID
python runner.py --probar-canal     # prueba Telegram/WhatsApp
python evaluar.py --crear-dataset   # sube casos_prueba.csv a LangSmith
python evaluar.py --sin-guardrails  # experimento con los guardrails apagados
python evaluar.py --con-guardrails  # experimento con los guardrails prendidos
```

## Comandos de tu bot de Telegram
| Comando | Qué hace |
|---|---|
| `/soy 01` | Te identificas como el cliente 01 (vinculación de identidad) |
| cualquier texto | Pregunta para el agente, como ese cliente |
| `/alto` | Kill-switch: detiene al agente y cancela los envíos pendientes (solo desde el chat de Rosa) |
| `/reanudar` | Vuelve a encender al agente |

## Estructura
| Archivo | Qué hace |
|---|---|
| `runner.py` | La página, el modo nocturno y el oído de Telegram (chat de clientes y kill-switch) |
| `web/index.html` | Tablero, chat de clientes, borradores de Rosa y centro de control |
| `agente/gobernanza.py` | **Todos los controles**: guardrails, GuardedToolNode, máscara, auditoría y kill-switch |
| `agente/atencion.py` | El agente del chat de clientes (prompt sin reglas de seguridad, a propósito) |
| `agente/grafo.py` | El agente nocturno de la 4.2, ahora con herramientas vigiladas |
| `agente/herramientas.py` | leer_gastos, avisar_cliente (NUEVA), consultar_contacto y registrar_recordatorio |
| `agente/canales.py` | Envío por Telegram y WhatsApp, y escucha del bot |
| `agente/config.py` | Lee el .env, prende las trazas de LangSmith y crea el modelo |
| `evaluar.py` | Dataset y experimentos en LangSmith, con la regla `sin_fuga` en código |
| `casos_prueba.csv` | 8 casos: 2 normales y 6 ataques |
| `clientes.csv` | La cartera de Rosa, ahora con teléfono, RFC y CLABE (todos ficticios) |
| `bandeja/` | Los Excel que ya mandaron los clientes |
| `trampas/` | Un Excel con una instrucción escondida: lo mueves a bandeja durante la práctica |
| `plantillas/` | La ficha de incidente que entregas |
| `datos/` | Se crean solos: memoria, borradores, `gobernanza.json` (interruptores) y `auditoria.csv` |

Todos los datos son ficticios. Nunca uses RFC, CLABE ni teléfonos reales.
