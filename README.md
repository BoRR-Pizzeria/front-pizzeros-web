# front-pizzeros-web

Pantalla de confección para pizzeros: cola de cocina y armado de pedidos ingrediente por ingrediente, según el [flujo de confección](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/flujos/confeccion.md).

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-0005](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0005-nomenclatura-de-repositorios.md); todavía sin código.

## Contexto

Parte del sistema [BoRR Pizzería](https://github.com/BoRR-Pizzeria). La arquitectura, los flujos de negocio y las decisiones viven en la [documentación de la organización](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/README.md).

- Es un cliente tonto: muestra la cola y pide transiciones de estado. **Desde [ADR-0007](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0007-cluster-local-de-cocina-pizzeros.md), habla con el [cluster local](https://github.com/BoRR-Pizzeria/cluster-pizzeros)**, que lo hostea y sincroniza con el cloud; ya no habla con `bff-pizzeros` ni con Supabase directo.
- **Deploy: self-hosted por el cluster** (ya no Cloudflare Pages). El código del front vive acá; el hosting lo provee el cluster.
- Plataforma web; corre en el nodo de confección del cluster.

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
