# Bot SECOP II — Régimen Especial (sin ofertas)

Herramienta de automatización RPA local (**Python + Tkinter + Playwright**) para crear o retomar borradores de procesos en SECOP II a partir de archivos JSON estructurados y carpetas locales de PDFs.

> **Parte 2 de un flujo en dos etapas:** consume directamente el JSON plano de 15 claves generado por `extractor-pdf-secop`.

## El problema (cuello de botella)
Diligenciar manualmente cada borrador en SECOP II implica repetir decenas de clics y transcripciones en múltiples pestañas (Información general, Configuración, Cuestionario y Documentos), aceptar alertas del portal, verificar fuentes presupuestales y cargar anexos — un proceso lento, tedioso y propenso a omisiones cuando hay varios contratos en cola.

## La solución
Una automatización **semiautónoma con supervisión humana (*human-in-the-loop*)** diseñada para ser segura y fácil de operar en Windows:
- **Inicio de sesión manual:** no almacena credenciales; abre el navegador visible (Playwright Chromium) para que el usuario inicie sesión y mantenga control total.
- **Dos modos de entrada:** crear un proceso nuevo o retomar uno existente por número.
- **Flujo guiado por pestañas detectadas dinámicamente:**
  1. **Información general:** referencia, nombre, objeto, UNSPSC, tipo, justificación, duración y fecha.
  2. **Configuración:** respuestas condicionales, destinación, valor base, fuentes presupuestales y verificación en 3 pasadas.
  3. **Cuestionario:** despliegue de secciones y llenado solo de campos vacíos.
  4. **Documentos:** carga opcional de los PDFs desde la carpeta seleccionada.
  5. **Guardado en borrador** para revisión humana antes de cualquier publicación.
- **Trazabilidad y reanudación:** genera `checkpoint_secop.json`, `historial_secop.json`, `reporte_secop.csv` y `diagnostico_secop.json` en la misma carpeta local.

## Enfoque de desarrollo y rol
Construido apoyándome en herramientas de *prompting* y desarrollo asistido por IA. Mi aporte central consistió en **mapear el proceso real de punta a punta, identificar dónde se perdía más tiempo y dónde no conviene automatizar a ciegas (login y revisión final), definir reglas de validación/recuperación ante errores y conectar la extracción documental con la carga en el portal**.

## Uso rápido (Windows)
1. Descomprime el paquete en una carpeta local (requiere Python en el `PATH`).
2. Haz doble clic en **`ejecutar_bot.bat`** (instala `playwright` y verifica Chromium automáticamente).
3. Carga tu archivo JSON de cola y tu carpeta de PDFs en la interfaz, inicia sesión manualmente en el navegador y ejecuta el flujo.

> **Privacidad:** no se guardan credenciales ni se sube al repositorio contratos reales, historiales, reportes ni archivos `cola_secop.json` con datos reales.

## Autor
**Desarrollado por Gonzalo Rugeles Aroca**  
GitHub: [@gra-runtime](https://github.com/gra-runtime)
