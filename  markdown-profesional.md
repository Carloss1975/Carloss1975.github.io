# Markdown profesional para documentación técnica

## Carlos

Carlos Azorín Corral

## 30/10/26

## Índice

- Introducción
- Flavours de Marckdown
- Sintaxis Avanzada
- Aplicación práctica con GitHub
- Conclusiones

En el ámbito informático actual, Markdown se ha convertido en el lenguaje estándar de facto para la redacción técnica gracias a su sintaxis limpia y altamente legible tanto en texto plano como formateado. Su adopción es transversal en el desarrollo de software actual: se integra de forma unánime en plataformas de control de versiones como GitHub y GitLab para los archivos de documentación (README.md), facilita la redacción estructurada de incidencias y tareas en gestores como Jira o GitHub Issues, y está presente en canales de comunicación técnica como Slack o Microsoft Teams, permitiendo además una exportación fluida a formatos como HTML o PDF sin perder la estructura lógica del contenido.

**Objetivo o uso principal**:Estandarizar Markdown y eliminar ambigüedades entre los diferentes analizadores.

## **Características principales**:

- Define una especificación técnica formal y rigurosa.

- Garantiza la misma renderización en cualquier plataforma o lenguaje.

- Mantiene compatibilidad absoluta con la sintaxis original.
## **Extensiones o funcionalidades respecto al Markdown original**:

 ### CommonMark
* **Objetivo o uso principal:** Estandarizar la sintaxis de Markdown y eliminar ambigüedades de interpretación entre procesadores.
* **Características principales:** Especificación técnica formal y rigurosa; garantiza una renderización idéntica en cualquier plataforma.
* **Extensiones respecto al Markdown original:** No añade nuevas etiquetas visuales; se centra en reglas estrictas para resolver casos límite, anidamiento de listas y espacios en blanco.

## 2. Markdown Extra

### Objetivo o uso principal
Ampliar la capacidad expresiva de Markdown para estructurar documentos técnicos, artículos largos o publicaciones avanzadas que requieren tablas, notas al pie y elementos de estructuración avanzados sin recurrir directamente a código HTML manual.

### Características principales
- Soporte nativo para tablas mediante tuberías y alineación de celdas.
- Creación de listas de definición y glosarios.
- Inclusión de notas al pie enlazadas automáticamente.

### Extensiones o funcionalidades que incorpora respecto al Markdown original
- **Tablas:** Creación de tablas limpias mediante líneas verticales y guiones.
- **Listas de definición:** Uso de dos puntos para asociar términos a definiciones.
- **Atributos de clase e ID:** Asignación directa de identificadores y clases CSS (`{#id .clase}`) a elementos como encabezados o imágenes.
- **Notas al pie (*Footnotes*):** Referencias automáticas al final del documento.
- **Bloques de código delimitados (*Fenced Code Blocks*):** Uso de comillas invertidas triples (```) o virgulillas (~~~) con indicación opcional de lenguaje.
- **Procesamiento de Markdown en bloques HTML:** Uso del atributo `markdown="1"` para permitir formato Markdown dentro de contenedores HTML.
- **Abreviaturas:** Definición de acrónimos que generan automáticamente etiquetas `<abbr>`.

### GitHub Flavored Markdown (GFM)
* **Objetivo o uso principal:** Adaptar la escritura al flujo de trabajo de desarrollo de software y gestión de proyectos en GitHub.
* **Características principales:** Construido sobre CommonMark; integrado de forma nativa en comentarios, *issues* y archivos `README`.
* **Extensiones respecto al Markdown original:** Tablas (`|`), listas de tareas (`- [ ]`), bloques de código delimitados con resaltado de sintaxis, texto tachado (`~~`) y autolinks (`@usuario`, `#123`).

### Pandoc Markdown
* **Objetivo o uso principal:** Servir como el formato enriquecido del conversor universal de documentos Pandoc.
* **Características principales:** Formato enfocado en la redacción científica y técnica de alto nivel para exportar a casi cualquier formato.
* **Extensiones respecto al Markdown original:** Ecuaciones matemáticas en LaTeX (`$inline$` y `$$bloque$$`), bibliografía con BibTeX/CSL, marcado para diapositivas, subíndices/superíndices (`H~2~O`) y bloques delimitados con atributos (*fenced divs*).

### 1.  **Markdown Original:**
- Creador: John Gruber (con aportaciones clave de Aaron Swartz) en 2004.
- Tiene ciertas limitaciones como:
  
    - *Ambigüedad en la especificación*: No cuenta con una sintaxis técnica formalizada, lo que provoca que diferentes procesadores interpreten el mismo código de forma distinta (especialmente en anidamientos o listas).
    - *Falta de elementos nativos esenciales*:Carece de soporte para elementos habituales hoy en día como tablas, listas de tareas, notas al pie, texto tachado o bloques de código con resaltado de sintaxis.
    - *Poco control sobre la maquetación:* No permite añadir atributos CSS nativos (como clases, identificadores o alineación) ni manejar formatos avanzados como ecuaciones matemáticas o metadatos.
### 2. **CommonMark:**  
- El principal problema que aborda CommonMark es la ambigüedad y la fragmentación que sufrió Markdown desde su creación.



  