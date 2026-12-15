# GeoPro · Control del proyecto

## Base aprobada

- Hito 01: concepto aprobado y cerrado por Daniel.
- Hito 02: web pública actualizada y ecosistema circular publicado en https://geopro.ec/#ecosistema-digital (versión Sites 12).
- Hito 03: GeoPro Control interno en Vue, pendiente de construcción.

SmartRisk integra aportes de ocho módulos con análisis humano y revisión especializada. El diagrama público es demostrativo; sus conexiones no acreditan integración operativa.

## Trabajo y dependencias

| Orden | Trabajo | Registro | Estado inicial |
|---|---|---|---|
| 1 | Inventario de herramientas de ocho módulos | [#1](https://github.com/dcoellom2-creator/geopro-smartrisk/issues/1) | En curso: inventario inicial y comprobaciones de lógica; verificación funcional pendiente |
| 2 | Datos comunes y flujo hacia SmartRisk | [#2](https://github.com/dcoellom2-creator/geopro-smartrisk/issues/2) | Pendiente; depende de #1 |
| 3 | Piloto comunitario y geomecánico | [#3](https://github.com/dcoellom2-creator/geopro-smartrisk/issues/3) | Pendiente; depende de #1 y #2 |
| 4 | Panel interno GeoPro Control en Vue | [#4](https://github.com/dcoellom2-creator/geopro-smartrisk/issues/4) | Pendiente; puede comenzar con el modelo de control |

## Reglas de seguimiento

Cada tarea registra objetivo, entregable, responsable confirmado, prioridad, fecha acordada, dependencias, evidencia y criterio de cierre. No asignar fechas o responsables sin acuerdo.

Estados: pendiente → en curso → en revisión → terminado. Bloqueado incluye causa y acción necesaria. Los cambios de estado se registran en la tarea. Terminado exige evidencia y revisión; los porcentajes se calculan desde entregables aceptados, no desde tiempo transcurrido.

[Inventario con evidencias y brechas](INVENTARIO_HERRAMIENTAS.md), corte 8 de noviembre de 2026. La tabla siguiente resume el modelo aprobado; el inventario distingue lo localizado, lo probado y lo pendiente.

## Registro de herramientas

| Módulo | Componente identificado | Estado de desarrollo | Integración con SmartRisk |
|---|---|---|---|
| Comunidad y capacidades | Formulario comunitario | Para piloto; verificar versión | Pendiente de validar |
| Geociencias y amenazas | Formulario geomecánico | Para piloto; verificar versión | Pendiente de validar |
| Infraestructura y servicios | Fichas e inventarios por seleccionar | Propuesto | Pendiente |
| Transporte y accesibilidad | Inventario vial y análisis de redes por seleccionar | Propuesto | Pendiente |
| Agricultura y ganadería | Registros sectoriales por seleccionar | Propuesto | Pendiente |
| Economía y continuidad | Diagnósticos y cadenas productivas por seleccionar | Propuesto | Pendiente |
| Ambiente y territorio | SIG y fuentes por seleccionar | Propuesto | Pendiente |
| Emergencias y MATPEL | Inventarios, fichas y modelación por revisar | Por integrar | Pendiente de validar |

Recursos compartidos: estudios universitarios, drones, fotogrametría, cartografía y fuentes oficiales. Promter Risk apoya formación e intercambio.

## Separación de productos

GeoPro.ec es la presentación pública. GeoPro Control es la gestión interna. Este repositorio público conserva la herramienta geotécnica; la planificación técnica aquí no debe incluir datos confidenciales. El panel interno necesita una decisión de almacenamiento y acceso antes de usar datos reales.

## Referencias

- [GitHub Docs · Issues](https://docs.github.com/en/issues/tracking-your-work-with-issues)
- UNDRR (2015), Marco de Sendai, prioridades 1 y 2.

## Actualización del 15 de diciembre de 2026

La cabina incorpora una sección Ecosistema y proyectos con cinco líneas operativas: consultoría y gestión territorial, emergencias y MATPEL, formación y comunicación, automatización y SIG, gestión comercial y administración. Se preservan los ocho módulos técnicos. Las líneas agrupan tareas locales mediante prefijos estables y permiten navegar al control operativo. Hito 03: cabina implementada con persistencia local; acceso central y sincronización pendientes. El registro Google sigue siendo un destino separado y sujeto a permisos.

Los datos de cartera, clientes, entregas y evidencias privadas deben importarse desde un respaldo local autorizado; no forman parte de este repositorio público. La importación conserva identificadores ya existentes. No se considera validada la integración automática ni se publica un porcentaje global sin criterios de aceptación.
