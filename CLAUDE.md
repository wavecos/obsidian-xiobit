# CLAUDE.md

Vault de Obsidian de **XIOBIT**, empresa de desarrollo de software. No es un repositorio de código: son notas en Markdown de clientes, productos propios, administración y referencia técnica. Las notas se escriben en **español**.

## Estructura

```
00 Inbox/              Notas nuevas sin clasificar (Obsidian crea aquí las notas nuevas)
10 Clientes/           Una carpeta por cliente
  BISA Seguros Salud Internacional/   Cliente principal actual (marca: Atlas Global Health)
  Mundialmed/
  Wiserkronox/         Proyectos anteriores hechos vía Wiserkronox (BISA Seguros 2024, BISA_PCC04, Malta)
20 Productos/          Productos propios de XIOBIT (Opertivo, Expolinxs)
30 Administración/     Impuestos/, Finanzas/
40 Referencia Técnica/ Guías de herramientas (Neovim/AstroNvim, Java, Next.js)
90 Plantillas/         Plantillas de Obsidian (Reunión, Issue Reportado, Cliente o Proyecto)
attachments/           Adjuntos de notas en la raíz
Inicio.md              Nota de inicio / índice del vault
```

### BISA Seguros Salud Internacional
Producto "Atlas": backend API (Spring Boot), portal web de clientes, portal de agentes/asesores, backoffice, y apps iOS/Android.
- `Atlas Deploy/` es **Producción** (Nginx de BISA en un host separado). `Atlas Deploy Staging/` es **Staging** (todo en un servidor). Los archivos se llaman igual pero son diferentes: no los fusiones.
- `Issues Reportados/`: un archivo por fecha (`Issues YYYY-MM-DD.md`) con lo que reportó el cliente y la respuesta enviada.
- `Reuniones/`, `Modulo Afiliados|Agentes|Backoffice/`, `Reembolsos/`, `Ethical Hacking/`, `implementation_guides/`, `App Stores Submissions/`.

## Convenciones
- **Adjuntos**: `attachmentFolderPath` es `./attachments`, así que cada imagen pegada va a una carpeta `attachments/` junto a la nota. Usa `attachments` (no `attachements`).
- **Enlaces**: wikilinks por nombre de archivo (`[[Nota]]`, `![[imagen.png]]`), sin ruta. Por eso **los nombres de archivo deben ser únicos** en todo el vault. Si mueves una nota, los enlaces siguen funcionando. Si la renombras, actualiza los `[[...]]` que la apuntan (`grep -r "\[\[Nombre"`).
- **Fechas**: `YYYY-MM-DD` en nombres de archivo y en el frontmatter.
- **Nombres**: nombres descriptivos en español. Nada de `Untitled.md`: si aparece uno, ponle nombre según su contenido.
- **Plantillas**: al crear reuniones o issues, sigue el formato de `90 Plantillas/`.

## Git
- El plugin **obsidian-git** hace backups automáticos con mensajes `vault backup: YYYY-MM-DD HH:MM:SS`. Usa ese mismo formato en los commits manuales.
- Remoto: `origin` en GitHub (`wavecos/obsidian-xiobit`), rama `main`.
- `.obsidian/workspace.json` solo guarda el estado de la UI y suele dar conflictos. Al resolverlos, conserva la versión local (`git checkout --ours`).
- Usa `git mv` para mover o renombrar y así conservar el historial.

## Seguridad
- El repo se sube a GitHub. **No agregues contraseñas, tokens ni claves privadas a las notas.**
- Pendiente conocido: `Rodrigo Claros.md` (en la raíz) tiene credenciales en texto plano. El usuario decidió dejarla por ahora. No la copies ni cites su contenido.
- Varias notas de BISA tienen datos sensibles del cliente (usuarios de prueba, endpoints, alcance de Ethical Hacking). Trátalas como confidenciales.
