# ADR-082 · Una búsqueda abre su transacción con identidad, pero no se guarda como petición idempotente

| Versión | Estado | Creado | Actualizado | Etiquetas |
|---|---|---|---|---|
| [1.0.0](https://github.com/Juanchope039/Emprende-Documentation/commits/main/docs/adr/ADR-082-una-busqueda-no-se-guarda-como-peticion-idempotente.md "Historial de cambios") | [✅ Aceptado](../22-documentacion.md#estados-de-un-adr) | 2026-11-28 | 2026-11-28 | [API](../INDICE.md#etiqueta-api) · [Contrato](../INDICE.md#etiqueta-contrato) |

## Contexto

El [ADR-020](ADR-020-idempotencia.md) pide `Idempotency-Key` en toda petición, lea o escriba, y el filtro de idempotencia
guarda cada una con su respuesta, en la misma transacción que abre para la petición. Ese filtro es,
además, el que abre la única transacción de la petición, con la identidad que RLS juzga
([ADR-012](ADR-012-identidad-a-postgres.md)). Solo eximen el ingreso y la renovación de sesión.

La búsqueda del [ADR-080](ADR-080-la-busqueda-en-las-listas-que-crecen.md) pregunta mientras la persona escribe. Aun con 300 ms de espera entre
teclas, buscar «carlos garzon» son varias consultas, y cada una dejaría una fila con 20 resultados
dentro. No hay nada que deduplicar: una búsqueda no tiene efecto, y repetirla da lo que haya en ese
momento.

## Alternativas consideradas

| Alternativa | A favor | En contra |
|---|---|---|
| Dejarlo como está | Nada que cambiar | Una fila con su respuesta por cada búsqueda, que la purga tiene que barrer |
| Eximirla del filtro entero, como el ingreso | Simple | Se queda sin la transacción con identidad: RLS no tendría a quién juzgar |
| Buscar en el front | Ninguna petición | Lo descarta el [ADR-080](ADR-080-la-busqueda-en-las-listas-que-crecen.md) |
| **Que el filtro abra la transacción con identidad y no guarde la fila** | RLS sigue juzgando y no se guarda nada | Una excepción más en el filtro, que hay que nombrar por ruta |

## Decisión

1. **Las rutas que terminan en `/busqueda`, bajo `/api/v0/consultas/`, no se guardan como petición
   idempotente.** Ni la clave, ni la huella, ni la respuesta.
2. **El filtro sí les abre la transacción, con la identidad de la sesión**, como a toda petición
   con sesión: la búsqueda pasa por `ConIdentidad` y RLS la juzga igual que cualquier consulta.
3. **La cabecera `Idempotency-Key` se sigue exigiendo**, para que el front no tenga dos maneras de
   armar una petición. La API la valida y no la guarda.
4. **Solo una consulta puede ser búsqueda.** Una ruta `/busqueda` fuera de `/api/v0/consultas/` no
   existe, y una prueba de la API lo impide: así ninguna escritura queda sin su deduplicación.

## Justificación

La idempotencia existe para que un reintento no cobre dos veces, y una búsqueda no cobra nada. Lo
que no se puede perder es la transacción con identidad, porque de ella depende que la base decida
qué filas se ven. Separar las dos cosas deja la segunda intacta.

## Consecuencias

- **Positivas:** buscar no llena la tabla de peticiones; la identidad y RLS no cambian.
- **Negativas:** el filtro tiene una excepción más, y quien lo lea tiene que encontrarla.
- **A vigilar:** que ninguna ruta de escritura se llame `/busqueda` por accidente: la prueba de la
  decisión 4 es la que lo impide.

## Referencias

- [ADR-020](ADR-020-idempotencia.md), al que este ADR le exceptúa el guardado en las búsquedas.
- [ADR-012](ADR-012-identidad-a-postgres.md), [ADR-030](ADR-030-contrato-sin-get.md), [ADR-080](ADR-080-la-busqueda-en-las-listas-que-crecen.md).

---

<!-- generado:referenciado-desde · no editar a mano: lo escribe scripts/docs/documentar.mjs -->
**🔗 Referenciado desde:** [08](../08-plan-de-desarrollo.md "08 · Plan de desarrollo") · [20](../20-contrato-de-api.md "20 · Contrato de la API") · [Contrato](../../contrato/README.md "Contrato de la API · v0.38.0") · [ADR-020](ADR-020-idempotencia.md "ADR-020 · Idempotencia obligatoria en toda escritura") · [ADR-080](ADR-080-la-busqueda-en-las-listas-que-crecen.md "ADR-080 · Las listas que crecen se buscan en la base, con un filtrado rápido por prefijos de varias palabras")
<!-- /generado:referenciado-desde -->
