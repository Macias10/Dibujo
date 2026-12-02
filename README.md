# 📐 TRAZO.DT — Portal Educativo de Dibujo Técnico

> *"El dibujo técnico tiene por objeto representar con exactitud sobre una hoja de dos dimensiones los objetos que tienen tres y que son susceptibles de una definición rigurosa."*  
> — Gaspard Monge (1746–1818)

Sitio web educativo multipágina dedicado al **Dibujo Técnico e Ingeniería Gráfica**: sus fundamentos geométricos, su evolución histórica, las normas internacionales de representación, su archivo de láminas técnicas y sus aplicaciones en la industria moderna.

---

## 🎯 Propuesta Visual y Diseño

El sitio ha sido reconstruido con una estética sobria, editorial y arquitectónica inspirada en láminas normalizadas, líneas de construcción, acotaciones técnicas e instrumentos de precisión.

### Paleta de 3 Colores Principales

| Color | Código Hex | Rol en el sistema |
|-------|------------|-------------------|
| **Blanco Cálido** | `#FAF8F4` / `#FFFFFF` / `#F3EFE6` | Papel técnico de fondo, superficies elevadas y bandas editoriales |
| **Gris Grafito** | `#23262B` / `#4A4F57` / `#787E88` / `#CFD3DA` | Tinta principal, contornos, ejes auxiliares, retícula y bordes |
| **Dorado Suave** | `#B39047` / `#8F702E` / `#D8C38E` | Acentos de precisión, acotaciones, marcas de registro y estados activos |

---

## 📄 Módulos del Sitio

| Módulo | Archivo | Contenido y Funcionalidad |
|--------|---------|---------------------------|
| **01. Inicio** | `index.html` | Lámina principal con **Tablero de Precisión Interactivo** (alternancia Trazado SVG / Lámina Studio, capas de líneas auxiliares y cotas, repetición de trazado), 3 pilares fundamentales y acceso a los módulos. |
| **02. Historia** | `historia.html` | **Línea de tiempo interactiva** en 5 etapas (Antigüedad, Renacimiento, Revolución Industrial, Normalización DIN/ISO, Era Digital CAD/BIM) con diagramas SVG dinámicos, evolución de instrumentos de dibujo y comparativa entre dibujo artístico y técnico. |
| **03. Galería** | `galeria.html` | **Archivo técnico filtrable** de 14 láminas (Vistas Ortogonales, Perspectiva Isométrica, Cortes y Secciones, Arquitectura), **Visor Lightbox** con cajetín normalizado y modo negativo, más el **Alfabeto de Líneas (ISO 128-20)**. |
| **04. Aplicaciones** | `aplicaciones.html` | **Explorador interactivo por disciplina** (Arquitectura/BIM, Mecánica/GD&T, Civil/Topografía, Electrónica/PCB, Diseño de Producto) con esquemas SVG y matriz comparativa de escalas. |

---

## 🛠️ Stack Tecnológico

- **HTML5 semántico:** `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<figure>`, `<footer>`.
- **CSS3 moderno:** Variables CSS (`--bg-*`, `--gray-*`, `--gold-*`), CSS Grid, Flexbox, `clamp()`, `backdrop-filter`, diseño 100% responsivo (escritorio, tableta y móvil).
- **JavaScript Vanilla (ES2020):** Módulo IIFE sin dependencias externas (`js/aplicacion.js`) que gestiona los datos, el renderizado dinámico de galería/historia/aplicaciones, el visor modal y la accesibilidad por teclado.
- **Tipografía técnica:** `Space Grotesk` (títulos), `Inter` (lectura), `JetBrains Mono` (cotas, escalas y normas).
- **Gráficos:** Ilustraciones vectoriales SVG inline armonizadas con la paleta del sitio y láminas raster en `assets/imagenes/`.

> **Sin dependencias de compilación.** Puede abrirse directamente en cualquier navegador moderno o servirse con un servidor estático local.

---

## 🗂️ Arquitectura y Flujo del Sistema

```text
Portal Estático Multipágina (TRAZO.DT)
│
├── Capa de Presentación (HTML5)
│   ├── index.html          ──► Hero + Tablero de Precisión + Pilares + Módulos
│   ├── historia.html       ──► Cronología interactiva + Comparativa Arte vs. Técnica
│   ├── galeria.html        ──► Filtros + Grid de láminas + Modal Lightbox + Alfabeto de Líneas
│   └── aplicaciones.html   ──► Tabs por sector industrial + Matriz de escalas
│
├── Capa de Estilos (CSS3)
│   └── css/estilos-principales.css   ──► Sistema de diseño (3 colores), retícula y responsive
│
├── Capa Lógica y Datos (JS)
│   └── js/aplicacion.js    ──► HISTORICAL_ERAS[], PLANS_DATA[], APPLICATIONS_DATA{} + controladores DOM
│
└── Recursos Gráficos
    └── assets/imagenes/    ──► 8 láminas e ilustraciones en formato JPG
```

---

## 📁 Estructura de Carpetas

```text
dibujo-tecnico/
├── index.html
├── historia.html
├── galeria.html
├── aplicaciones.html
├── README.md
├── .gitignore
├── css/
│   └── estilos-principales.css
├── js/
│   └── aplicacion.js
└── assets/
    └── imagenes/
        ├── aplicaciones-ingenieria-multidisciplinar.jpg
        ├── historia-evolucion-dibujo.jpg
        ├── plano-acoplamiento-isometrico.jpg
        ├── plano-arquitectura-planta-estudio.jpg
        ├── plano-corte-valvula-hidraulica.jpg
        ├── plano-despiece-caja-reductora.jpg
        ├── plano-detalle-constructivo-cubierta.jpg
        └── portada-tablero-isometrico.jpg
```

---

## ⚙️ Instalación y Ejecución

```bash
# 1. Clonar el repositorio
git clone https://github.com/Macias10/Dibujo.git

# 2. Entrar al directorio del proyecto
cd Dibujo

# 3. Abrir index.html directamente en el navegador o iniciar un servidor local:
npx serve .
```

---

## 📋 Normas Técnicas Referenciadas

| Norma | Alcance |
|-------|---------|
| **ISO 128** | Principios generales de representación (vistas, cortes, secciones y tipos de línea) |
| **ISO 5456** | Métodos de proyección ortogonal y axonométrica |
| **UNE-EN ISO 5457** | Formatos de papel, márgenes y casilleros |
| **DIN 199 / UNE 1-032** | Documentación técnica y especificaciones de producto |
| **DIN ISO 2768 / ISO 1101** | Tolerancias generales y geométricas (GD&T) |

---

## 👤 Autoría

**Autor: Macías Lino**  
Proyecto educativo de Dibujo Técnico e Ingeniería Gráfica.
