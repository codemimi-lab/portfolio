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

El sitio se desplegará en [Vercel](https://vercel.com) cuando esté listo. *(Pendiente)*

## 📚 Recursos que estoy usando para aprender

- [Documentación de Astro](https://docs.astro.build)
- [MDN Web Docs](https://developer.mozilla.org/es/) — la referencia de HTML, CSS y JavaScript
