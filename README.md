# Portfolio de codemimi 🚀

Mi portfolio personal, construido con [Astro](https://astro.build) mientras aprendo desarrollo web.

> Este repositorio documenta mi progreso: cada commit es un paso más en mi camino como desarrolladora web.

## 🛠️ Tecnologías

- [Astro 7](https://astro.build) — framework web para sitios rápidos y centrados en el contenido
- TypeScript — JavaScript con tipos (nos ayuda a detectar errores antes)
- Node.js 26 (gestionado con [fnm](https://github.com/Schniz/fnm))

## 📂 Estructura del proyecto

```text
/
├── public/          # Archivos estáticos (imágenes, favicon...)
├── src/
│   └── pages/       # Cada archivo .astro aquí es una página del sitio
│       └── index.astro   # Página principal (/)
├── AGENTS.md        # Reglas para asistentes de IA que me ayudan a aprender
├── astro.config.mjs # Configuración de Astro
└── package.json     # Lista de dependencias y comandos del proyecto
```

## 🧞 Comandos

Todos se ejecutan desde la raíz del proyecto, en una terminal:

| Comando           | Acción                                                        |
| :---------------- | :------------------------------------------------------------ |
| `npm install`     | Instala las dependencias                                      |
| `npm run dev`     | Inicia el servidor de desarrollo en `http://localhost:4321`   |
| `npm run build`   | Construye el sitio para producción en `./dist/`               |
| `npm run preview` | Previsualiza la build localmente, antes de desplegar          |

## 🌐 Despliegue

El sitio está publicado en Vercel: **<https://codemimi-portfolio.vercel.app/>**

La integración con GitHub está activa: cada `git push` a la rama `main`
construye y publica una nueva versión automáticamente.

## 🔧 Nota técnica

Este equipo tiene un procesador sin las instrucciones `AVX2`/`BMI2`. La versión `0.5.3` del
compilador de Astro 7 las requiere y falla con `Illegal instruction`
([issue #220](https://github.com/withastro/compiler-rs/issues/220)).
Por eso `package.json` fija el compilador a `0.5.2` mediante `overrides`.
Cuando Astro publique una versión corregida, se podrá quitar ese override.

## 📚 Recursos que estoy usando para aprender

- [Documentación de Astro](https://docs.astro.build)
- [MDN Web Docs](https://developer.mozilla.org/es/) — la referencia de HTML, CSS y JavaScript
