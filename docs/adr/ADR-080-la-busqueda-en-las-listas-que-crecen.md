# ADR-080 · Las listas que crecen se buscan en la base, con un filtrado rápido por prefijos de varias palabras

| Versión | Estado | Creado | Actualizado | Etiquetas |
|---|---|---|---|---|
| [1.0.0](https://github.com/Juanchope039/Emprende-Documentation/commits/main/docs/adr/ADR-080-la-busqueda-en-las-listas-que-crecen.md "Historial de cambios") | [✅ Aceptado](../22-documentacion.md#estados-de-un-adr) | 2026-11-28 | 2026-11-28 | [API](../INDICE.md#etiqueta-api) · [Base de datos](../INDICE.md#etiqueta-base-de-datos) · [UX](../INDICE.md#etiqueta-ux) |

## Contexto

Las listas para elegir traen todo y lo pintan en un desplegable sin filtro: los clientes al tomar
un pedido o una cotización, los productos en cada renglón, y el filtro por cliente de la lista de
pedidos. Los listados de pedidos y cotizaciones tampoco se paginan. Con unos cientos de filas se
aguanta; con miles, elegir a «Carlos Garzón» es bajar por una lista que no termina.

La base no tiene con qué buscar: ni `unaccent`, ni `pg_trgm`, ni índices sobre los nombres. El
detalle, con cada archivo y línea, está en el Spike
[Juanchope039/Emprende-MiniApp-MonoRepo#78](https://github.com/Juanchope039/Emprende-MiniApp-MonoRepo/issues/78).

Quien dirige pidió el 2026-11-27 un cuadro de búsqueda dentro del mismo campo, con atajos: «c g» o
«ca gar» tienen que encontrar a «Carlos Garzón». Y fijó cuándo se activa: con más de una palabra y
mínimo 3 caracteres contando el espacio.

## Alternativas consideradas

| Alternativa | A favor | En contra |
|---|---|---|
| Filtrar en el front sobre la lista entera | Responde sin red | La lista entera es justo el problema, y la regla quedaría escrita en el front ([ADR-018](ADR-018-front-sin-decisiones.md)) |
| `ILIKE '%texto%'` sin índice | Nada que mantener | No sabe de palabras ni de tildes, y recorre la tabla entera en cada tecla |
| `pg_trgm` como índice principal | Tolera errores de digitación | «c g» son dos palabras de una letra: no forman trigramas y el índice no se usa |
| Un motor aparte (Meilisearch, Typesense) | Búsqueda muy completa | Otro servicio que pagar, respaldar y sincronizar, para un volumen que PostgreSQL resuelve |
| **`tsvector` con prefijos en la base, y la regla en la API** | Sirve con palabras de cualquier largo, en cualquier orden, con índice | Hay que normalizar las tildes con una función inmutable |

## Decisión

1. **Hay dos modos, y los decide el texto**, después de recortarlo: lo que no es letra ni número
   cuenta como espacio, fuera los espacios de los bordes, y varios seguidos cuentan como uno. Así
   un signo nunca llega a la consulta como operador: «c&g» se busca como «c g».
   - **El filtrado rápido**: dos palabras o más, y mínimo 3 caracteres contando el espacio. Cada
     palabra tiene que ser el comienzo de alguna palabra del registro, en cualquier orden, sin
     tildes ni mayúsculas. «c g» y «ca gar» encuentran a «Carlos Garzón».
   - **El buscador simple**: una sola palabra de 3 letras o más, que tiene que ser el comienzo de
     alguna palabra del registro. «garzon» y «camiseta».
   - Por debajo de eso no se busca: «cg», «ca» o una letra seguida de espacios.
2. **Se busca en la base.** Una función inmutable normaliza (`unaccent` con su diccionario y
   `lower`), y un índice GIN parcial sobre el `tsvector` `simple` del texto normalizado atiende la
   consulta con prefijos (`c:* & g:*`). Lo anulado no se busca.
3. **La regla vive en la API.** El dominio recorta el texto y dice el modo; el adaptador arma la
   consulta con parámetros, nunca concatenando el texto. Cada adaptador dice qué columnas busca.
4. **Cada lista que se busca tiene su consulta** `POST /api/v0/consultas/<recurso>/busqueda`, con
   `{texto, limite}`. Devuelve como máximo 20 y dice si hay más. Primero lo que coincide en orden y
   desde la primera palabra, después lo demás por nombre.
5. **El descriptor le dice al front que el campo se busca**, con la ruta y el mínimo de
   caracteres. El front recorta el texto y no pregunta por debajo del mínimo, pero no decide el
   modo: la API vuelve a juzgar el texto, lee el ajuste de la persona y dice en la respuesta qué
   modo usó.
6. **El filtrado rápido se habilita por persona**, desde su panel de ajustes
   ([ADR-081](ADR-081-los-ajustes-son-de-la-persona.md)). Apagado, queda el buscador simple y no el desplegable de hoy, que no
   aguanta miles de filas.
7. **Sin señal, el campo vuelve al desplegable con lo que hay en la caché**
   ([17 §4](../17-resiliencia-offline-y-cache.md#4-lecturas-sin-conexión)), y lo dice. Repetir la regla en el front para buscar sin red es lo que
   prohíbe el [ADR-018](ADR-018-front-sin-decisiones.md). **La caché sugiere y no decide**: lo que se elige de ella puede estar anulado,
   inactivo o cambiado, así que la escritura que lo usa lo vuelve a validar en la API y en la base
   al llegar, como cualquier otra.
8. **Entran primero clientes y productos**, que son las listas para elegir. Los listados de pedidos,
   cotizaciones y el libro se buscan después, con este mismo molde.

## Justificación

El `tsvector` con prefijos es lo único de lo que hay en PostgreSQL que atiende con índice una
palabra de una letra, y eso es exactamente «c g». Dejar la regla en la API mantiene al front sin
decidir nada, y el descriptor ya es el sitio por donde la API le dice al front qué pintar.

## Consecuencias

- **Positivas:** una sola regla para toda lista grande; las tildes y las mayúsculas dejan de
  importar; la respuesta pesa 20 filas y no la tabla entera.
- **Negativas:** cada índice GIN encarece un poco cada `INSERT` y cada `UPDATE` del nombre; sin señal
  no hay búsqueda, solo la lista que ya se vio.
- **A vigilar:** con «c g» en 10.000 clientes pueden coincidir cientos: el orden de la decisión 4
  tiene que dejar arriba lo útil. Cada índice se justifica con su medición, antes y después
  ([tarea 12.5](../08-plan-de-desarrollo.md#tarea-12-5)), y el que no se justifique se quita.
- **Cuánto cuesta cada búsqueda lo decide el [ADR-082](ADR-082-una-busqueda-no-se-guarda-como-peticion-idempotente.md)**: sin él, cada una dejaría una fila de idempotencia.

## Referencias

- Spikes [Juanchope039/Emprende-MiniApp-MonoRepo#78](https://github.com/Juanchope039/Emprende-MiniApp-MonoRepo/issues/78) y [#79](https://github.com/Juanchope039/Emprende-MiniApp-MonoRepo/issues/79), y el Sprint 12 ([#80](https://github.com/Juanchope039/Emprende-MiniApp-MonoRepo/issues/80)).
- [ADR-018](ADR-018-front-sin-decisiones.md), [ADR-030](ADR-030-contrato-sin-get.md), [ADR-071](ADR-071-el-privilegio-es-del-tamano-del-uso.md).

---

<!-- generado:referenciado-desde · no editar a mano: lo escribe scripts/docs/documentar.mjs -->
**🔗 Referenciado desde:** [03](../03-requisitos-y-bdd.md "03 · Requisitos, reglas de negocio y escenarios BDD") · [04](../04-modelo-de-datos.md "04 · Modelo de datos") · [08](../08-plan-de-desarrollo.md "08 · Plan de desarrollo") · [10](../10-ux-y-mockups.md "10 · Diseño de experiencia y mockups") · [20](../20-contrato-de-api.md "20 · Contrato de la API") · [Contrato](../../contrato/README.md "Contrato de la API · v0.38.1") · [ADR-081](ADR-081-los-ajustes-son-de-la-persona.md "ADR-081 · Los ajustes son de cada persona, se guardan en la base y los cambia ella misma") · [ADR-082](ADR-082-una-busqueda-no-se-guarda-como-peticion-idempotente.md "ADR-082 · Una búsqueda abre su transacción con identidad, pero no se guarda como petición idempotente")
<!-- /generado:referenciado-desde -->
