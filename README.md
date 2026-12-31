# Bot Local SECOP II — Régimen Especial (sin ofertas)

Aplicación de escritorio en Python (Tkinter + Playwright) para automatizar la carga de borradores y modificatorios de contratos en **SECOP II — Régimen especial (sin ofertas)** de forma 100% local en Windows, con **inicio de sesión manual**, **aviso obligatorio de seguridad antes de iniciar** y **supervisión humana**.

> **Seguridad y cumplimiento normativo:** consulta el documento dedicado [**`SEGURIDAD.md`**](./SEGURIDAD.md) para revisar en detalle los controles técnicos, las 6 indicaciones obligatorias y su alineación con las normas colombianas aplicables (Ley 1581 de 2012, Ley 1712 de 2014, Ley 80 de 1993, Ley 1150 de 2007, Decreto 1082 de 2015, Ley 527 de 1999 y Ley 1273 de 2009).

---

## Tabla de contenido

1. [Requisitos previos](#requisitos-previos)
2. [Contenido del paquete](#contenido-del-paquete)
3. [Instalación y ejecución rápida](#instalación-y-ejecución-rápida)
4. [Barra de herramientas y pestañas](#barra-de-herramientas-y-pestañas)
5. [Modos de operación](#modos-de-operación)
6. [Confirmación obligatoria antes de iniciar](#confirmación-obligatoria-antes-de-iniciar)
7. [Archivos generados localmente](#archivos-generados-localmente)
8. [Generar ejecutable (.exe) para compartir](#generar-ejecutable-exe-para-compartir)
9. [Solución de problemas](#solución-de-problemas)
10. [Seguridad y marco legal](#seguridad-y-marco-legal)
11. [Soporte técnico y contacto](#soporte-técnico-y-contacto)

---

## Requisitos previos

- **Sistema operativo:** Windows 10 u 11.
- **Python:** versión **3.10 o superior** (incluye `tkinter`), solo necesario para ejecutar desde código o compilar el `.exe`. Asegúrate de marcar *«Add Python to PATH»* durante la instalación.
- **Navegador:** Chromium de Playwright, o **Microsoft Edge / Google Chrome** instalado en Windows (detección automática en caso de no encontrar Chromium).
- **Cuenta autorizada en SECOP II** (el inicio de sesión siempre se realiza manualmente).

---

## Contenido del paquete

| Archivo | Función |
| --- | --- |
| `ejecutar_bot.bat` | Lanzador en un clic para Windows: verifica/instala dependencias, descarga Chromium y abre la interfaz gráfica. |
| `generar_ejecutable.bat` | Compilador en un clic para Windows: genera **`dist\Bot_SECOP_II.exe`** con PyInstaller para compartir el bot sin entregar archivos `.py`. |
| `app_bot_secop.py` | Ventana principal de escritorio (Tkinter) con diseño limpio estándar en fondo blanco, botón **Ayuda y seguridad**, confirmación obligatoria previa al inicio, historial y registro en vivo. |
| `bot_secop.py` | Motor de automatización Playwright con soporte para iframes y modales VORTAL, flujo bilingüe (ES/EN), detección automática de Edge/Chrome, reintentos, historial y diagnóstico. |
| `cola_secop.json` | Cola inicial de expedientes exportada desde la aplicación web (puedes reemplazarla desde el botón **Cargar archivo JSON**). |
| `arbol_rutas_secop.json` | Mapa de referencia de etapas, rutas y selectores de SECOP II. |
| `requirements.txt` | Dependencia mínima de Python (`playwright>=1.49.0`). |
| `SEGURIDAD.md` | Documento independiente de seguridad, privacidad, las 6 indicaciones obligatorias y referencia normativa colombiana. |
| `README.md` | Esta documentación general. |

---

## Instalación y ejecución rápida

1. **Descomprime** el paquete ZIP en una carpeta local (por ejemplo, `C:\bot_secop`).
2. Haz doble clic en **`ejecutar_bot.bat`** (o abre `Bot_SECOP_II.exe` si ya compilaste el ejecutable).
3. En la ventana **Bot Local SECOP II — Régimen Especial**:
   - Pulsa **Cargar archivo JSON** para seleccionar tu cola de contratos (si existe `cola_secop.json` en la misma carpeta, se carga automáticamente).
   - Ten en cuenta que la configuración exportada tiene **omitir carga del PDF anexo (solo prueba)** activada.
   - Marca el modo que corresponda (consulta [Modos de operación](#modos-de-operación)).
   - Pulsa **▶ Iniciar bot en SECOP II**.
4. **Lee y confirma** el recuadro de **Indicaciones de seguridad** (marca la casilla de compromiso para habilitar **Aceptar y continuar**).
5. Se abrirá el navegador: **inicia sesión manualmente** con tu usuario y contraseña y selecciona la entidad/perfil correspondiente.
6. Cuando el bot detecte el Escritorio de SECOP II, procesará la cola automáticamente y cerrará la sesión del navegador al finalizar.

---

## Barra de herramientas y pestañas

### Botones superiores
- **Cargar archivo JSON:** importa cualquier cola de expedientes en formato JSON.
- **Elegir carpeta PDFs:** selecciona la carpeta local donde se encuentran los expedientes PDF.
- **Abrir diagnóstico:** abre `diagnostico_secop.json` para revisión técnica cuando exista.
- **Ayuda y seguridad:** abre una ventana con las indicaciones de uso, las 6 indicaciones de seguridad en recuadros blancos estándar y el contacto de soporte (`gonzalo.ra2@protonmail.com`).
- **▶ Iniciar bot en SECOP II:** abre el aviso obligatorio de seguridad antes de arrancar la automatización.

### Pestañas principales
- **Cola actual:** muestra la tabla de expedientes cargados desde el archivo JSON.
- **Historial (N):** conserva el estado de cada proceso trabajado en el equipo:
  - **Verde — `Proceso guardado`:** borrador o modificatorio guardado y confirmado.
  - **Amarillo — `Proceso en edición`:** proceso iniciado o pendiente de cierre/revisión.
- **Seguridad y soporte:** resumen con tarjetas en fondo blanco estándar, reglas de operación segura y datos de soporte.
- **Registro en vivo (panel inferior):** seguimiento paso a paso de la ejecución.

---

## Modos de operación

| Modo | Cómo activarlo | Qué hace el bot |
| --- | --- | --- |
| **Crear proceso nuevo** *(por defecto)* | Ninguna casilla marcada | Crea el proceso en SECOP II, diligencia formulario, configuración, cuestionario, selecciona o crea el contratista, anexa el PDF y guarda únicamente como **borrador** hasta confirmar *«proceso guardado con éxito»*. Deja *«¿Es una adquisición del PAA?»* en **No** para que el usuario la valide manualmente antes de publicar. |
| **Retomar por número de contrato** | Marcar **Retomar por número de contrato** | Busca el borrador existente en *Procesos de la Entidad Estatal* para continuar su diligenciamiento sin duplicarlo. |
| **Modo modificatorio** | Marcar **Modo modificatorio (contratos ya creados)** | Entra a *Procesos de la Entidad Estatal → Mis procesos → Todos*, busca el contrato, abre *Detalle → Modificaciones / Adendas → Crear*, registra la justificación `SE ANEXAN DOCUMENTOS DEL PROCESO`, configura *Only Give Publicity? = Sí*, selecciona o crea el contratista, ajusta *Budget Settings* (*Own Resources = Sí* con el valor del contrato, resto en *No*), confirma y cierra, anexa el expediente PDF desde *Editar Documentos del Proceso* y guarda con **Realizar modificación**. |

> **Nota:** las casillas *Retomar por número de contrato* y *Modo modificatorio (contratos ya creados)* son excluyentes entre sí.

---

## Confirmación obligatoria antes de iniciar

Antes de habilitar la apertura de SECOP II, el bot exige leer y confirmar estas **6 indicaciones de seguridad**:

1. **Contraseñas e ingreso manual:** Esta herramienta NUNCA almacena contraseñas; el ingreso a SECOP es manual en cada proceso.
2. **Cierre automático de sesión:** La sesión se cierra automáticamente al terminar.
3. **Guardado en borrador y validación previa:** Los procesos SIEMPRE quedan guardados en borrador; antes de publicar se debe ingresar a la plataforma y validar los datos relacionados por la herramienta.
4. **Adquisición del PAA:** La herramienta selecciona por defecto "No" en la casilla que corresponde a "¿Es una adquisición del PAA?" por lo que el usuario antes de publicar el proceso debe validar de forma manual y agregar la adquisición relacionada con el proceso.
5. **Archivos locales en el equipo:** La herramienta guarda archivos locales en el equipo (cola, historial y reportes). Protege el equipo y elimínalos cuando no se necesiten.
6. **Expedientes no procesados por el EXTRACTOR:** Cuando se selecciona un expediente que no ha sido procesado por el EXTRACTOR, esta herramienta no filtra automáticamente datos sensibles en los anexos, por lo que si se va a cargar un proceso que no haya sido validado antes, el usuario debe revisar qué documentos se cargan, según las instrucciones de la entidad y la normatividad aplicable.

El botón **Aceptar y continuar** permanece deshabilitado hasta que el usuario marque la casilla de compromiso y cumplimiento normativo. Si pulsa **Cancelar** o cierra la ventana, el inicio se aborta.

---

## Archivos generados localmente

| Archivo | Descripción |
| --- | --- |
| `historial_secop.json` | Historial persistente de contratos procesados con estado (`Proceso guardado` / `Proceso en edición`), fecha y detalle. |
| `checkpoint_secop.json` | Control de avance por expediente para evitar repetir contratos ya completados. |
| `reporte_secop.csv` | Resumen tabular de la ejecución con estado, paso donde falló (si hubo error) y errores de validación de SECOP II. |
| `diagnostico_secop.json` | Registro técnico detallado de pasos y selectores detectados en pantalla para depuración (sin contraseñas). |

> Recuerda proteger tu computador y eliminar estos archivos locales cuando ya no los necesites.

---

## Generar ejecutable (`.exe`) para compartir

1. Descomprime el ZIP en tu PC (por ejemplo, `C:\bot_secop`).
2. Haz doble clic en **`generar_ejecutable.bat`**.
   - Verifica Python, instala/actualiza `playwright` y `pyinstaller`, compila **`dist\Bot_SECOP_II.exe`**, limpia temporales y abre la carpeta `dist`.
3. Entrega a tus compañeros **únicamente `Bot_SECOP_II.exe`** (y opcionalmente un `cola_secop.json` inicial).
   - **No compartas** `app_bot_secop.py` ni `bot_secop.py`.
   - En los equipos de tu oficina **no necesitan Python ni copiar `ms-playwright`**: el bot usa automáticamente **Microsoft Edge o Google Chrome** instalado en Windows si no encuentra Chromium de Playwright.

<details>
<summary>Comando manual (alternativa por CMD o PowerShell)</summary>

```bat
python -m pip install --upgrade playwright pyinstaller
python -m PyInstaller --noconfirm --clean --onefile --noconsole --name "Bot_SECOP_II" --collect-all playwright --hidden-import bot_secop app_bot_secop.py
```

</details>

> *Nota:* la primera vez que Windows SmartScreen muestre una advertencia de editor desconocido, pulsa **Más información → Ejecutar de todas formas**.

---

## Solución de problemas

- **«python no se reconoce como un comando»:** reinstala Python marcando **Add Python to PATH** y reinicia el equipo.
- **No encuentra navegador compatible:** verifica que **Microsoft Edge** o **Google Chrome** esté instalado, o ejecuta `python -m playwright install chromium`.
- **No adjunta el PDF:** comprueba la ruta en **Elegir carpeta PDFs** y que el nombre del archivo coincida con el JSON.
- **El bot se detiene por un error o validación:** el navegador permanece abierto para inspección manual. Consulta `reporte_secop.csv` y pulsa **Abrir diagnóstico** para compartir `diagnostico_secop.json` con soporte.
- **SECOP II cambió la interfaz:** envía el archivo `diagnostico_secop.json` al desarrollador para ajustar los selectores.

---

## Seguridad y marco legal

Todos los controles técnicos, bloqueos de acciones críticas (**«Ir a publicar»**, **«Cancelar proceso»**, **«Cancelar modificación»**), distribución de responsabilidades y la alineación con las normas colombianas se encuentran detallados en el documento independiente [**`SEGURIDAD.md`**](./SEGURIDAD.md).

---

## Soporte técnico y contacto

- **Desarrollador:** Gonzalo Jose Rugeles Aroca
- **Correo electrónico:** [gonzalo.ra2@protonmail.com](mailto:gonzalo.ra2@protonmail.com)
- **GitHub:** [@gra-runtime](https://github.com/gra-runtime)

---
© 2026 **Bot SECOP II** · Desarrollado por **GONZALO JOSE RUGELES AROCA** · [@gra-runtime](https://github.com/gra-runtime)
