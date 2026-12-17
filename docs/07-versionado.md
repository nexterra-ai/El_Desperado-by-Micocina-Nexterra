# 07 · Versioning — never overwrite

House rule (Chris, 17 Dec 2026): never reformulate over the same piece without conserving versions. Every version keeps its id (v1/v2/v3…), is recoverable, and visual pieces carry a toggle viewer by version id to compare in the same interface. Delivered files carry the version id in the filename; the same name never points at a newer file in chat.

## El Desperado version map (verified by hash)

| Surface | Versions | Story |
|---|---|---|
| Visual client-ready | v1 flow → v2 Brunson → v3 branding → v4 posh lux → v5 +viewer → v6 Gantt/investment | Each conserved, viewer inside |
| One-pager EN | v1 original → v2 Dx@Rest outro → v3 posh lux → v4 Gantt/investment | A4, exactly 1 page |
| Pitch deck EN | v1 11 slides → v2 outro 12 → v3 lux → v4 Gantt/scenarios | Viewer slide-by-slide |
| Dashboard interno | v1 → v2 +package viewer (13 versions) | Internal only |
| Informe ES | v1, 14 pp | Internal |

Exports with id in filename live in `workspace/el-desperado-uk/versiones/` with `MANIFIESTO-VERSIONES.md` (bytes + MD5 per file) and one zip per tanda: 1 diagnóstico base, 2 cliente-ready+branding, 3 posh lux partnership, 4 version viewers. I+D documents travel with their tanda; a version without its equivalent documents is incomplete.

## Viewer standard
Toggle by id, single view, side-by-side A/B, draggable slider, metadata per version (id, date, originating request verbatim, what changed), difference table. If a version has no real capture, say so; never fake an image.

## Round annotation
Every round logs: what Chris asked literally, what was understood, what was sent to the builder, what was done, what was verified, what failed and why, what was learned. Without annotation, a round is not closed.
