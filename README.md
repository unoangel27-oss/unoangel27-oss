<!-- markdownlint-disable MD033 MD041 -->

<div align="center">
  <img src="assets/banner.svg" alt="Issiax · unoangel27-oss" width="100%" />
</div>

[![Venezuela](https://img.shields.io/badge/venezuela-313131?style=flat&labelColor=545454)](https://es.wikipedia.org/wiki/Venezuela)
[![Rust](https://img.shields.io/badge/rust-313131?style=flat&labelColor=545454&logo=rust&logoColor=white)](https://www.rust-lang.org)
[![C](https://img.shields.io/badge/c-313131?style=flat&labelColor=545454&logo=c&logoColor=white)](https://es.wikipedia.org/wiki/C_(lenguaje_de_programaci%C3%B3n))
[![Python](https://img.shields.io/badge/python-313131?style=flat&labelColor=545454&logo=python&logoColor=white)](https://www.python.org)
[![Profile views](https://komarev.com/ghpvc/?username=unoangel27-oss&style=flat&color=313131&label=views)](https://github.com/unoangel27-oss)

Soy **Issiax**, más conocido como `unoangel27-oss`: desarrollador general y
creativo. Me gusta construir cosas que funcionen y que además se vean bien. Soy
de **Venezuela** y ahora mismo estoy creando **UKJ**, un formato contenedor de
modelos, y **Cabrita**, su runtime en Rust. Puedes visitarlos cuando quieras.

- 🎮 En mi tiempo libre: videojuegos
- 🦀 **Rust**, **C** y **Python**: donde me siento más cómodo
- 🧠 Inferencia local, kernels y herramientas de IA
- 🎨 Me importa el cómo, no solo el qué: código claro y cosas bonitas
- 📫 Contacto: un issue en cualquiera de mis repositorios

### 🧭 Ahora mismo

- Construyendo **UKJ** y **Cabrita**: un formato de modelos que se puede leer y
  un runtime que lo ejecuta en CPU y Vulkan.
- Documentando todo en [docs-UKJ], una página por tema.

### 🧩 Proyectos

#### [UKJ](https://github.com/unoangel27-oss/docs-UKJ): un formato contenedor de modelos

**UKJ** (`.ukj`) guarda un modelo de lenguaje como un payload con checksums más
metadatos de subparámetros. El contenedor conoce su propia arquitectura: ancho
por capa, tipo de atención, routing, cuantización por rol e incluso los mundos
que puede usar su router. El runtime verifica el payload antes de cargarlo y
rechaza un modelo cuyo manifiesto no coincida con la realidad.

La especificación vive en [docs-UKJ], una página por tema: diseño binario,
jerarquía, operadores, cuantización, runtime y las decisiones detrás.

#### [Cabrita](https://github.com/unoangel27-oss/Cabrita): el runtime nativo

**Cabrita** es el runtime en Rust que lee esos archivos: carga con `mmap`,
inferencia en CPU y Vulkan, chat en streaming, un router de mundos con carga
perezosa de rutas y operadores auditables. También es donde viven los números:
`budget`, `bench`, `verify`, `inspect`, y un servidor compatible con OpenAI con
GUI embebida y editor de mundos.

```bash
# convierte un GGUF que tú aportes, luego verifica y chatea
./bin/ukj-convert convert model.gguf -p p8_p -o out/model.ukj
./target/release/cabrita verify out/model.ukj
./target/release/cabrita chat out/model.ukj --prompt "Hola" --max-tokens 64
```

### 🛠️ Stack

**Lenguajes** Rust · C · Python, y lo que la tarea necesite de verdad
**Sistemas** E/S con mmap · kernels SIMD (AVX2) · cómputo en Vulkan
**Modelos** Inferencia MoE (OLMoE, gpt-oss-20b) · cuantización (MXFP4, Q4_K, Q8_0, ...) · interoperabilidad con GGUF
**Docs** MkDocs

### 📊 En números

Datos reales de la cuenta, se actualizan solos:

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=unoangel27-oss&show_icons=true&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=7EE787&icon_color=7EE787&text_color=8B949E" alt="Estadísticas de GitHub de Issiax" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=unoangel27-oss&layout=compact&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=7EE787&text_color=8B949E" alt="Lenguajes más usados" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=unoangel27-oss&theme=github-dark-blue&hide_border=true&background=0D1117&ring=7EE787&fire=7EE787&currStreakLabel=7EE787&sideLabels=8B949E&dates=8B949E" alt="Racha de contribuciones" />
</p>

<details>
<summary><b>📂 Más sobre mí</b> (haz clic para abrir)</summary>

- Soy de **Venezuela** y trabajo desde ahí.
- Me defino como **desarrollador general**: prefiero entender todo el sistema,
  del formato de archivo al kernel, antes que quedarme en una sola capa.
- Mis lenguajes de cabecera son **Rust**, **C** y **Python**.
- Cuando no estoy programando, probablemente estoy con un videojuego.
- Este perfil es donde público mis proyectos y experimentos: si algo te
  interesa, abre un issue y hablamos.

</details>

### 📫 Contacto

La forma más directa es abrir un issue en cualquiera de mis repositorios. Leo
todo.

---

<div align="center">
  <img src="assets/terminal.svg" alt="Terminal de Issiax" width="80%" />
</div>

[docs-UKJ]: https://github.com/unoangel27-oss/docs-UKJ
