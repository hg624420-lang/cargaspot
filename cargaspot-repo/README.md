# CargaSpot — Red de transportistas de carga verificados en México

**Demo desplegada (Vercel):** `https://TU-PROYECTO.vercel.app` ← *(reemplazar con tu URL al desplegar)*
**Proyecto académico** · Segunda parte: aplicación web funcional y despliegue (fase de código).

![Vista del hero de CargaSpot](docs/captura-hero.png)

## El problema

En el transporte de carga, muchas empresas contratan servicios de manera puntual (*spot*) y encontrar rápido a un transportista confiable para una ruta específica sigue resolviéndose con llamadas, directorios y recomendaciones — un proveedor a la vez, sin forma de comparar. El padrón nacional tiene más de 219 mil permisionarios y 8 de cada 10 son microflotas (DGAF–SICT, 1S 2025): un mercado enorme, atomizado y difícil de navegar a mano.

**CargaSpot** convierte esa búsqueda en una consulta de un minuto: filtras por estado de origen y destino (el viaje puede ser local), tipo de carga, unidad motriz, remolque y modalidad, y comparas solo empresas verificadas, ordenadas por calificación construida con referencias comprobables.

## Stack técnico

| Capa | Tecnología | Por qué |
|---|---|---|
| Interfaz y lógica | **HTML5 + CSS3 + JavaScript vanilla**, en un solo archivo (`index.html`) | Cero dependencias y cero build: la app completa se sirve como sitio estático, ideal para el despliegue en Vercel que exige la entrega. Control total del diseño. |
| Tipografías | Google Fonts: **Archivo** (display), **Inter** (texto/UI), **IBM Plex Mono** (datos) | Identidad visual: grotesca con ADN de rotulación carretera + neutra legible + mono para datos técnicos. |
| Gráficos | **SVG inline** (mapa de corredores, ilustración del camión, iconografía propia) | Sin imágenes externas; escala nítido en cualquier pantalla. |
| Interacciones | `IntersectionObserver` (reveals al scroll, contadores, scroll-spy), CSS transitions | Nativo del navegador, sin librerías; respeta `prefers-reduced-motion`. |
| Datos | **Generación determinista en runtime** con PRNG sembrado (mulberry32) | 860 empresas idénticas en cada visita sin base de datos ni backend. |
| Despliegue | **Vercel** (sitio estático) + **GitHub** (versionado) | Requisito de la entrega; despliegue continuo desde el repo. |

> **Nota de proceso:** el documento de definición (primera parte) planteaba Python + Streamlit + CSV. Durante la fase de código el stack se cambió a HTML/CSS/JS estático por dos razones documentadas en la bitácora: (1) el nivel de diseño buscado (landing profesional multi-sección) excede lo que Streamlit permite razonablemente, y (2) la entrega exige despliegue en Vercel, donde Streamlit no corre. La lógica algorítmica definida en la primera parte se conservó y se amplió.

## Funcionalidades

Búsqueda por estado de origen y destino (32 estados agrupados en 6 zonas; se permite viaje local dentro del mismo estado) con filtro obligatorio de tipo de carga y filtros opcionales de unidad motriz, remolque/caja y modalidad (spot, dedicado, especializado). Los filtros de unidad se **acotan dinámicamente** al tipo de carga elegido, de modo que ninguna combinación alcanzable regresa vacía — verificado con 7,168 combinaciones (32×32 estados × 7 cargas) en pruebas automatizadas. Resultados ordenables (calificación, referencias, flota, nombre) con paginación, insignias de verificación, atributos que el sector realmente pesa al elegir transportista (GPS 24/7, seguro de carga, OTD, C-TPAT, Hazmat), sello "Top de la ruta", y contacto directo (tel, correo y sitio web en los referentes). Registro de empresa en tres pasos con validación de RFC, año, flota, base principal y servicios comprobables. Mapa de corredores interactivo, sección educativa de unidades motrices (NOM-012) y remolques, cifras del sector con fuentes citadas y FAQ.

## Lógica algorítmica (#AlgorithmicStrategies)

**Algoritmo de búsqueda** (implementado en `runSearch()`):

1. Leer origen, destino, carga, motriz, remolque y modalidad del formulario.
2. Validar requeridos: origen, destino y carga. Si falta alguno → mensaje de error específico y reinicio del estado de resultados. (El viaje local origen = destino es válido.)
3. Filtrar las 860+ empresas con cinco predicados en conjunción: cubre origen **y** destino, transporta la carga, y — solo si se especificaron — opera la motriz, el remolque y la modalidad.
4. Ordenar según el criterio activo: calificación (desc) → referencias (desc) → nombre (A–Z) como desempates; las empresas «Nueva» (sin calificación) siempre al final.
5. Paginar de 8 en 8 («Mostrar más») y renderizar con **escape de HTML** en todo dato dinámico (prevención de inyección).
6. Si no hay resultados: estado vacío con acción de recuperación («Limpiar filtros»).

**Restricción de dominio previa a la búsqueda:** al elegir tipo de carga, los selects de motriz y remolque se repueblan solo con equipo compatible (`MOTRIZ_POR_CARGA`, `UNIT_POR_CARGA`) — p. ej. *Granel* solo admite torton/tracto/full y tolva. Así el espacio de búsqueda alcanzable nunca contiene combinaciones sin solución.

**Algoritmo de generación de la red** (determinista, misma red en cada visita): 16 empresas curadas + 12 referentes reales del sector (perfiles ilustrativos) + 12 flotas nacionales diseñadas para que cada tipo de carga tenga cobertura en los 32 estados con todas sus motrices y modalidades + 820 regionales generadas con PRNG sembrado (nombre único con patrones del gremio, base con lada telefónica real, cobertura sesgada a su zona, atributos coherentes con su segmento). La cobertura total queda garantizada por construcción y verificada por prueba exhaustiva.

## Datos y verificación

Cifras del sector citadas en la página: SICT/DGAF (572 Mt movidas en 2024; padrón de permisionarios), INEGI vía Revista TyT (3.8% del PIB), Mordor Intelligence (mercado carretero 2026) y reportes con datos del SESNSP (robos 2025). Los criterios de las fichas (GPS, OTD, seguro, certificaciones) provienen de investigar qué pesa al elegir proveedor logístico (decálogo ANTP, guías del sector). **Aviso:** las empresas mostradas son datos de demostración; las marcas referentes aparecen como perfiles ilustrativos sin afiliación (contacto simulado; el sitio web enlazado sí es el oficial).

## Bitácora: desarrollo con IA como copiloto

El proyecto se construyó en iteraciones con Claude (Anthropic), con pruebas automatizadas (Playwright/Chromium, desktop y móvil) al final de cada una. Prompts principales (resumidos):

1. **Retroalimentación del prototipo v1** — *"Tengo una página como borrador, te la envío y dame retro, pregunta y de ahí partimos para crear otra."* → Auditoría contra el documento de definición: se detectaron 7 bugs (inyección de HTML, formulario roto en móvil, origen=destino permitido, validaciones de formato ausentes, entre otros). El prototipo está en `docs/prototipo-v1.html`.
2. **Rediseño profesional** — *"Quiero páginas elaboradas, profesionales, de este estilo [referencia], que al hacer scroll haya más cosas y al picar me lleve a esa sección; piensa la paleta de colores y la tipografía para transmitir lo que queremos; investiga el sector a fondo."* → Sistema de diseño (paleta navy industrial + naranja de señalización; Archivo/Inter/IBM Plex Mono), investigación con fuentes y página multi-sección con navegación anclada.
3. **Escala de datos** — *"La data hazla de 860 empresas; tú decide cuáles hacen qué, contacto y todo; no debe haber una ruta que no tenga resultados."* → Generador determinista + garantía de cobertura verificada por prueba exhaustiva + listado con orden y paginación.
4. **Realismo del sector** — *"Agrega empresas reales referentes de cada sector; investiga qué valora la gente al buscar aliados logísticos y que salga en las fichas; el registro de empresa más real; nada de relleno."* → 12 referentes, atributos de decisión (GPS 24/7, OTD, C-TPAT…), registro con RFC/flota/servicios.
5. **Geografía y equipo reales** — *"Cambia el contexto a zonas o estados; el origen y destino sí puede ser la misma ciudad; agrega unidades motrices (camioneta 3½, torton, etc.), investiga; ninguna combinación sin resultados."* → Búsqueda por 32 estados con viaje local, motrices NOM-012 y filtros dinámicos.

En cada iteración la IA también ejecutó la batería de pruebas (bugs de layout medidos en px, inyección de HTML verificada, 7,168 combinaciones de búsqueda, validaciones de RFC/teléfono/correo) antes de dar por cerrada la versión.

## Autoevaluación (breve)

**Logrado:** todos los criterios de éxito de la primera parte se cumplen (búsqueda funcional en menos de un minuto, resultados solo compatibles y ordenados por calificación, manejo de errores con mensajes específicos, sin registros duplicados, usable en móvil), y la segunda parte los supera en alcance: geografía real por estados, viajes locales, unidades motrices del sector, atributos de decisión investigados y 860 perfiles coherentes. **Límites conocidos:** los datos viven en memoria (un registro nuevo desaparece al recargar — decisión consciente para un prototipo sin backend, declarada en la interfaz) y la calificación por referencias es simulada. **Siguiente paso natural:** persistencia real (una API ligera o base de datos), cuentas para transportistas y verificación documental operativa.

## Correr y desplegar

**Local:** descarga el repo y abre `index.html` en cualquier navegador (no requiere servidor ni instalación).

**Despliegue en Vercel:** 1) sube este repositorio a GitHub (público); 2) en [vercel.com](https://vercel.com) → *Add New… → Project* → importa el repo; 3) Framework preset: **Other** (sitio estático, sin build); 4) *Deploy*. Vercel sirve `index.html` en la raíz y publica tu URL `*.vercel.app`.

---
© 2026 CargaSpot · Proyecto académico. Hecho en México.
