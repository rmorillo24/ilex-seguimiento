# ilex-seguimiento

Página pública de estado de las solicitudes de Ilex Consulting: `https://seguimiento.ilex-consulting.com/?c=<referencia>`.

- `catalogo.json`: pasos públicos del catálogo de procesos (iguales para todos).
- `estados/<referencia>.json`: eventos de un expediente. Solo `ts`, `paso`, `actor`, `evento` y `publico`.
- **Nunca** se escriben aquí nombres, empresas, correos ni contenido de documentos. El texto `publico` sale de una plantilla fija por subtarea con un hueco numérico.
- `DEMO-2026` es un ejemplo ficticio para enseñar la página.
