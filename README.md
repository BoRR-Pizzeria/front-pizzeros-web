# front-pizzeros-web

Pantalla de confección para pizzeros: cola de cocina y armado de pedidos ingrediente por ingrediente, según el [flujo de confección](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/flujos/confeccion.md).

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-0005](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0005-nomenclatura-de-repositorios.md); todavía sin código.

## Contexto

Parte del sistema [BoRR Pizzería](https://github.com/BoRR-Pizzeria). La arquitectura, los flujos de negocio y las decisiones viven en la [documentación de la organización](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/README.md).

- Es un cliente tonto: muestra la cola y pide transiciones de estado vía su BFF ([bff-pizzeros](https://github.com/BoRR-Pizzeria/bff-pizzeros)); nunca habla con Supabase directo ([ADR-0003](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0003-un-bff-por-aplicacion.md)).
- Plataforma web; un firmware para pantalla dedicada (`front-pizzeros-esp32`) queda como plataforma futura.
- Stack previsto: Cloudflare Pages (framework por definir).

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
