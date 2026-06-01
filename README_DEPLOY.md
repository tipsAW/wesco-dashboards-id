# WESCO - Sistema maestro

Sitio estatico para publicar el sistema maestro WESCO.

## Archivos

- `index.html`: acceso protegido al sistema maestro y dashboards I+D.
- `pls.html`: registro operativo PLs por area.

## Acceso

Codigo de ingreso: `MIA381`.

Colecciones Firebase Firestore:

- `wesco_id_activities`: actividades I+D y ordenes PLs tipadas como `pls_order`.

Los registros PLs usan prefijo `pls_` y quedan excluidos de los dashboards I+D.

Actualizacion de despliegue: sistema maestro con acceso a dashboards I+D y registro PLs.
