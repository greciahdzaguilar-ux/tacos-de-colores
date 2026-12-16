# Práctica 5.3 · Escriba soberano: control real sobre un agente local

Introducción a la IA Agéntica · INFOTEC | Intel · Unidad 5 · Tema 5.3 Agente local soberano

Requisito: haber terminado la Práctica 0 (estado LISTO) y la Práctica 5.1-5.2.
Descomprime esta carpeta dentro de `C:\IA\unidad5`. Abre PowerShell aquí y activa el entorno:

```powershell
cd C:\IA\unidad5\practica_5_3
..\.venv\Scripts\activate
```

| Bloque | Comandos |
|---|---|
| 1 Flujo de datos | `python mapa_datos.py` |
| 2 Inventario de activos | `python inventario.py` |
| 3 Skills | `python validar_skills.py` · `python validar_skills.py --elegir "tu pregunta"` · `python agente_soberano.py` |
| 4 Exposición de red | `python revisar_red.py` · `python auditoria.py` |
| 5 Políticas como configuración | `python politica.py` · `python politica.py --firmar "Tu nombre"` |
| 6 Empaquetar y probar | `python empaquetar.py` · `python prueba_soberania.py` |

Si te atoras con la terminal, la carpeta `atajos\` trae un `PASO_N.bat` por paso.

Qué hay en la carpeta:

| Archivo o carpeta | Para qué sirve |
|---|---|
| `agente_soberano.py` | Escriba con política, skills, aprobación humana y bitácora |
| `politica\politica.yaml` | Reglas fijas y ajustables del agente, y dueños de los activos |
| `politica\politica.lock` | Firma de la sección fija |
| `skills\` | Skills aprobadas, por categoría |
| `skills_por_revisar\` | Skills que todavía no se cargan (y la plantilla para crear la tuya) |
| `herramientas.py` · `red.py` | Herramientas del agente y salida a red controlada |
| `motor.py` | OpenVINO GenAI u OVMS, igual que en la 5.1-5.2 |
| `expedientes\` | Documentos ficticios de la Notaría 23 |

Todo lo que entregas queda en `evidencias\`. El paquete queda en `dist\`.
