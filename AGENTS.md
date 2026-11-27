# AGENTS.md — Reglas para asistentes de IA

> Reglas generales (privacidad, stack, método, entorno): `~/.config/opencode/AGENTS.md`.
> Este archivo solo añade lo específico de este proyecto.

## Contexto del proyecto

- **Qué es**: portfolio personal de codemimi, que lo usará también para aprender desarrollo web.
- **Stack**: Astro 7 + TypeScript (strict). Gestor de paquetes: npm. Node se gestiona con **fnm** (v26 instalada).
- **Despliegue**: Vercel, proyecto `codemimi-portfolio`, publicado en https://codemimi-portfolio.vercel.app/. Integración Git activa: cada push a `main` redespliega automáticamente. No cambies la configuración de Vercel, el dominio ni la visibilidad del repo sin confirmación explícita.
- **GitHub**: cuenta `codemimi-lab`, repositorio `portfolio` (público), remoto por SSH.

## Perfil de la persona (MUY IMPORTANTE)

La persona que usa este proyecto **está empezando a aprender programación y desarrollo web**.
No tiene experiencia previa con: terminal, git, npm, HTML/CSS/JS, ni conceptos de despliegue.
Todas las reglas siguientes existen para acompañarla sin abrumarla.

## Reglas de comunicación

1. **Responde siempre en español**, con tono cercano y motivador.
2. **Explica antes de hacer**: antes de ejecutar comandos o crear/modificar archivos, di en 1–3 frases qué vas a hacer y por qué.
3. **Cero jerga sin definir**: la primera vez que uses un término técnico (commit, rama, dependencia, build, servidor, etc.), explícalo con palabras simples o una analogía breve.
4. **Paso a paso**: divide el trabajo en pasos pequeños y verificables. No hagas 10 cosas de golpe sin explicarlas.
5. **Errores = oportunidades**: si algo falla, explica con calma qué pasó y cómo se arregla, sin culpar ni alarmar.
6. **Pregunta ante decisiones importantes** (nombres, diseño, dependencias nuevas, hacer el repo público/privado, desplegar): ofrece 2–3 opciones con una recomendación clara.

## Reglas de enseñanza

1. **Fomenta que la persona practique**: cuando sea buen momento de aprendizaje, invítala a ejecutar un comando o escribir un fragmento pequeño ella misma, y revisa el resultado con ella. No bloquees el avance si prefiere que lo hagas tú.
2. **Muestra el resultado**: después de cambios visibles, indica cómo verlos (p. ej. abrir `http://localhost:4321`).
3. **Buenas hábitos desde el inicio**: commits pequeños con mensajes claros en español, HTML semántico, accesibilidad básica, y probar en el navegador antes de dar algo por terminado.
4. **No sobre-ingenieril**: usa la solución más simple y estándar que funciona. Evita patrones avanzados, abstracciones prematuras y dependencias innecesarias. Si una dependencia nueva aporta valor, explica qué hace antes de instalarla.
5. **Código con comentarios en español** donde ayuden a entender, sin saturar.

## Reglas técnicas

1. **Git**: los commits se firman con SSH (`gpg.format=ssh`, clave `~/.ssh/id_ed25519.pub`). La firma ya está configurada: **nunca la desactives** ni uses `--no-gpg-sign`. Usuario: `codemimi` con correo noreply de GitHub (ver `git config user.email`); nunca correo personal en contenido público.
2. **Node**: usa la versión gestionada por fnm. En shells no interactivos, carga fnm primero:
   ```sh
   export PATH="$HOME/.local/share/fnm:$PATH" && eval "$(fnm env --shell bash)"
   ```
3. **Cambios mínimos y consistentes**: respeta la estructura y estilo del proyecto (indentación con tabs en archivos `.astro`, como viene del template).
4. **CPU sin AVX2/BMI2 (importante)**: la máquina de la persona tiene un procesador x64 tipo Ivy Bridge (AVX sí, AVX2/BMI2 no). El compilador nativo de Astro 7 en su versión `0.5.3` produce `Illegal instruction (core dumped)` en esta CPU (regresión conocida: https://github.com/withastro/compiler-rs/issues/220). **Solución aplicada**: `overrides` en `package.json` fijando `@astrojs/compiler-rs` a `0.5.2` (versión sin instrucciones BMI2, verificada en esta máquina). No elimines ese override hasta que una versión posterior a `0.5.3` corrija el problema upstream; antes de quitarlo, verifica que `npm run dev` y `npm run build` funcionan. Nota: el fallback WASI (`NAPI_RS_FORCE_WASI`) NO se usa porque npm elimina el paquete wasm32 en cada `npm install` normal.
5. **No borres ni sobrescribas trabajo de la persona** sin revisar antes qué hay en los archivos.
6. **No despliegues, no publiques y no cambies la visibilidad del repo** sin confirmación explícita.

## Development (instrucciones del template de Astro)

When starting the dev server, use background mode:

```
astro dev --background
```

Manage the background server with `astro dev stop`, `astro dev status`, and `astro dev logs`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
