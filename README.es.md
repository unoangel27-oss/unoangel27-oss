# Issiax

`unoangel27-oss` · desarrollador general · Venezuela

Construyo cosas que todavía no deberían existir, y luego las hago funcionar.
Casi todo mi trabajo vive en programación de sistemas: formatos de modelos,
runtimes, compiladores y la documentación que los mantiene honestos.

**Stack** Rust · C · Python
**Fuera del teclado** videojuegos

## Qor

> Algunas herramientas se publican. Otras se guardan.

Qor es un lenguaje de programación de sistemas construido alrededor de una idea
incómoda: el lenguaje debería doblarse ante la máquina, no al revés.

Es self-hosted. El compilador está escrito en Qor y se compila a sí mismo. Su
semántica es estricta por diseño: el lenguaje no suaviza lo que la máquina está
haciendo de verdad, y no se parece a lo que la mayoría de los desarrolladores
está acostumbrada. Es difícil de aprender a propósito.

| | |
|---|---|
| Clase | Lenguaje de sistemas |
| Compilador | Self-hosted |
| Semántica | Estricta, explícita |
| Acceso | Privado, uso personal |
| Impacto | Desconocido |

Sin repositorio. Sin documentación pública. Sin binarios. Qor vive en un entorno
cerrado y ahí se queda por ahora. Lo que podría cambiar en la programación de
sistemas, y en cómo se escribe el código convencional, sigue siendo una pregunta
abierta, incluso para mí.

## UKJ

**UKJ** (`.ukj`) es un formato contenedor de modelos: un payload con checksums
más metadatos de subparámetros. El contenedor conoce su propia arquitectura,
hasta el ancho por capa, el tipo de atención, el routing y la cuantización por
rol. Un runtime verifica el payload antes de cargarlo, y rechaza un modelo cuyo
manifiesto no coincida con la realidad.

La especificación vive en [docs-UKJ](https://github.com/unoangel27-oss/docs-UKJ),
una página por tema.

## Cabrita

**Cabrita** es el runtime nativo en Rust para esos archivos: carga con mmap,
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

## Contacto

Abre un issue en cualquiera de mis repositorios. Leo todo.
