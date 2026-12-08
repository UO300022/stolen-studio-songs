# stolen-studio-songs

Canciones para Stolen Studio.

## Estructura

```
indice.json
<id>/instrumental.mp3
<id>/voz.mp3
<id>/cancion.json
```

## indice.json

Lista de canciones. El orden de la lista es el orden en que salen en la app.

```json
{ "canciones": [ { "id": "toxic", "titulo": "Toxic", "artista": "Britney Spears" } ] }
```

`id` es el nombre de la carpeta de la canción.

## cancion.json

```json
{
  "titulo": "Toxic",
  "artista": "Britney Spears",
  "duracion": 198.8,
  "secciones": [
    { "nombre": "Estribillo 1", "inicio": 56.2, "fin": 78.3, "cantable": true, "grupo": "estribillo" }
  ],
  "letra": [
    { "tiempo": 13.72, "texto": "..." }
  ]
}
```

- `duracion`: segundos.
- `secciones`: en orden y sin huecos (el `fin` de una es el `inicio` de la siguiente).
  - `inicio`, `fin`: segundos.
  - `cantable`: `true` si se puede grabar voz en ella.
  - `grupo`: nombre común para las secciones que se cantan igual (`"estribillo"`, `"pre-estribillo"`...), o `""` si no se repite.
- `letra`: líneas en orden de tiempo. `tiempo` es el segundo en que empieza la línea. Un `texto` vacío (`""`) es una pausa. Puede estar vacía (`[]`) si la canción no tiene letra.
