# datitles

Títulos y efectos para DaVinci Resolve.

- Edita los Fuses en `src/` con LuaJIT (Lua 5.1) y regenera `Fuses/` con `dev/build`.
- Si cambian las entradas de un Fuse, actualiza sus plantillas. Conserva los IDs y los valores por omisión que mantienen compatibles las líneas de tiempo existentes.
- Valida con `dev/preview` según el [README](README.md#probar-sin-resolve). Si el cambio depende de la API de Fusion, pruébalo en Resolve.
