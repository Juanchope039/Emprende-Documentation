# ADR-081 · Los ajustes son de cada persona, se guardan en la base y los cambia ella misma

| Versión | Estado | Creado | Actualizado | Etiquetas |
|---|---|---|---|---|
| [1.0.0](https://github.com/Juanchope039/Emprende-Documentation/commits/main/docs/adr/ADR-081-los-ajustes-son-de-la-persona.md "Historial de cambios") | [✅ Aceptado](../22-documentacion.md#estados-de-un-adr) | 2026-11-28 | 2026-11-28 | [API](../INDICE.md#etiqueta-api) · [Base de datos](../INDICE.md#etiqueta-base-de-datos) · [Seguridad](../INDICE.md#etiqueta-seguridad) · [UX](../INDICE.md#etiqueta-ux) |

## Contexto

Quien dirige pidió el 2026-11-27 que la búsqueda rápida del [ADR-080](ADR-080-la-busqueda-en-las-listas-que-crecen.md) se pueda habilitar desde un
panel de ajustes de la persona, y que si ese panel no existe se empiece.

No existe. «Configuración» es de Gerencia y trae el respaldo y la auditoría ([10 §4.11](../10-ux-y-mockups.md#411-configuración-solo-gerencia)). Lo personal
vive suelto en el menú de la sesión ([10 §5.3](../10-ux-y-mockups.md#53-la-sesión-en-el-topbar)): el tema, la contraseña, la vista previa y la versión.
La única preferencia que hay, el tema, se guarda en el navegador: en otro computador, o en uno
compartido, no sigue a la persona. La base no tiene dónde guardar una preferencia por persona. El
detalle está en el Spike
[Juanchope039/Emprende-MiniApp-MonoRepo#79](https://github.com/Juanchope039/Emprende-MiniApp-MonoRepo/issues/79).

## Alternativas consideradas

| Alternativa | A favor | En contra |
|---|---|---|
| En el navegador, como el tema | Nada que migrar, funciona sin red | La API no lo ve y no puede armar el descriptor; en un computador compartido el ajuste de una persona es el de todas |
| Una columna por ajuste en `usuarios` | Una sola tabla | Cada ajuste nuevo es una migración de `usuarios`, que es la tabla que más cuida RLS |
| Que lo fije Gerencia para todo el emprendimiento | Un solo sitio | Quien pidió el ajuste es la persona que busca, y cada una trabaja distinto |
| **Una tabla de ajustes por persona, que solo ella lee y cambia** | La API la lee, sigue a la persona, y un ajuste nuevo es una clave más | Una tabla, una política y una ruta más |

## Decisión

1. **Una tabla, `ajustes_de_usuario`**, con una fila por persona y ajuste: `usuario_id`, `clave`,
   `valor` y `actualizado_en`. La clave sale de una lista cerrada, con su restricción con nombre.
2. **Solo la propia fila**: la política de lectura y la de escritura comparan `usuario_id` con la
   identidad de la sesión. Ni Gerencia lee ni cambia los ajustes de otra persona. La concesión es
   del tamaño del uso ([ADR-071](ADR-071-el-privilegio-es-del-tamano-del-uso.md)), y la auditoría la escribe su trigger ([ADR-005](ADR-005-auditoria-por-triggers.md)).
3. **El ajuste que no tiene fila vale lo que diga su valor por omisión**, que vive en la API junto a
   la lista de claves. El de la búsqueda rápida viene **apagado**: quien dirige lo fijó el
   2026-11-28, para medir cómo se usa con quien lo enciende a propósito antes de ofrecerlo a todos.
   Apagado, la persona tiene el buscador simple, no el desplegable.
4. **La API dice qué ajustes hay y cuánto vale cada uno**, con `POST /api/v0/consultas/mis-ajustes`,
   y los cambia con `PUT /api/v0/sesiones/actual/ajustes/{clave}`, junto a la de cambiar la propia
   contraseña. Esa lleva `Idempotency-Key` como toda escritura. El front pinta lo que le llega: no
   conoce la lista.
5. **El panel es «Mis ajustes», en el menú de la sesión** ([10 §5.3](../10-ux-y-mockups.md#53-la-sesión-en-el-topbar)), y no en «Configuración», que es
   de Gerencia y es de todo el emprendimiento. Arranca con la búsqueda rápida.
6. **El tema se queda en el dispositivo por ahora.** Pasarlo a la base cambiaría cómo se pinta la
   pantalla de acceso, que es antes de saber quién es la persona; eso lo decide otra historia.
7. **Sin señal, el panel enseña el último valor leído y encola el cambio**, como cualquier escritura
   ([17 §5](../17-resiliencia-offline-y-cache.md#5-escrituras-sin-conexión-la-cola)).
8. **Dos dispositivos que cambian el mismo ajuste: gana el último que llega a la API.** Es un sí o
   un no de la propia persona, y no hay nada que fusionar. La respuesta trae el valor guardado, y el
   otro dispositivo lo ve al abrir «Mis ajustes» o al pedir el siguiente formulario.
9. **La API nunca toma el `usuario_id` de la petición**: lo pone la identidad de la sesión. Sin
   identidad la base no lee ni escribe ninguna fila, y una persona desactivada conserva su fila,
   que nadie más puede leer.

## Justificación

El ajuste cambia lo que la API le describe al front, así que la API tiene que poder leerlo; y un
ajuste que no sigue a la persona en un computador compartido es un ajuste de la máquina. Una tabla
de claves deja agregar el siguiente ajuste sin tocar `usuarios`.

## Consecuencias

- **Positivas:** el ajuste sigue a la persona en cualquier dispositivo; el panel existe y el
  siguiente ajuste es una clave más.
- **Negativas:** cada descriptor de un formulario con búsqueda lee un ajuste; hay una ruta de
  escritura más que cuidar.
- **A vigilar:** cuántas personas lo encienden. Si conviene que venga encendido, cambiarlo es
  cambiar un valor en la API, no una migración.

## Referencias

- Spike [Juanchope039/Emprende-MiniApp-MonoRepo#79](https://github.com/Juanchope039/Emprende-MiniApp-MonoRepo/issues/79) y el Sprint 12 ([#80](https://github.com/Juanchope039/Emprende-MiniApp-MonoRepo/issues/80)).
- [ADR-006](ADR-006-rls-por-rol.md), [ADR-012](ADR-012-identidad-a-postgres.md), [ADR-018](ADR-018-front-sin-decisiones.md), [ADR-080](ADR-080-la-busqueda-en-las-listas-que-crecen.md).

---

<!-- generado:referenciado-desde · no editar a mano: lo escribe scripts/docs/documentar.mjs -->
**🔗 Referenciado desde:** [03](../03-requisitos-y-bdd.md "03 · Requisitos, reglas de negocio y escenarios BDD") · [04](../04-modelo-de-datos.md "04 · Modelo de datos") · [08](../08-plan-de-desarrollo.md "08 · Plan de desarrollo") · [10](../10-ux-y-mockups.md "10 · Diseño de experiencia y mockups") · [20](../20-contrato-de-api.md "20 · Contrato de la API") · [Contrato](../../contrato/README.md "Contrato de la API · v0.38.1") · [ADR-080](ADR-080-la-busqueda-en-las-listas-que-crecen.md "ADR-080 · Las listas que crecen se buscan en la base, con un filtrado rápido por prefijos de varias palabras")
<!-- /generado:referenciado-desde -->
