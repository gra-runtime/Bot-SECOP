# Bot SECOP II — Régimen Especial (sin ofertas)

Herramienta de automatización RPA local (**Python + Tkinter + Playwright**) para crear o retomar borradores de procesos de **Régimen Especial (sin ofertas)** en SECOP II a partir de una cola JSON estructurada y una carpeta local de PDFs.

> **Parte 2 de un flujo en dos etapas:** consume directamente el JSON plano de 15 claves generado por **`extractor-pdf-secop`**, cerrando el ciclo desde el expediente escaneado hasta el borrador listo para revisión en SECOP II.

---

## El problema (cuello de botella)

Diligenciar manualmente cada borrador en SECOP II implica repetir decenas de clics, búsquedas y transcripciones a través de cuatro secciones distintas (Información general, Configuración, Cuestionario y Documentos), aceptar alertas del portal, manejar menús autocompletables, verificar fuentes presupuestales y cargar anexos. Cuando se manejan múltiples procesos seguidos, el trabajo manual consume horas y multiplica el riesgo de omitir campos o cometer errores de digitación.

---

## Cómo funciona (diagrama de flujo)

```mermaid
flowchart TD
  A[GUI app_bot_secop.py: carga JSON + carpeta PDFs + flags] --> B[Playwright Chromium visible: inicio de sesión manual en SECOP II]
  B --> C{Modo de entrada}
  C -->|Nuevo| D[Procesos → Tipos de proceso → crear proceso]
  C -->|Retomar por número| E[Procesos de la Entidad Estatal → buscar → aceptar alerta 6 meses → abrir enlace]
  D --> F[detect_active_secop_tab]
  E --> F
  F -->|info_general| G[4.1 Información general: ref, nombre, objeto, UNSPSC, PAA=No, tipo, justificación, duración, fecha, publicitario=No]
  G --> H[Continuar → Modal PAA: No + PAA EN ACTUALIZACION + Confirmar]
  H --> I
  F -->|configuracion| I[4.2 Configuración: checks normativos=No, destinación=Funcionamiento, fechas, valor base, 5 fuentes=No, Otros Recursos=Sí + valor exacto, verificación 3 pasadas, Guardar]
  I --> J
  F -->|cuestionario| J[4.3 Cuestionario: captura colapsado → clic + anclado → captura desplegado → llena solo vacíos → Guardar]
  J --> K
  F -->|documentos| K[4.4 Documentos PDF: carga opcional desde carpeta local]
  K --> L[Guardado final en borrador → checkpoint + historial + reporte CSV + diagnóstico JSON]
```

---

## Funciones principales

### Interfaz local de escritorio (`app_bot_secop.py`)
- **Ventana nativa en Python + Tkinter** (sin servidor local, sin HTML y sin necesidad de PyInstaller ni `.exe`).
- **Ejecución sin congelar la interfaz:** el motor Playwright corre en un hilo `threading.Thread(..., daemon=True)`.
- **Gestión de entradas y banderas:** carga automática de `cola_secop.json` si existe (reemplazable desde la GUI), selector de carpeta de PDFs (detecta automáticamente `Downloads` / `Descargas` si no existe `DEFAULT_PDF_DIR`), opciones de ejecución, tabla de procesos, historial y botón **Iniciar**.
- **Compatibilidad con Windows:** lectura segura en `utf-8-sig` (evita errores con BOM de archivos editados en Excel/Windows) y rutas relativas con `Path`.

### Motor RPA (`bot_secop.py`) con Playwright (`sync_api`)
- **Navegador visible y controlado:** Chromium en modo visible (`headless=False`, `slow_mo=120`, `--start-maximized`, `no_viewport=True`) para poder supervisar cada paso en tiempo real.
- **Doble modo de entrada:**
  - **Nuevo:** navega desde *Procesos → Tipos de proceso* e inicia un borrador nuevo (`#btnCreateProcedureButton12`).
  - **Retomar por número:** busca en *Procesos de la Entidad Estatal*, gestiona la alerta de 6 meses, selecciona el registro y abre el borrador.
- **Detección inteligente de pestaña (`detect_active_secop_tab`):** reconoce en qué sección está el proceso para continuar desde ese punto sin reiniciar todo el flujo.
- **4.1 Información general:** llena referencia, nombre, descripción (`objeto`), código UNSPSC mediante teclado (`ArrowDown + Enter`), `PAA = No`, tipo (*Prestación de servicios*), justificación (*Regla aplicable*), duración en días, fecha opcional y `publicitario = No`. Luego pulsa continuar (`#tbToolBarPlaceHolder_btnApproveDossier`) y resuelve el modal de PAA (`No` + `PAA EN ACTUALIZACION` + Confirmar).
- **4.2 Configuración:** marca como `No` los checks normativos (Documentos Tipo, Decreto 248, Sentencia T-302, Acuerdo de Paz), selecciona destinación (`Funcionamiento`), completa fechas si están vacías, ingresa valor base, marca 5 fuentes como `No`, habilita `Otros Recursos = Sí` con el valor exacto, ejecuta **verificación en 3 pasadas** y guarda.
- **4.3 Cuestionario:** toma captura del estado colapsado, expande el bloque anclado al control correspondiente (`incQuestionnaireCO1_OTLN_*_Check`), toma captura desplegado, llena **únicamente los campos vacíos** (UNSPSC, descripción, cantidad, precio y unidad) para no sobrescribir datos previos y guarda.
- **4.4 Documentos PDF:** si no se omitió la carga, sube los archivos PDF correspondientes mediante `input file` o el botón de carga del portal (`#incContractDocumentsbtnUploadDocumentGen`).
- **Guardado seguro en borrador:** ejecuta el guardado superior (`#btnSaveProcedureTop`) y deja el proceso en borrador para revisión humana antes de cualquier publicación.

### Trazabilidad, reanudación y seguridad (*human-in-the-loop*)
- **Sin credenciales almacenadas:** el inicio de sesión en SECOP II es siempre manual en el navegador abierto por Playwright.
- **Persistencia local automática:** guarda el avance en `checkpoint_secop.json` (para retomar), registro acumulado en `historial_secop.json`, resumen tabular en `reporte_secop.csv` (con respaldo automático si cambia el formato) y traza técnica/errores en `diagnostico_secop.json`.

### Web generadora (empaquetado 1 clic)
- Interfaz web en **React / Vite + JSZip** que genera en el navegador un paquete `.zip` plano (`bot_secop_regimen_especial_YYYY-MM-DD.zip`) listo para descomprimir y ejecutar en Windows con `ejecutar_bot.bat`.

---

## Enfoque de desarrollo

Este proyecto fue desarrollado apoyándome en herramientas de programación asistida y *prompting*.

1. **Mapeo del árbol real de rutas y reglas (`arbol_rutas_secop.json`):** identifiqué cada pestaña, alerta, modal, campo condicional y dependencia del formulario de SECOP II para que el bot no trabajara a ciegas ni dependiera de un flujo rígido.
2. **Ingeniería del recorrido frente a fallos del portal:** fui resolviendo problemas reales que aparecen al automatizar SECOP II (selección de UNSPSC por teclado, alerta de 6 meses, secciones colapsables del cuestionario sin sobrescribir campos ya cargados, verificación triple del valor presupuestal y capturas antes/después para auditar qué hizo el bot).
3. **Resiliencia operativa:** incorporé `detect_active_secop_tab` y `checkpoint_secop.json` para poder retomar procesos interrumpidos sin perder el avance.
4. **Criterio de seguridad (*human-in-the-loop*):** definí deliberadamente qué **no** debía automatizarse — el inicio de sesión y la publicación final — para mantener control humano en los puntos críticos de contratación estatal.
5. **Integración en ecosistema:** alineé la entrada del bot con la salida JSON de 15 claves de **`extractor-pdf-secop`** para eliminar la transcripción manual de principio a fin.

---

## Árbol del proyecto (estructura plana del paquete `.zip`)

```text
bot_secop_regimen_especial_YYYY-MM-DD/
├── ejecutar_bot.bat          # Lanzador 1 clic en Windows (instala playwright/Chromium + abre GUI)
├── requirements.txt          # Única dependencia externa: playwright>=1.49.0
├── app_bot_secop.py          # Interfaz nativa Tkinter (archivos, opciones, tabla, historial, Iniciar)
├── bot_secop.py              # Motor Playwright (importado como módulo por app_bot_secop.py)
├── cola_secop.json           # Datos/cola inicial exportados desde la web
├── arbol_rutas_secop.json    # Mapa estático de rutas, secciones y reglas del flujo
└── README.md                 # Instrucciones rápidas

# Generados automáticamente en ejecución (en la misma carpeta raíz):
├── checkpoint_secop.json     # Avance para retomar procesos interrumpidos
├── historial_secop.json      # Historial de ejecuciones realizadas
├── reporte_secop.csv         # Reporte tabular de resultados (utf-8-sig)
└── diagnostico_secop.json    # Traza detallada y registro de errores
```

---

## Uso rápido (Windows)

1. Descomprime el paquete en una carpeta local (requiere **Python** instalado en el `PATH`).
2. Haz doble clic en **`ejecutar_bot.bat`** — instala/verifica automáticamente `playwright>=1.49.0` y Chromium, y abre **`app_bot_secop.py`**.
3. Verifica o carga tu archivo JSON de cola y tu carpeta de PDFs, elige las opciones necesarias y pulsa **Iniciar**.
4. Inicia sesión manualmente en la ventana de Chromium que abre Playwright y supervisa el flujo hasta el guardado en borrador.

> **Privacidad y seguridad:** este repositorio no almacena credenciales, contratos reales ni datos de terceros. No subas `cola_secop.json`, `checkpoint_secop.json`, `historial_secop.json`, `reporte_secop.csv` ni `diagnostico_secop.json` con información real.

---

## Autor

**Desarrollado por Gonzalo Rugeles Aroca**  
GitHub: [@gra-runtime](https://github.com/gra-runtime)
