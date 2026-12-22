# launch-preview

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · **Español**

Una skill de Claude que da por lanzado un producto que todavía no has creado y te muestra ese lanzamiento en una sola página web. Sirve para poner a prueba la idea, no para promocionarla.

Primero reúne de una vez todo el material: la frase que lo resume, el problema, qué se le pide y qué devuelve, y sus límites. Con eso monta un sitio con tres pestañas.

- **Página de presentación:** la página de lanzamiento, montada con ese material.
- **Storyboards:** las escenas y los guiones de ocho modelos de vídeo corto, sacados del análisis de 60 vídeos reales que presentan herramientas y apps.
- **Documentación:** cómo se usaría el producto paso a paso y el índice de sus documentos.

Lo que no se ha podido completar queda en la página como un hueco. Esos huecos son los puntos débiles que conviene resolver antes de lanzar.

## Idioma

El resultado sale en el idioma en que escribes. Si lo pides en español, la página, los guiones y las preguntas estarán en español. Si quieres otro idioma, dilo en tu petición.

## Instalación

macOS, Linux:

```bash
git clone https://github.com/dltldn333/launch-preview ~/.claude/skills/launch-preview
```

Windows (PowerShell):

```powershell
git clone https://github.com/dltldn333/launch-preview "$HOME\.claude\skills\launch-preview"
```

## Uso

Cuenta tu idea en Claude Code y pide ver el lanzamiento.

> Quiero hacer una app que divida la cuenta a partir de una foto del ticket. Haz como si ya se hubiera lanzado y enséñamela.

Lo primero que hace es preguntarte si tienes material de referencia: un logo, un PRD, capturas de pantalla. Si lo tienes, trabaja a partir de él; si no, sigue adelante.

Antes de crear la página, te enseña varios conceptos y paletas de color para que elijas.

## Contenido

- `SKILL.md`: la skill y el orden de trabajo
- `references/source-brainstorm.md`: los 24 materiales, cómo reunirlos y las reglas para escribir los textos
- `references/copy-ko.md`: reglas adicionales para textos en coreano
- `references/landing-assembly.md`: elección de funciones y argumentos de venta, orden de las secciones y composición según el caso
- `references/landing-design.md`: cómo preguntar antes por el concepto y el color, reglas de diseño y escenas hechas con puntos y líneas (en parte de unslop, CC BY 4.0)
- `references/type-system.md`: fuentes y los ocho tamaños de texto comunes a la landing, los storyboards y la documentación
- `references/conti-format.md`: composición de los storyboards, reglas de pantalla y guion, ajustes por idioma
- `references/flow-templates.md`: los ocho esquemas de vídeo corto
- `references/shorts-analysis.md`: cómo se analizaron los 60 vídeos (36 de YouTube y 24 de TikTok)
- `references/docs-landing-analysis.md`: resultados de comparar la documentación y la página de presentación de 100 herramientas
- `references/docs-landing-tools.md`, `references/docs-landing/`: la lista de esas 100 herramientas y las notas de cada una (notas en coreano)
- `assets/example-site.html`: un ejemplo terminado con las tres pestañas (en coreano)
- `assets/example-directions.html`: un ejemplo para comparar estilos (en coreano)

La skill y los documentos de referencia están escritos en inglés.

## Licencia

[MIT](LICENSE). Las reglas de diseño de `references/landing-design.md` adaptadas de [unslop](https://x.com/heydamir), de Damir Sokolovsky, siguen bajo [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), así que conserva la atribución.
