# formularios

> **Estado: ARCHIVADO (2026-11-28).** Ya no se crean formularios nuevos aquí.

## Por qué se archivó

Los formularios personalizados se reemplazaron por **Google Forms** por dos razones:

1. **Mantenimiento y seguridad.** Este sistema exige mantener el HTML, el backend de Apps Script (lista blanca, honeypot, una implementación nueva por cada cambio) y los permisos sobre BigQuery. Con Google Forms todo eso lo gestiona Google.
2. **Agilidad para ver las respuestas.** Aquí las respuestas solo se leen con SQL (`JSON_VALUE` sobre BigQuery). En Google Forms se ven al momento, en el resumen o en la Sheet vinculada.

## Dependencias que siguen vivas

Al archivar el repo **no se borró nada fuera de él**. Estas piezas siguen existiendo y se dejan a propósito hasta que haga falta ordenar:

| Pieza | Dónde vive | Estado |
|---|---|---|
| Página publicada | GitHub Pages → `https://www.angelgarciadatablog.com/formularios/taller-amigos-pucp/` | Sigue en línea mientras Pages esté activo en este repo |
| Backend | Apps Script `formularios-backend` (cuenta datablog, script.google.com). Copia en [`apps-script/Code.gs`](apps-script/Code.gs) | Implementación `/exec` activa: **se conserva** |
| Datos | BigQuery `datablog-datasets-360.formularios.respuestas` (6 filas del formulario `taller-amigos-pucp`) | **Se conserva**. La cuenta datablog mantiene el rol WRITER sobre el dataset |
| Exclusión en GTM | `RUTAS_EXCLUIDAS = ['/links/', '/formularios/']` en el tag del popup (`GTM-KDXJ37SD`) | Inofensiva; puede quitarse cuando se limpie |

**Para limpiar del todo algún día:** desactivar Pages (o borrar el repo) → archivar la implementación de `formularios-backend` y borrar el script → exportar las respuestas si hacen falta y borrar el dataset `formularios` → quitar `/formularios/` de `RUTAS_EXCLUIDAS` y publicar una versión nueva del contenedor.

---

*Lo que sigue es la documentación original del sistema, como estaba antes de archivarlo.*

Formularios personalizados de `angelgarciadatablog.com`, servidos con GitHub Pages bajo el dominio principal: cada carpeta `<slug>/` queda disponible en `https://www.angelgarciadatablog.com/formularios/<slug>/`.

## Arquitectura

```
Página estática (este repo)  →  POST  →  Apps Script web app  →  BigQuery
GitHub Pages                            cuenta datablog          datablog-datasets-360.formularios.respuestas
```

1. **Frontend**: HTML estático por formulario + `assets/form.css` y `assets/form.js` compartidos. El `<form>` declara su identidad en `data-formulario-id`.
2. **Backend**: web app de Apps Script (cuenta datablog, script standalone `formularios-backend`). Copia de referencia del código en [`apps-script/Code.gs`](apps-script/Code.gs). El deploy real se hace en script.google.com: cada cambio de código requiere una **nueva implementación** para reflejarse en la URL `/exec`.
3. **Datos**: tabla genérica `formularios.respuestas` (proyecto `datablog-datasets-360`). Las respuestas van en una columna de tipo JSON — cualquier formulario nuevo cabe sin cambiar el esquema. La cuenta datablog tiene rol WRITER solo sobre ese dataset (mínimo privilegio).

## Cómo agregar un formulario nuevo

1. Crear carpeta `<slug>/` con su `index.html` (copiar uno existente como base y editar campos; mantener `data-formulario-id="<slug>"`).
2. Agregar el `<slug>` a la lista blanca `FORMULARIOS_VALIDOS` del Apps Script y crear una **nueva implementación**.
3. Commit + push — GitHub Pages publica solo.

## Anti-spam

- Lista blanca de `formulario_id` en el backend.
- Honeypot: campo oculto `website`; si viene lleno, el backend responde ok sin guardar.
- `user_agent` y `pagina` se guardan por fila para poder filtrar basura en SQL.

## Analítica

Cada página incluye el contenedor GTM del sitio principal (`GTM-KDXJ37SD`). Al enviar con éxito se hace `dataLayer.push({event: 'form_submit', formulario_id})`.

## Consultar respuestas

```sql
SELECT timestamp,
       JSON_VALUE(respuestas, '$.nombre')      AS nombre,
       JSON_VALUE(respuestas, '$.expectativa') AS expectativa
FROM `datablog-datasets-360.formularios.respuestas`
WHERE formulario_id = 'taller-amigos-pucp'
ORDER BY timestamp;
```
