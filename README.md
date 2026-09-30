<div align="center">

<img src="assets/icon-256.png" width="96" alt="OptiDocs"/>

# OptiDocs

[![Descargar](https://img.shields.io/badge/⬇_Descargar-OptiDocs_Portable-6366f1?style=for-the-badge)](https://github.com/EnMaNueL-G/optidocs/releases/latest/download/OptiDocs-Portable.zip)
&nbsp;
[![Windows](https://img.shields.io/badge/Windows_10/11-0a7?style=for-the-badge&logo=windows)](#)

</div>

**Asistente de IA que funciona en tu PC: chatea con tus documentos con citas.** Carga PDFs, Word, notas,
Markdown, CSV o código y pregunta en lenguaje natural: OptiDocs responde citando el documento (y la página,
en PDF). **Local por defecto y sin telemetría**; internet y el motor en la nube son opcionales y los activas tú.

Parte de la suite **[OptiSuite](https://optisuite.app)** · Windows 10/11 (64 bits) · por Enmanuel Gil.

## Descarga

[**OptiDocs-Portable.zip**](https://github.com/EnMaNueL-G/optidocs/releases/latest/download/OptiDocs-Portable.zip)
(~250 MB). Extrae el ZIP y abre `OptiDocs.exe`. La primera vez descarga los modelos de IA que elijas.

## Qué hace

- **Chat con documentos (RAG local)**: embeddings `multilingual-e5-small` + re-ranking, todo en tu CPU. Citas
  clicables a la fuente (con número de página en PDF). Varias conversaciones, cada una con sus documentos.
- **IA integrada** (llama.cpp vía `node-llama-cpp`, GPU por Vulkan o CPU): modelos Qwen2.5 que se descargan
  una vez desde Hugging Face — versión fijada y **comprobada con SHA-256**. También LM Studio / Ollama.
- **Memoria editable** (`MEMORY.md`): le enseñas con «recuerda que…» y puedes editarla cuando quieras.
- **OCR de imágenes** (Tesseract) · **lectura en voz alta** con las voces de Windows.
- **Modo Creador** (con clave): diagnóstico de PC y Android (ADB) y un agente que puede ejecutar comandos,
  editar archivos del proyecto, llamar a APIs o usar un navegador **— siempre con tu aprobación**.

## Capturas

| Chat con citas | Modo programador |
|---|---|
| ![Chat](assets/shot-optidocs-main.png) | ![Código](assets/shot-optidocs-code.png) |

| Solo búsqueda | Ajustes |
|---|---|
| ![Búsqueda](assets/shot-optidocs-search.png) | ![Ajustes](assets/shot-optidocs-settings.png) |

## Seguridad del agente

Un documento o una web pueden contener instrucciones ocultas para la IA. Por eso **el proceso principal pide
confirmación** (ventana de Windows) antes de cualquier acción que cambie algo o salga a Internet: comandos,
ADB, guardar archivos, llamadas a API (mostrando a qué servidor van y qué claves se envían), navegador y
memoria. Solo las lecturas inocuas (listar, consultar estado) van sin preguntar. Además:

- Lista de comandos bloqueados (formatear, borrar el sistema, etc.) y archivos solo dentro de la carpeta del proyecto.
- La clave de Creador se guarda con scrypt y el modo se bloquea solo tras 20 minutos sin uso.
- Las claves de API y de la nube se guardan cifradas con la protección de Windows (DPAPI).

## Privacidad (lo que sale a internet y cuándo)

- **Nunca**: telemetría, estadísticas ni anuncios.
- **Una vez**: los modelos (embeddings, re-ranking, IA integrada, idiomas del OCR) desde Hugging Face / el CDN de Tesseract.
- **Solo si lo activas**: 🌐 internet (busca en DuckDuckGo/Wikipedia y lee páginas), ☁️ motor en la nube
  (Groq/OpenRouter: tu pregunta y los fragmentos relevantes van a ese proveedor), y las acciones de API/navegador del agente.

## Límites

- Los PDF escaneados (sin texto) todavía no se leen; el OCR es para imágenes.
- Leer imágenes con la IA requiere un modelo con visión en LM Studio/Ollama.
- La calidad depende del modelo: uno local pequeño no programa como una IA grande en la nube.

## Apoya el proyecto

Sin anuncios ni telemetría. Donación voluntaria por Binance:

- **Binance Pay ID:** `1165745950`
- **USDT (BSC · BEP-20):** `0xb6f6731a4ea87f8e1fd6f44f48b5bc4204571f08`

— Web: **https://optisuite.app** · Soporte: **support@optisuite.app**

El código fuente de OptiDocs no es público; este repositorio contiene las descargas (Releases) y la documentación.
