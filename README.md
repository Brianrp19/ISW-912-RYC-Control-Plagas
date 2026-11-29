# Sistema de Gestión para RYC Control de Plagas

**Universidad Técnica Nacional**\
Sede Regional San Carlos

| Información | Detalle                                       |
| ----------- | --------------------------------------------- |
| Curso       | Administración de Proyectos Informáticos      |
| Proyecto    | Sistema de Gestión para RYC Control de Plagas |
| Profesora   | Yesenia Calvo Araya                           |
| Profesor    | Deiver Cubero Molina                          |

**Integrantes**

- Brian Rodríguez Pérez
- Jeremy Rodríguez Esquivel

---

## Contenido

- [Sistema de Gestión para RYC Control de Plagas](#sistema-de-gestión-para-ryc-control-de-plagas)
  - [Contenido](#contenido)
  - [Semana 1 · Definición del proyecto](#semana-1--definición-del-proyecto)
    - [Problema](#problema)
    - [Proyecto propuesto](#proyecto-propuesto)
    - [Valor esperado](#valor-esperado)
    - [Objetivo general](#objetivo-general)
    - [Objetivos específicos](#objetivos-específicos)
  - [Bitácora de cambios del proyecto](#bitácora-de-cambios-del-proyecto)
    - [Archivos incorporados y eliminados](#archivos-incorporados-y-eliminados)
    - [Historial de commits y entregas](#historial-de-commits-y-entregas)
    - [Correcciones de la entrega del 05/11/2026](#correcciones-de-la-entrega-del-05112026)
  - [Semana 2 · Taller: interesados de nuestro proyecto](#semana-2--taller-interesados-de-nuestro-proyecto)
    - [Contexto y restricciones del proyecto](#contexto-y-restricciones-del-proyecto)
    - [Registro de interesados](#registro-de-interesados)
    - [Justificación de valoraciones relevantes](#justificación-de-valoraciones-relevantes)
    - [Mapa Poder–Interés](#mapa-poderinterés)
    - [Tres interesados críticos y su involucramiento](#tres-interesados-críticos-y-su-involucramiento)
    - [Preguntas de análisis de interesados](#preguntas-de-análisis-de-interesados)
      - [¿A quién debemos involucrar primero?](#a-quién-debemos-involucrar-primero)
      - [¿Quién puede bloquear una decisión?](#quién-puede-bloquear-una-decisión)
      - [¿Quién necesita información frecuente?](#quién-necesita-información-frecuente)
      - [¿Qué interesado estamos subestimando?](#qué-interesado-estamos-subestimando)
      - [¿Qué conflicto de expectativas puede aparecer?](#qué-conflicto-de-expectativas-puede-aparecer)
    - [Enfoque de gestión del proyecto](#enfoque-de-gestión-del-proyecto)
  - [Semana 3 Planeamiento del proyecto](#semana-3-planeamiento-del-proyecto)
    - [Alcance y organización de la información](#alcance-y-organización-de-la-información)
      - [Cuenta, cliente y asociación](#cuenta-cliente-y-asociación)
      - [Atención sin cuenta: recorrido principal](#atención-sin-cuenta-recorrido-principal)
      - [Atención con cuenta: recorrido opcional](#atención-con-cuenta-recorrido-opcional)
    - [Landing Page y contacto por WhatsApp](#landing-page-y-contacto-por-whatsapp)
      - [Contenido y recorrido](#contenido-y-recorrido)
      - [Formulario breve para preparar el mensaje](#formulario-breve-para-preparar-el-mensaje)
    - [Necesidades de los usuarios y resultados esperados](#necesidades-de-los-usuarios-y-resultados-esperados)
      - [Necesidades de las personas interesadas y los clientes](#necesidades-de-las-personas-interesadas-y-los-clientes)
      - [Necesidades de César](#necesidades-de-césar)
      - [Necesidades de RYC como empresa](#necesidades-de-ryc-como-empresa)
    - [Registro e inicio de sesión](#registro-e-inicio-de-sesión)
      - [Campos del registro](#campos-del-registro)
      - [Opciones del login](#opciones-del-login)
      - [Validación de formularios y seguridad de las cuentas](#validación-de-formularios-y-seguridad-de-las-cuentas)
        - [Mensajes al completar los formularios](#mensajes-al-completar-los-formularios)
        - [Páginas y funciones de acceso](#páginas-y-funciones-de-acceso)
        - [Medidas para proteger las cuentas](#medidas-para-proteger-las-cuentas)
    - [Diseño y comportamiento en dispositivos](#diseño-y-comportamiento-en-dispositivos)
      - [Dirección visual](#dirección-visual)
      - [Colores](#colores)
      - [Tipografía](#tipografía)
      - [Login](#login)
      - [Presentación de la administración y el portal](#presentación-de-la-administración-y-el-portal)
    - [Experiencia de uso de César](#experiencia-de-uso-de-césar)
      - [Registro por etapas y reutilización](#registro-por-etapas-y-reutilización)
      - [Guardado de formularios](#guardado-de-formularios)
      - [Acciones y estado](#acciones-y-estado)
    - [Empresas, sedes y cuentas](#empresas-sedes-y-cuentas)
      - [Permisos de consulta y solicitud](#permisos-de-consulta-y-solicitud)
      - [Ejemplo de acceso por sede](#ejemplo-de-acceso-por-sede)
      - [Justificación](#justificación)
    - [Asociación mediante ID](#asociación-mediante-id)
    - [Consultoría y aceptación del servicio](#consultoría-y-aceptación-del-servicio)
      - [Precio de la consultoría](#precio-de-la-consultoría)
      - [Formulario de consultoría](#formulario-de-consultoría)
      - [Estados de la consultoría](#estados-de-la-consultoría)
      - [Cómo se registra la aceptación del trabajo](#cómo-se-registra-la-aceptación-del-trabajo)
      - [Orden y situación financiera](#orden-y-situación-financiera)
      - [Datos del reporte de pago](#datos-del-reporte-de-pago)
      - [Comunicación y seguimiento de los pagos](#comunicación-y-seguimiento-de-los-pagos)
      - [Archivos, permisos y alcance comercial](#archivos-permisos-y-alcance-comercial)
    - [Clientes, ubicaciones y servicios](#clientes-ubicaciones-y-servicios)
      - [Cliente particular](#cliente-particular)
      - [Empresa](#empresa)
      - [Servicio realizado](#servicio-realizado)
    - [Plagas, productos y tratamientos](#plagas-productos-y-tratamientos)
      - [Catálogo de plagas](#catálogo-de-plagas)
      - [Catálogo de productos](#catálogo-de-productos)
      - [Registro del tratamiento](#registro-del-tratamiento)
      - [Publicación del historial](#publicación-del-historial)
    - [Visitas y calendario](#visitas-y-calendario)
      - [Datos de una visita](#datos-de-una-visita)
      - [Reglas](#reglas)
      - [Presentación](#presentación)
    - [Información histórica](#información-histórica)
    - [Tecnología, alojamiento y entrega](#tecnología-alojamiento-y-entrega)
      - [Tecnologías](#tecnologías)
      - [Alojamiento de la demostración y del piloto](#alojamiento-de-la-demostración-y-del-piloto)
      - [Respaldo y entrega](#respaldo-y-entrega)
    - [Páginas del sistema y su contenido](#páginas-del-sistema-y-su-contenido)
      - [Convenciones de presentación](#convenciones-de-presentación)
      - [Mensajes de validación de campos](#mensajes-de-validación-de-campos)
      - [Navegación](#navegación)
        - [Enlaces entre páginas de distintos sprints](#enlaces-entre-páginas-de-distintos-sprints)
      - [Cómo se organiza cada página](#cómo-se-organiza-cada-página)
      - [Landing Page y acceso a la aplicación web](#landing-page-y-acceso-a-la-aplicación-web)
        - [Landing Page de RYC](#landing-page-de-ryc)
          - [Formulario de contacto por WhatsApp](#formulario-de-contacto-por-whatsapp)
        - [Inicio de sesión](#inicio-de-sesión)
        - [Crear cuenta](#crear-cuenta)
        - [Recuperar acceso](#recuperar-acceso)
        - [Cambiar contraseña por recuperación](#cambiar-contraseña-por-recuperación)
      - [Portal del cliente](#portal-del-cliente)
        - [Panel del cliente](#panel-del-cliente)
          - [Verificación del correo en el portal](#verificación-del-correo-en-el-portal)
          - [Solicitudes y seguimiento del cliente](#solicitudes-y-seguimiento-del-cliente)
          - [Formulario de consultoría del portal](#formulario-de-consultoría-del-portal)
          - [Formulario de nueva visita](#formulario-de-nueva-visita)
          - [Propuesta del trabajo y decisión del cliente](#propuesta-del-trabajo-y-decisión-del-cliente)
          - [Próximas visitas y solicitud de cambios](#próximas-visitas-y-solicitud-de-cambios)
          - [Historial de servicios del cliente](#historial-de-servicios-del-cliente)
        - [Pagos y documentos](#pagos-y-documentos)
          - [Pagos y reportes del cliente](#pagos-y-reportes-del-cliente)
          - [Datos de facturación de la orden](#datos-de-facturación-de-la-orden)
          - [Documentos y descargas del cliente](#documentos-y-descargas-del-cliente)
      - [Administración de César](#administración-de-césar)
        - [Panel de administración de César](#panel-de-administración-de-césar)
          - [Registro rápido de un contacto](#registro-rápido-de-un-contacto)
          - [Consultorías y propuesta del trabajo](#consultorías-y-propuesta-del-trabajo)
          - [Nuevas visitas y cambios por revisar](#nuevas-visitas-y-cambios-por-revisar)
          - [Programación y estado de una visita](#programación-y-estado-de-una-visita)
          - [Servicio y tratamiento realizado](#servicio-y-tratamiento-realizado)
          - [Pagos y documentos dentro de la ficha de atención](#pagos-y-documentos-dentro-de-la-ficha-de-atención)
        - [Clientes](#clientes)
          - [Formulario de cliente particular o empresa](#formulario-de-cliente-particular-o-empresa)
          - [Ficha del cliente y cuentas autorizadas](#ficha-del-cliente-y-cuentas-autorizadas)
          - [Ubicaciones del cliente](#ubicaciones-del-cliente)
          - [Registro de servicios anteriores](#registro-de-servicios-anteriores)
        - [Calendario](#calendario)
        - [Catálogos](#catálogos)
        - [Cobros y documentos](#cobros-y-documentos)
          - [Revisión de pagos recibidos](#revisión-de-pagos-recibidos)
          - [Recibos no fiscales](#recibos-no-fiscales)
          - [Documentos fiscales de la atención](#documentos-fiscales-de-la-atención)
          - [Entrega de documentos de la atención](#entrega-de-documentos-de-la-atención)
      - [Cuenta compartida por portal y administración](#cuenta-compartida-por-portal-y-administración)
        - [Mi cuenta](#mi-cuenta)
    - [Comprobaciones del sistema](#comprobaciones-del-sistema)
  - [Semana 4 · Interacción e integración entre procesos](#semana-4--interacción-e-integración-entre-procesos)
  - [Semana 5 · Integración, DoD y Sprint Backlogs](#semana-5--integración-dod-y-sprint-backlogs)
    - [Product Backlog priorizado](#product-backlog-priorizado)
    - [Criterios utilizados para priorizar](#criterios-utilizados-para-priorizar)
    - [Criterios de terminación y aceptación](#criterios-de-terminación-y-aceptación)
    - [Sprints y Sprint Backlogs](#sprints-y-sprint-backlogs)
      - [Sprint 1: base técnica, acceso completo, Landing y catálogos](#sprint-1-base-técnica-acceso-completo-landing-y-catálogos)
      - [Sprint 2: clientes, cobros y documentos completos](#sprint-2-clientes-cobros-y-documentos-completos)
      - [Sprint 3: agenda y atención administrativa completas](#sprint-3-agenda-y-atención-administrativa-completas)
      - [Sprint 4: Panel del cliente completo y respaldos](#sprint-4-panel-del-cliente-completo-y-respaldos)
      - [Sprint 5: Pagos y documentos, validación integral y cierre](#sprint-5-pagos-y-documentos-validación-integral-y-cierre)
    - [Backlog técnico de implementación](#backlog-técnico-de-implementación)
      - [Simbología de las historias y las tareas](#simbología-de-las-historias-y-las-tareas)
      - [Dependencias de construcción y reglas de uso](#dependencias-de-construcción-y-reglas-de-uso)
      - [H01: Conocer RYC y contactar desde la Landing Page](#h01-conocer-ryc-y-contactar-desde-la-landing-page)
      - [H02: Iniciar sesión en la aplicación web](#h02-iniciar-sesión-en-la-aplicación-web)
      - [H03: Crear una cuenta de cliente](#h03-crear-una-cuenta-de-cliente)
      - [H04: Recuperar el acceso desde Olvidé mi contraseña](#h04-recuperar-el-acceso-desde-olvidé-mi-contraseña)
      - [H05: Consultar mi resumen y gestionar mis atenciones](#h05-consultar-mi-resumen-y-gestionar-mis-atenciones)
      - [H06: Consultar mis pagos y documentos](#h06-consultar-mis-pagos-y-documentos)
      - [H07: Consultar pendientes y gestionar las atenciones](#h07-consultar-pendientes-y-gestionar-las-atenciones)
      - [H08: Consultar y administrar Mi cuenta](#h08-consultar-y-administrar-mi-cuenta)
      - [H09: Gestionar clientes, ubicaciones y cuentas autorizadas](#h09-gestionar-clientes-ubicaciones-y-cuentas-autorizadas)
      - [H10: Programar visitas y administrar la disponibilidad](#h10-programar-visitas-y-administrar-la-disponibilidad)
      - [H11: Administrar los catálogos de plagas y productos](#h11-administrar-los-catálogos-de-plagas-y-productos)
      - [H12: Verificar cobros y gestionar documentos y entregas](#h12-verificar-cobros-y-gestionar-documentos-y-entregas)
      - [Componentes y tareas comunes](#componentes-y-tareas-comunes)
        - [Preparación inicial de la aplicación web](#preparación-inicial-de-la-aplicación-web)
        - [Componentes utilizados en las páginas](#componentes-utilizados-en-las-páginas)
        - [Pruebas de la aplicación web](#pruebas-de-la-aplicación-web)
        - [Entorno de entrega y respaldos](#entorno-de-entrega-y-respaldos)
        - [Guía, aceptación y cierre](#guía-aceptación-y-cierre)
      - [Reutilización y comprobación de los componentes comunes](#reutilización-y-comprobación-de-los-componentes-comunes)
    - [Historias de usuario desarrolladas — Especificación formal según plantilla](#historias-de-usuario-desarrolladas--especificación-formal-según-plantilla)
      - [Introducción y metodología de desarrollo](#introducción-y-metodología-de-desarrollo)
      - [Historia H01: Conocer RYC y contactar desde la Landing Page](#historia-h01-conocer-ryc-y-contactar-desde-la-landing-page)
      - [Historia H02: Iniciar sesión en la aplicación web](#historia-h02-iniciar-sesión-en-la-aplicación-web)
      - [Historia H03: Crear una cuenta de cliente](#historia-h03-crear-una-cuenta-de-cliente)
      - [Historia H04: Recuperar el acceso desde Olvidé mi contraseña](#historia-h04-recuperar-el-acceso-desde-olvidé-mi-contraseña)
      - [Historia H05: Consultar mi resumen y gestionar mis atenciones](#historia-h05-consultar-mi-resumen-y-gestionar-mis-atenciones)
        - [H05.1 — Solicitar consultorías con correo verificado](#h051--solicitar-consultorías-con-correo-verificado)
        - [H05.2 — Solicitar nuevas visitas y cambios de agenda](#h052--solicitar-nuevas-visitas-y-cambios-de-agenda)
        - [H05.3 — Consultar solicitudes y decidir propuestas](#h053--consultar-solicitudes-y-decidir-propuestas)
        - [H05.4 — Consultar resumen e historial de atenciones](#h054--consultar-resumen-e-historial-de-atenciones)
      - [Historia H06: Consultar mis pagos y documentos](#historia-h06-consultar-mis-pagos-y-documentos)
      - [Historia H07: Consultar pendientes y gestionar las atenciones](#historia-h07-consultar-pendientes-y-gestionar-las-atenciones)
        - [H07.1 — Registrar contactos y valorar consultorías](#h071--registrar-contactos-y-valorar-consultorías)
        - [H07.2 — Gestionar consultorías y comprobar el anticipo](#h072--gestionar-consultorías-y-comprobar-el-anticipo)
        - [H07.3 — Registrar el tratamiento y las recomendaciones reales](#h073--registrar-el-tratamiento-y-las-recomendaciones-reales)
        - [H07.4 — Publicar y corregir atenciones desde el panel operativo](#h074--publicar-y-corregir-atenciones-desde-el-panel-operativo)
      - [Historia H08: Consultar y administrar Mi cuenta](#historia-h08-consultar-y-administrar-mi-cuenta)
      - [Historia H09: Gestionar clientes, ubicaciones y cuentas autorizadas](#historia-h09-gestionar-clientes-ubicaciones-y-cuentas-autorizadas)
        - [H09.1 — Registrar y mantener clientes particulares y empresas](#h091--registrar-y-mantener-clientes-particulares-y-empresas)
        - [H09.2 — Administrar ubicaciones y frecuencias de visita](#h092--administrar-ubicaciones-y-frecuencias-de-visita)
        - [H09.3 — Asociar y revocar cuentas con permisos por sede](#h093--asociar-y-revocar-cuentas-con-permisos-por-sede)
        - [H09.4 — Incorporar antecedentes y clasificarlos por sede](#h094--incorporar-antecedentes-y-clasificarlos-por-sede)
      - [Historia H10: Programar visitas y administrar la disponibilidad](#historia-h10-programar-visitas-y-administrar-la-disponibilidad)
      - [Historia H11: Administrar los catálogos de plagas y productos](#historia-h11-administrar-los-catálogos-de-plagas-y-productos)
      - [Historia H12: Verificar cobros y gestionar documentos y entregas](#historia-h12-verificar-cobros-y-gestionar-documentos-y-entregas)
        - [H12.1 — Confirmar, rechazar y corregir cobros](#h121--confirmar-rechazar-y-corregir-cobros)
        - [H12.2 — Guardar y versionar recibos de pagos confirmados](#h122--guardar-y-versionar-recibos-de-pagos-confirmados)
        - [H12.3 — Custodiar facturas electrónicas externas y correcciones](#h123--custodiar-facturas-electrónicas-externas-y-correcciones)
        - [H12.4 — Registrar la entrega de documentos y recomendaciones](#h124--registrar-la-entrega-de-documentos-y-recomendaciones)
      - [Resumen de estimaciones y prioridades del Product Backlog](#resumen-de-estimaciones-y-prioridades-del-product-backlog)
      - [Consideraciones sobre la Definition of Done y entrega progresiva](#consideraciones-sobre-la-definition-of-done-y-entrega-progresiva)
      - [Conclusión](#conclusión)
  - [Semana 6 · Estimación y planificación de entregas](#semana-6--estimación-y-planificación-de-entregas)
    - [Matriz de estimación en puntos de historia](#matriz-de-estimación-en-puntos-de-historia)
      - [Formalización de los puntos de historia](#formalización-de-los-puntos-de-historia)
    - [Desglose de puntos de las historias subdivididas](#desglose-de-puntos-de-las-historias-subdivididas)
    - [Estimación y asignación de las tareas](#estimación-y-asignación-de-las-tareas)
    - [Equipo profesional y capacidad](#equipo-profesional-y-capacidad)
      - [Puestos, experiencia y dedicación](#puestos-experiencia-y-dedicación)
      - [Disponibilidad y carga por sprint](#disponibilidad-y-carga-por-sprint)
      - [Secuencia, capacidad y sensibilidad del plazo](#secuencia-capacidad-y-sensibilidad-del-plazo)
    - [Presupuesto del proyecto simulado](#presupuesto-del-proyecto-simulado)
      - [Tarifas profesionales y costo del equipo](#tarifas-profesionales-y-costo-del-equipo)
      - [Infraestructura y operación prevista](#infraestructura-y-operación-prevista)
      - [Presupuesto total y distribución](#presupuesto-total-y-distribución)
    - [Supuestos, dependencias y riesgos de la estimación](#supuestos-dependencias-y-riesgos-de-la-estimación)
    - [Capacidad y cierre en cinco sprints](#capacidad-y-cierre-en-cinco-sprints)
    - [Cronograma de entregas (Release Plan)](#cronograma-de-entregas-release-plan)
      - [Seguimiento de puntos aceptados](#seguimiento-de-puntos-aceptados)
  - [Semana 7 · Calidad, recursos humanos y comunicación](#semana-7--calidad-recursos-humanos-y-comunicación)
    - [Plan de Comunicaciones](#plan-de-comunicaciones)
      - [Interesados y comunicaciones académicas](#interesados-y-comunicaciones-académicas)
      - [Comunicación del escenario profesional](#comunicación-del-escenario-profesional)
      - [Canales, respuestas y registro de decisiones](#canales-respuestas-y-registro-de-decisiones)
      - [Escalamiento de impedimentos y conflictos](#escalamiento-de-impedimentos-y-conflictos)
    - [Tablero de Trabajo del Sprint 1](#tablero-de-trabajo-del-sprint-1)
      - [Columnas, límites y responsabilidades](#columnas-límites-y-responsabilidades)
      - [Vista del tablero](#vista-del-tablero)
      - [Carga inicial y condición de terminado](#carga-inicial-y-condición-de-terminado)
      - [Reglas de movimiento y bloqueos](#reglas-de-movimiento-y-bloqueos)
      - [Tarjetas del Sprint 1](#tarjetas-del-sprint-1)
        - [Tarjeta H01: Landing Page](#tarjeta-h01-landing-page)
        - [Tarjeta H02: Inicio de sesión](#tarjeta-h02-inicio-de-sesión)
        - [Tarjeta H03: Registro de cliente](#tarjeta-h03-registro-de-cliente)
        - [Tarjeta H04: Recuperación de acceso](#tarjeta-h04-recuperación-de-acceso)
        - [Tarjeta H08: Mi cuenta](#tarjeta-h08-mi-cuenta)
        - [Tarjeta H11: Catálogos](#tarjeta-h11-catálogos)
      - [Componentes comunes y seguimiento](#componentes-comunes-y-seguimiento)
    - [Relación con calidad y recursos](#relación-con-calidad-y-recursos)
  - [Semana 8 · Riesgos y adquisiciones](#semana-8--riesgos-y-adquisiciones)
    - [Criterios de valoración de riesgos](#criterios-de-valoración-de-riesgos)
    - [Matriz de Riesgos](#matriz-de-riesgos)
      - [Mapa de calor de riesgos](#mapa-de-calor-de-riesgos)
    - [Plan de Mitigación](#plan-de-mitigación)
      - [Respuesta prioritaria R02: margen de cierre](#respuesta-prioritaria-r02-margen-de-cierre)
      - [Respuesta prioritaria R01: decisiones del negocio](#respuesta-prioritaria-r01-decisiones-del-negocio)
      - [Respuestas para los demás riesgos](#respuestas-para-los-demás-riesgos)
      - [Fechas de revisión y riesgo residual](#fechas-de-revisión-y-riesgo-residual)
    - [Acciones de riesgo en los Sprint Backlogs](#acciones-de-riesgo-en-los-sprint-backlogs)
    - [Adquisiciones críticas y plan de salida](#adquisiciones-críticas-y-plan-de-salida)
    - [Monitoreo y actualización de riesgos](#monitoreo-y-actualización-de-riesgos)
  - [Semana 9 · Funciones, responsabilidades y equipo del proyecto](#semana-9--funciones-responsabilidades-y-equipo-del-proyecto)
    - [Roles de la simulación](#roles-de-la-simulación)
    - [Acta de Sprint Review del Sprint 1](#acta-de-sprint-review-del-sprint-1)
      - [Incremento y comprobación de la DoD](#incremento-y-comprobación-de-la-dod)
      - [Retroalimentación y decisiones sobre el backlog](#retroalimentación-y-decisiones-sobre-el-backlog)
    - [Acta de Sprint Retrospective del Sprint 1](#acta-de-sprint-retrospective-del-sprint-1)
      - [Observaciones y seguimiento anterior](#observaciones-y-seguimiento-anterior)
      - [Acciones de mejora para el Sprint 2](#acciones-de-mejora-para-el-sprint-2)
  - [Semana 10 · Liderazgo, toma de decisiones y manejo de conflictos](#semana-10--liderazgo-toma-de-decisiones-y-manejo-de-conflictos)
    - [Registro de Solicitudes de Cambio](#registro-de-solicitudes-de-cambio)
      - [Flujo de gestión de cambios](#flujo-de-gestión-de-cambios)
      - [Solicitudes registradas](#solicitudes-registradas)
    - [Working Agreements](#working-agreements)
      - [Evaluación mediante puño de cinco](#evaluación-mediante-puño-de-cinco)
      - [Seguimiento de los acuerdos](#seguimiento-de-los-acuerdos)

---

## Semana 1 · Definición del proyecto

> **Fecha lectiva de referencia:** miércoles 16 de septiembre de 2026, correspondiente a la Semana 1.
>
> **Resumen:** Identificación del problema, propuesta del sistema web, valor esperado y definición de objetivos generales y específicos.

### Problema

RYC conserva clientes, visitas, plagas, productos y próximas fumigaciones en medios dispersos. Cuesta consultar tratamientos, frecuencias y fechas de regreso. Los clientes dependen de llamadas o mensajes para conocer sus servicios y solicitar atención.

### Proyecto propuesto

Planificar y simular la construcción de una aplicación web con una página pública de presentación (Landing Page), Administración de César y un Portal del cliente
opcional. Las funciones siguientes describen el producto que construiría el equipo profesional del escenario.

La página pública presentará información real de RYC y facilitará el contacto por WhatsApp sin cuenta. César gestionará clientes, empresas, ubicaciones,
solicitudes, agenda, servicios, tratamientos, pagos y documentos desde celular y computadora.

RYC atiende en toda Costa Rica. La consultoría inicial será gratuita en el cantón de San Carlos; fuera se cotizará y cobrará completamente antes de la visita. El trabajo requiere 50% antes de iniciar
y 50% al finalizar, verificados por César.

Facturas y documentos se emitirán externamente y se entregarán sin exigir cuenta. Quien se registre podrá consultar el historial autorizado, solicitar atención o
informar pagos; César asociará registros existentes mediante el ID, con acceso por empresa o sede.

### Valor esperado

Centralizar el seguimiento de clientes, tratamientos y próximas visitas, y facilitar la consulta y solicitud de atención desde el portal opcional.

### Objetivo general

Planificar y simular el desarrollo del sistema web de RYC para gestionar clientes, visitas y tratamientos, con portal opcional, definiendo tareas, equipo, presupuesto y aceptación para completarlo en diez semanas y cinco sprints.

### Objetivos específicos

Capacidades previstas del producto:

- Presentar servicios, operador, zonas y condiciones reales; facilitar WhatsApp directo o con mensaje preparado, sin registro.
- Gestionar particulares, empresas y ubicaciones con o sin cuenta; reunir contactos de César y solicitudes del portal.
- Aplicar consultoría gratuita en San Carlos y cotización con pago previo fuera; trabajo con 50% de anticipo y saldo al finalizar.
- Verificar SINPE, efectivo y transferencias sin duplicar dinero; consultar confirmados por periodo y moneda.
- Conservar servicios, plagas, productos, cantidades, tratamientos y recomendaciones reales, con historial por cliente/lugar, agenda y seguimiento según frecuencia acordada.
- Facilitar las tareas de César en celular y computadora, reutilizando datos.
- Adjuntar documentos fiscales externos y registrar su entrega y la de recomendaciones sin exigir cuenta.
- Ofrecer portal opcional para solicitudes, reportes de pago y consulta de historial, pagos, documentos y próximas visitas.
- Asociar historial por ID sin duplicarlo; autorizar toda una empresa o solo la sede asignada.

## Bitácora de cambios del proyecto

> **Fuente:** El historial de Git de `main` anterior a R26 comprende hasta `c47bb7f`. R26 reúne los siete commits siguientes, hasta `793fdc4`. R27 documenta la asignación de roles y su presupuesto el 28/11/2026; los cambios editoriales posteriores al corte de R26 pueden consultarse en el historial de Git. Los archivos agregados (A), modificados (M) o eliminados (D) se comparan con el primer padre de cada commit; las diferencias respecto de otra rama se explican aparte.

### Archivos incorporados y eliminados

| Archivo | Incorporado en | Eliminado en | Estado actual | Observación |
| --- | --- | --- | --- | --- |
| `README.md` | `146f5b3` | — | Vigente | Expediente principal; sus modificaciones se registran abajo. La fusión `8e555d3` conserva la versión de su primer padre. |
| `img/mapa-poder-interes.png` | `33f3266` | — | Vigente | Mapa Poder–Interés de la Semana 2. |
| `CHANGELOG.md` | `ec8cc4c` | `66c115e` | Eliminado | Historial de cambios de la Semana 7; al eliminarse, se retiraron sus enlaces del README. |
| `docs/semana-07/tablero-sprint-1.md` | `ec8cc4c` | `66c115e` | Eliminado | Tablero del Sprint 1; su contenido se integró en la sección [Tablero de Trabajo del Sprint 1](#tablero-de-trabajo-del-sprint-1) del README. |

### Historial de commits y entregas

La numeración R01–R25 clasifica retrospectivamente las revisiones documentales en el orden de este historial. Es independiente de las etiquetas y publicaciones de Git. La fusión `8e555d3` conserva la revisión del primer padre. R26 agrupa los commits de su revisión documental; R27 identifica la actualización de roles y costos. La columna Semana identifica el tema académico de cada cambio a partir del contenido, incluso cuando la sección recibió su numeración definitiva más tarde.

| Fecha | Versión documental | Semana académica | Commit o entrega | Autor | Cambio | Archivos | Secciones agregadas, reemplazadas o retiradas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 26/09/2026 | R01 | 1 | `146f5b3` | Brian Rodríguez Pérez | Semana 1: definición inicial del proyecto | A `README.md` | Problema, proyecto propuesto, valor esperado y objetivos. |
| 26/09/2026 | R02 | 1–2 (transversal) | `33f3266` | jrodriguezes | Taller de la Semana 2 | M `README.md`; A `img/mapa-poder-interes.png` | Agrega el índice y la Semana 2 (registro de interesados, mapa Poder–Interés, preguntas de análisis y enfoque de gestión); da formato de secciones a la Semana 1. |
| 04/10/2026 | R03 | 3 | `0eab7cf` | jrodriguezes | Planeamiento de la Semana 3 | M `README.md` | Agrega la Semana 3: alcance, página pública, registro e ingreso, diseño, empresas y sedes, consultoría, visitas, tecnología, páginas y comprobaciones. |
| 05/10/2026 | R04 | 4 (planificación) | `1dbdacf` | Brian Rodriguez | Cronograma general | M `README.md` | Agrega «Cronograma general del proyecto». |
| 13/10/2026 | R05 | 4 | `299fd90` | Brian Rodriguez | Semana 4 inicial | M `README.md` | Agrega la Semana 4 con Product Backlog inicial, Sprint Goal, Sprint Backlog y seguimiento del sprint. |
| 16/10/2026 | R06 | 4 | `3066ddf` | jrodriguezes | Planificación de 10 semanas y 5 sprints | M `README.md` | En una rama paralela, agrega la Semana 4 con Product Backlog priorizado, Sprints y Sprint Backlogs y backlog técnico. |
| 16/10/2026 | R06 (primer padre) | 4 | `8e555d3` | jrodriguezes | Fusión de ramas | Sin cambios respecto del primer padre (`3066ddf`) | Integra la rama de `299fd90` conservando íntegramente el árbol de `3066ddf`. El cronograma general y la Semana 4 inicial de la rama entrante no se incorporan; no son eliminaciones nuevas respecto del primer padre. |
| 18/10/2026 | R07 | 3–4 (transversal) | `d0bb8cb` | jrodriguezes | Reorganización de historias, tareas y planificación | M `README.md` | «Página pública y contacto por WhatsApp» pasa a «Landing Page y contacto por WhatsApp»; agrega equipo profesional, presupuesto y alcance de la simulación; **se retira** «Preparación de cada sprint y capacidad». |
| 21/10/2026 | R08 | 3–4 (transversal) | `5da0e0f` | jrodriguezes | Coherencia, dependencias y reglas | M `README.md` | **Se retiran** «Alcance de la simulación y entrega académica», «Mecanismo de seguimiento del Sprint», «Tratamiento de cambios durante el Sprint», «Interacción entre los procesos», «Integración y toma de decisiones» y «Resultado documentado en la Semana 4». |
| 21/10/2026 | R09 | 5 (historias) | `6009cfb` | Brian Rodriguez | Historias de usuario detalladas | M `README.md` | Agrega «Historias de usuario desarrolladas» (H01–H12, criterios de aceptación y estimación Fibonacci). |
| 24/10/2026 | R10 | 6 | `f355ab9` | Brian Rodriguez | Semana 6 | M `README.md` | Agrega la Semana 6: matriz de estimación de 24 historias entregables y 124 puntos, división de historias grandes, velocidad y Release Plan. |
| 24/10/2026 | R11 | Transversal (portada) | `6368159` | Brian Rodriguez | Profesora del curso | M `README.md` | Agrega a Yesenia Calvo Araya en la portada. |
| 28/10/2026 | R12 | 3–4 (transversal) | `fd28ae5` | jrodriguezes | Pagos, moneda por orden y criterios de calidad | M `README.md` | Ajustes de contenido, sin cambios de secciones. |
| 01/11/2026 | R13 | 4–6 (transversal) | `92aa764` | jrodriguezes | Formalización de historias, puntos y semanas | M `README.md` | Crea la Semana 5; traslada allí las historias desarrolladas y lleva equipo y presupuesto a la Semana 6. **Se retiran** «Velocidad inicial y proyección» y «División y reestimación de las cuatro historias grandes», reemplazadas por «Desglose de puntos de las historias subdivididas», «Estimación y asignación de las tareas» y «Capacidad y cierre en cinco sprints». |
| 01/11/2026 | R14 | 6 | `a2dbd0c` | jrodriguezes | Capacidad y presupuesto para cinco sprints | M `README.md` | Ajustes de capacidad y presupuesto, sin cambios de secciones. |
| 01/11/2026 | R15 | 7 | `ec8cc4c` | jrodriguezes | Semana 7: comunicaciones y tablero Scrum | M `README.md`; A `CHANGELOG.md`; A `docs/semana-07/tablero-sprint-1.md` | Agrega la Semana 7: Plan de Comunicaciones, tablero del Sprint 1, relación con calidad y recursos, y evidencia de la entrega. |
| 01/11/2026 | R16 | 7 | `66c115e` | jrodriguezes | Actualización de la Semana 7 | M `README.md`; D `CHANGELOG.md`; D `docs/semana-07/tablero-sprint-1.md` | Integra el tablero en el README; **se retira** «Evidencia y registro de la entrega». |
| 04/11/2026 | R17 | 3, 5–6 (transversal) | `6605ec5` | jrodriguezes | Páginas completas por sprint, consultoría y recursos | M `README.md` | Ajustes de contenido, sin cambios de secciones principales. |
| 04/11/2026 | R18 | 5–6 (transversal) | `cbc9350` | jrodriguezes | Nombres de T082 y T085 | M `README.md` | Precisa los nombres de las tareas T082 y T085. |
| 04/11/2026 | R19 | 8 | `cd5d5dc` | Jeremy | Semana 8: riesgos y adquisiciones | M `README.md` | Agrega la Semana 8: criterios de valoración, Matriz de Riesgos, Plan de Mitigación, acciones de riesgo, adquisiciones y monitoreo. |
| 05/11/2026 | R20 | Transversal (bitácora) | `21a6467` | Brian Rodriguez | Bitácora de cambios del proyecto | M `README.md` | Agrega la bitácora de cambios debajo de la Semana 1 con archivos incorporados/eliminados e historial de commits. |
| 05/11/2026 | R21 | 5–7 (transversal) | `a8264ad` | Brian Rodriguez | Scrum Master QSM, Sprint Reviews y subdivisiones | M `README.md` | Formaliza a QSM como único Scrum Master ficticio, incorpora las cinco Sprint Reviews planificadas y alinea la entrega prevista de las 16 subdivisiones con su historia principal. |
| 05/11/2026 | R22 | 5–6, 8 (transversal) | `e9fc1f7` | Brian Rodriguez | Redistribución de H06 al Sprint 5 y recálculo | M `README.md` | Traslada H06 (8 puntos) al Sprint 5 (28 / 42 / 28 / 18 / 8 = 124 puntos), paraleliza T022 y T024, ajusta dependencias, bolsas de D2 y D3, presupuestos de S4 y S5 y riesgo R02. |
| 05/11/2026 | R23 | 3, 5–6, 8 (transversal) | `b37dbb5` | Brian Rodriguez | Precisiones de H05 y comprobaciones de S5 | M `README.md` | Aclara la disponibilidad de «Ver mis pagos» y el alcance de T095/T097. |
| 14/11/2026 | R24 | 6, 9 (transversal) | `cc59464` | jrodriguezes | Actas de Semana 9 y aclaraciones documentales | M `README.md`; sin archivos nuevos o eliminados | Agrega las actas de Review y Retrospective, roles y tres mejoras en el Sprint Backlog 2; actualiza índice, referencias y bitácora, y explica las bolsas superiores al mínimo sin cambiar cifras. |
| 14/11/2026 | R25 | 3, 5–6 (transversal) | `c47bb7f` · Aclaración de navegación entre sprints | jrodriguezes | Páginas completas y enlaces a destinos posteriores | M `README.md`; sin archivos nuevos o eliminados | Distingue funciones propias de redirecciones; aclara destinos iniciales, acceso a historial y Atenciones y enlace H05–H06. La integración se comprueba al entregar el destino; conserva tareas, fechas, horas y presupuesto. |
| 18/11/2026 | R26 | Transversal (bitácora) | `c38b4e5` | Brian Rodriguez | docs: incorporar versiones y semanas a la bitácora de RYC | M `README.md` | Clasifica retrospectivamente el historial por versión y semana. |
| 18/11/2026 | R26 | 5 y 9 (transversal) | `3e6d39b` | Brian Rodriguez | docs: registrar la participación académica en las reuniones Scrum | M `README.md` | Incorpora a los autores en las cinco Reviews planificadas y en las actas de S1. |
| 18/11/2026 | R26 | 6 (Release Plan) | `6db9758` | Brian Rodriguez | docs: justificar la distribución vigente de puntos del Release Plan | M `README.md` | Documenta el equilibrio de puntos, esfuerzo y capacidad de la distribución vigente. |
| 18/11/2026 | R26 | 6 (seguimiento de 7 y 9) | `5463a06` | Brian Rodriguez | docs: mostrar el avance simulado del Release Plan | M `README.md` | Registra 28 puntos aceptados en simulación y 96 pendientes, con referencia al tablero y al acta. |
| 18/11/2026 | R26 | 10 | `a1f8e50` | Brian Rodriguez | docs: incorporar las solicitudes de cambio de Semana 10 | M `README.md` | Incorpora el flujo de cambios y CR-01 y CR-02. |
| 18/11/2026 | R26 | 10 | `284edd2` | Brian Rodriguez | docs: incorporar los Working Agreements y el puño de cinco | M `README.md` | Incorpora WA-01 a WA-10, la evaluación simulada y su seguimiento. |
| 18/11/2026 | R26 | Transversal (bitácora) | `793fdc4` | Brian Rodriguez | `docs: cerrar la revisión documental R26 en la bitácora` | M `README.md` | Sustituye las entradas provisionales con los commits de la revisión R26. |
| 28/11/2026 | R27 | 2, 3, 5–10 (transversal) | `7b4d7c0` | Brian y Jeremy — autores del expediente | Un puesto por persona: César, PO sin honorarios; Jeremy, Developer D7; Brian, único Scrum Master SM | M `README.md`; sin archivos nuevos o eliminados | QA1 ejecuta T094/T096/T099; D7 prepara T103/T104. Se alinean roles, reuniones, comunicaciones, riesgos y capacidad. Se corrige el resumen de S2 a 444,8 h técnicas planificables. Las 160 h de SM se reservan solo para facilitación. Frente al plan publicado, las horas remuneradas pasan de 2.220 a 2.184 y el presupuesto de ₡24.542.150 a ₡24.036.150 antes de impuestos; se conservan alcance, puntos, esfuerzo y cinco sprints. |
| 29/11/2026 | R28 | 6 | `docs: precisar pagos, facturación y acuerdos de RYC` | Jeremy Rodríguez Esquivel | Retiro de un ejemplo de clase | M `README.md` | Se retira de los supuestos de estimación el ejemplo parcial de clientes y agenda. |
| 29/11/2026 | R29 | 3, 5 y 10 | `docs: precisar pagos, facturación y acuerdos de RYC` | Jeremy Rodríguez Esquivel | Moneda de pagos, revisión técnica y vigencia de acuerdos | M `README.md` | Se precisa cuándo usar SINPE Móvil o transferencia, quién revisa los cambios de código y desde qué sprint aplican los acuerdos en la simulación. |
| 29/11/2026 | R30 | 3 y 5 | `docs: precisar pagos, facturación y acuerdos de RYC` | Jeremy Rodríguez Esquivel | Formulario fiscal y registro de pagos | M `README.md` | Se precisan los datos del receptor según Hacienda y dónde se registran el monto, el comprobante bancario, la factura y su entrega. Se actualizan T090 y el caso de comprobación. |

### Correcciones de la entrega del 05/11/2026

Resumen de la revisión del 05/11/2026 con base en las observaciones de la profesora, incorporada en `21a6467`, `a8264ad`, `e9fc1f7` y `b37dbb5`, ya publicados. El último precisa el enlace «Ver mis pagos» en H05 y el alcance de T095/T097 en S5. Estas correcciones solo modifican `README.md`; no agregan ni eliminan archivos.

- Se agrega esta bitácora debajo de la Semana 1.
- Se identifica a QSM como el **único Scrum Master** del escenario, con sus responsabilidades y las horas disponibles para facilitar en cada sprint. Se mantienen los once profesionales, las horas y el presupuesto.
- Se agrega una **Sprint Review planificada** a cada uno de los cinco Sprint Backlogs. Ninguna se presenta como una reunión realizada.
- Se traslada **H06 — Consultar mis pagos y documentos (8 puntos)** del Sprint 4 al Sprint 5 para que los cinco sprints tengan historias y puntos asignados (**28 / 42 / 28 / 18 / 8 = 124 puntos**), ejecutando T022 (D3) y T024 (D2) en paralelo en S5 (`0–16`), integrándolas en T025 (`16–28`) antes de T103 (`28–44`) y T097 (`28–46`), y cediendo 4 h brutas de D3 a D2. Se corrige además la entrega prevista de las dieciséis subdivisiones para que coincida con el sprint de su historia principal.
- No cambian las 105 tareas, las 926 h base, las 1.482 h desfavorables, las 24 unidades estimadas, los 124 puntos, las 2.220 h brutas del equipo ni el presupuesto total de ₡24.542.150.

## Semana 2 · Taller: interesados de nuestro proyecto

> **Fecha lectiva de referencia:** miércoles 23 de septiembre de 2026, correspondiente a la Semana 2.
>
> **Resumen:** Identificación y clasificación de interesados, matriz Poder–Interés, estrategias de involucramiento y restricciones del proyecto.

### Contexto y restricciones del proyecto

César concentra la operación y el conocimiento de RYC; su disponibilidad condiciona consultas y validación. La información histórica está dispersa: él decide qué incorporar.

Brian y Jeremy son autores del expediente y representan un único puesto remunerado cada uno: Jeremy, D7 — Developer; Brian, SM — único Scrum Master. César es PO — Product Owner, responsable del objetivo, las prioridades y las decisiones del producto, como aporte de RYC sin honorarios. D1–D6, QA1, QA2 y UX completan el equipo para diez semanas y cinco sprints. La aplicación necesita Internet, dispositivos compatibles y alojamiento; priorizar ordena la construcción manteniendo el alcance.

### Registro de interesados

| Interesado                                                            | Necesidad                                                  | Poder | Interés | Actitud inicial     | Estrategia                                              | Responsable documental |
| --------------------------------------------------------------------- | ---------------------------------------------------------- | ----- | ------- | ------------------- | ------------------------------------------------------- | ---------------------- |
| César Rodríguez Corrales, propietario y Product Owner | Centralizar la operación y decidir el objetivo, las prioridades y la aceptación del producto. | 5 | 5 | Favorable | Gestionar de cerca las decisiones de negocio y producto. | Brian y Jeremy |
| Brian Rodríguez Pérez y Jeremy Rodríguez Esquivel, autores y participantes del equipo simulado | Requisitos claros para el expediente y sus puestos SM y D7, respectivamente. | 4 | 5 | Favorable | Coordinar documentación, solución técnica, calidad e impedimentos. | Brian y Jeremy |
| Otros nueve profesionales hipotéticos: D1–D6, QA1, QA2 y UX | Requisitos, dependencias y disponibilidad suficientes. | 4 | 5 | Favorable, supuesto | Representar asignaciones, capacidad, costos y revisión sin duplicar a Brian, Jeremy ni César. | Brian y Jeremy |
| Clientes particulares                                                 | Historial, próximas visitas y solicitudes.                 | 2     | 4       | Favorable           | Informar y recoger comentarios del portal.              | Jeremy                 |
| Empresas clientes                                                     | Seguimiento de servicios y tratamientos.                   | 3     | 5       | Favorable           | Informar, consultar y validar necesidades del portal.   | Brian                  |
| Encargados de empresas                                                | Coordinar visitas e información para recibirlas.           | 3     | 5       | Favorable           | Informar y consultar la coordinación.                   | Jeremy                 |
| Proveedores de productos                                              | Identificación correcta de productos.                      | 2     | 2       | Neutral             | Monitorear y consultar datos puntuales.                 | Brian                  |
| Proveedor de alojamiento                                              | Requisitos técnicos claros.                                | 2     | 2       | Neutral             | Monitorear condiciones y disponibilidad.                | Brian                  |
| Entidades reguladoras aplicables                                      | Atender disposiciones pertinentes.                         | 5     | 2       | Neutral             | Identificar requisitos y mantener satisfechas.          | Brian y Jeremy         |

### Justificación de valoraciones relevantes

- **Brian, Jeremy y los otros profesionales: poder 4, interés 5.** Elaboran el expediente y representan la ejecución según sus roles; César, como PO, decide las prioridades y valida el negocio.
- **Empresas y encargados: poder 3, interés 5.** Aportan requisitos y coordinación, sin autoridad identificada para aprobar cambios ni representar siempre a la empresa.
- **Proveedores: poder 2, interés 2.** Información puntual, sin autoridad sobre el sistema.
- **Reguladores: poder 5, interés 2.** Pueden condicionar decisiones sin participar diariamente. Falta identificar entidades y disposiciones concretas.

### Mapa Poder–Interés

![Mapa Poder–Interés del Sistema de Gestión para RYC Control de Plagas](img/mapa-poder-interes.png)

### Tres interesados críticos y su involucramiento

| Interesado         | Participación y momento                                                                                                                     | Responsable documental |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| César              | Consultas de necesidades y revisión de requisitos, recorridos y aceptación al inicio y cierre de ciclos, según disponibilidad.              | Brian y Jeremy         |
| Empresas           | Consultas y revisión de servicios, visitas y solicitudes durante la definición del portal. Las pruebas de software pertenecen al escenario. | Brian                  |
| Autores académicos | Reuniones y mensajes para repartir documentación, revisar avances y decidir; coordinación semanal y ante dudas o bloqueos.                  | Brian y Jeremy         |

### Preguntas de análisis de interesados

#### ¿A quién debemos involucrar primero?

A César, propietario y principal conocedor de la operación.

#### ¿Quién puede bloquear una decisión?

César puede modificar o detener decisiones del negocio; los requisitos regulatorios aplicables también pueden exigir cambios.

#### ¿Quién necesita información frecuente?

César, Brian y Jeremy para definir y validar el plan. La comunicación profesional se representa en los cinco sprints.

#### ¿Qué interesado estamos subestimando?

Los encargados de empresas: conocen cómo coordinan visitas y reciben servicios.

#### ¿Qué conflicto de expectativas puede aparecer?

La cantidad de funciones frente al plazo disponible, o diferencias entre la gestión interna de RYC y lo que esperan los clientes del portal.

### Enfoque de gestión del proyecto

Enfoque adaptativo: precisar requisitos con César y usuarios, según disponibilidad, y simular cinco ciclos con backlog y revisión de decisiones. Brian y Jeremy documentan cómo la retroalimentación afecta la ejecución profesional prevista, conservando los objetivos.

## Semana 3 Planeamiento del proyecto

> **Fecha lectiva de referencia:** miércoles 30 de septiembre de 2026, correspondiente a la Semana 3.
>
> **Resumen:** Definición del alcance, requisitos funcionales, procesos del negocio, seguridad, diseño de interfaces, tecnologías y estructura del sistema.

### Alcance y organización de la información

**César Rodríguez Corrales**, dueño y operador de RYC, organiza y realiza servicios para particulares y empresas. **Cliente** es quien solicita o recibe atención.

La aplicación se utiliza desde el navegador en celular o computadora:

| Área                    | Quién entra                                | Función                                                               |
| ----------------------- | ------------------------------------------ | --------------------------------------------------------------------- |
| Landing Page            | Cualquier persona, sin cuenta.             | Conocer RYC y contactar por WhatsApp.                                 |
| Acceso y Mi cuenta      | Cliente y César, con credenciales propias. | Ingresar, recuperar acceso y editar perfil.                           |
| Portal del cliente      | Cliente autenticado.                       | Consultar registros autorizados, solicitar atención e informar pagos. |
| Administración de César | César, con permiso administrativo.         | Gestionar todos los registros del negocio.                            |

Un login compartido dirige a cada área según permisos. César y el cliente autorizado consultan el mismo servicio publicado. **WhatsApp es el canal comercial principal; la cuenta es opcional**, incluso para pagos y documentos. El formulario público prepara un mensaje; solo el envío del portal o el registro del contacto recibido por César guarda una solicitud.

#### Cuenta, cliente y asociación

| Elemento   | Significado                                                                                                   |
| ---------- | ------------------------------------------------------------------------------------------------------------- |
| Cuenta     | Correo, contraseña, perfil e ID personal.                                                                     |
| Cliente    | Ficha de particular o empresa, contactos, ubicaciones e historial; existe sin cuenta.                         |
| Asociación | Autorización comprobada por César para consultar un cliente y sus lugares permitidos, sin duplicar historial. |

Registrarse no asocia historial. Aplicar [permisos](#permisos-de-consulta-y-solicitud) y [comprobación por ID](#asociación-mediante-id).

#### Atención sin cuenta: recorrido principal

1. La persona conoce RYC y envía el contacto por WhatsApp.
2. César busca coincidencias, registra el contacto y comprueba cliente/lugar.
3. César comprueba el lugar: consultoría gratuita en San Carlos o [cotización aceptada y 100% confirmado fuera](#consultoría-y-aceptación-del-servicio). Después de atender presenta el trabajo; aceptar su propuesta crea la orden.
4. Comparte instrucciones de pago, verifica dinero y aplica el [requisito para iniciar](#visitas-y-calendario).
5. Registra tratamiento y recomendaciones reales, cobra saldo y adjunta documentos externos.
6. Entrega documentos/recomendaciones y registra la entrega.
7. Si después se crea cuenta, comprueba su ID y asocia el mismo historial.

#### Atención con cuenta: recorrido opcional

El portal guarda una solicitud y ofrece **Consultar por WhatsApp** con su referencia. Cambiar de canal conserva la solicitud y reutiliza la orden del cobro correspondiente, sin duplicar decisiones ni pagos.

El cliente acepta propuestas e informa pagos; César registra respuestas externas y confirma dinero una vez. Rigen las mismas condiciones comerciales. Consultar servicios publicados o documentos autorizados en el portal no sustituye su entrega.

### Landing Page y contacto por WhatsApp

#### Contenido y recorrido

**Público.** Acción principal: **Contactar por WhatsApp**; secundaria: **Ver mi historial**, cuando H05 esté disponible según [Navegación](#enlaces-entre-páginas-de-distintos-sprints). Crear cuenta e iniciar sesión están disponibles desde S1.

| Sección, en orden   | Contenido                                                                                      |
| ------------------- | ---------------------------------------------------------------------------------------------- |
| Encabezado          | RYC; Servicios, Cómo trabajamos, Zonas, Contacto; WhatsApp y portal.                           |
| Presentación        | Servicio, zona y foto real autorizada del operador si existe; WhatsApp y Preparar mi consulta. |
| Quién atiende       | Nombre, función y datos autorizados de César.                                                  |
| Servicios           | Servicios/plagas confirmados; consulta sin confirmar precio ni disponibilidad.                 |
| Cómo trabajamos     | Contacto, consultoría, propuesta, anticipo, tratamiento, saldo y documentos.                   |
| Zonas y condiciones | Atención en toda Costa Rica; consultoría gratuita en San Carlos y cotizada con pago previo fuera; condiciones y total antes de aceptar.                        |
| Historial opcional  | Servicios, tratamientos, recomendaciones, pagos y documentos; Crear cuenta/Ver mi historial.   |
| Contacto y cierre   | WhatsApp autorizado y formulario breve.                                                        |

#### Formulario breve para preparar el mensaje

En las tablas de campos, **\*** significa obligatorio; los demás son opcionales salvo condición indicada. Los límites de texto se expresan en **caracteres**. Teléfono, correo y territorio utilizan las [reglas comunes](#campos-del-registro).

| Campo, en orden         | Regla                                                          |
| ----------------------- | -------------------------------------------------------------- |
| Nombre de contacto \*   | 2–100; nombre completo, sin separar apellidos.                 |
| Teléfono de contacto \* | Teléfono común; puede responder desde el número con que envíe. |
| Cantón o lugar \*       | 2–150; César comprueba dirección y cantón después.             |
| Descripción \*          | 10–2000.                                                       |
| Fecha preferida         | Hoy o futura; no reserva.                                      |

Una columna. **Continuar en WhatsApp** prepara saludo y campos codificados al número real de RYC, conservando tildes/saltos; **Contactar sin formulario**, solo saludo. El usuario envía en WhatsApp o su versión web. Texto: **Prepararemos tu mensaje en WhatsApp. Revísalo y pulsa Enviar allí. Esto no reserva una visita.**

Abrir, copiar o regresar no registra solicitud, recepción ni reserva. Datos solo en la página abierta, sin guardarlos en base de datos, direcciones de la aplicación, analítica o diagnóstico. Ante fallo de WhatsApp/portapapeles, ofrecer número y texto para copia manual.

Sin correo, contraseña, identificación fiscal, pagos o archivos; César completa el contacto recibido. Sin chat web ni lectura automática de WhatsApp.

### Necesidades de los usuarios y resultados esperados

#### Necesidades de las personas interesadas y los clientes

Consultar [H01 — Landing Page](#h01-conocer-ryc-y-contactar-desde-la-landing-page), [H02 — Login](#h02-iniciar-sesión-en-la-aplicación-web), [H03 — Registro](#h03-crear-una-cuenta-de-cliente), [H04 — Recuperación](#h04-recuperar-el-acceso-desde-olvidé-mi-contraseña), [H05 — Panel del cliente](#h05-consultar-mi-resumen-y-gestionar-mis-atenciones), [H06 — Pagos/documentos](#h06-consultar-mis-pagos-y-documentos) y [H08 — Mi cuenta](#h08-consultar-y-administrar-mi-cuenta), compartida con César.

#### Necesidades de César

Consultar [H07 — Panel administrativo](#h07-consultar-pendientes-y-gestionar-las-atenciones), [H09 — Clientes](#h09-gestionar-clientes-ubicaciones-y-cuentas-autorizadas), [H10 — Calendario](#h10-programar-visitas-y-administrar-la-disponibilidad), [H11 — Catálogos](#h11-administrar-los-catálogos-de-plagas-y-productos) y [H12 — Cobros/documentos](#h12-verificar-cobros-y-gestionar-documentos-y-entregas).

#### Necesidades de RYC como empresa

En Sprint 5 se completa [H06 — Pagos/documentos](#h06-consultar-mis-pagos-y-documentos) y se aceptaría la aplicación validada, guía, archivos privados persistentes y recuperación comprobada, mediante las [tareas comunes](#componentes-y-tareas-comunes).

### Registro e inicio de sesión

Registro público de clientes; acceso administrativo de César asignado inicialmente. La cuenta sin verificar puede ingresar y editar perfil; solicitar atención exige correo verificado y teléfono. Correo automático para acceso; WhatsApp para comunicación comercial.

#### Campos del registro

Reglas comunes aplicables a todos los formularios; la tabla local determina obligatoriedad y valor inicial:

| Dato            | Regla común                                                                                                                                                                      |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Correo          | Formato válido, máximo 254. En cuentas: único, recortando espacios exteriores y normalizando para detectar duplicados.                                                           |
| Teléfono        | Ocho dígitos nacionales costarricenses; acepta +506 y separadores, máximo 20 caracteres introducidos. Retirar prefijo/separadores para validar; guardar con +506 para contactos. |
| Territorio      | Selectores de provincia, cantón y distrito dependientes del mismo catálogo. Cambiar provincia limpia cantón/distrito; cambiar cantón limpia distrito.                            |
| Fecha preferida | Selector de fecha: hoy o futura; expresa preferencia, sin reservar agenda.                                                                                                       |
| Monto           | Positivo, hasta dos decimales y moneda de la orden, salvo excepción explícita.                                                                                                   |

Registro, en este orden:

| Campo                 | Regla                                                            |
| --------------------- | ---------------------------------------------------------------- |
| Nombre completo \*    | 2–100; espacios, tildes, apóstrofos y guiones permitidos.        |
| Correo electrónico \* | Correo común; único.                                             |
| Teléfono              | Teléfono común; opcional al registrarse.                         |
| Contraseña \*         | 8–128; espacios y Unicode permitidos; admite pegar desde gestor. |
| Confirmación \*       | Coincidencia exacta con contraseña.                              |

#### Opciones del login

[Inicio de sesión](#inicio-de-sesión) permite entrar o recuperar acceso. **60 minutos** de inactividad finalizan la sesión; **Cerrar sesión** la invalida. Recuperación: enlace de un uso, **30 minutos**, con los dos pasos de [H04 — Recuperar acceso](#h04-recuperar-el-acceso-desde-olvidé-mi-contraseña).

#### Validación de formularios y seguridad de las cuentas

Aplicar las reglas y mensajes siguientes.

##### Mensajes al completar los formularios

Usar los [mensajes comunes](#mensajes-de-validación-de-campos) con los límites de cada campo.

##### Páginas y funciones de acceso

Login, registro y las dos páginas de recuperación están en [Acceso](#landing-page-y-acceso-a-la-aplicación-web); la [verificación](#verificación-del-correo-en-el-portal), dentro del Panel del cliente.

##### Medidas para proteger las cuentas

- Máximo **cinco fallos/minuto por correo y dirección IP** (dirección de red del intento); error definido en login.
- **Argon2id en Laravel 13:** guardar una huella de la contraseña (hash) y comprobar contra ella los intentos de acceso. No guardar contraseñas legibles ni incluirlas en registros de error/diagnóstico.
- El registro público no otorga administración. Para consultar historial y próximas visitas, exigir correo verificado y asociación activa según [permisos](#empresas-sedes-y-cuentas).

### Diseño y comportamiento en dispositivos

#### Dirección visual

Priorizar las tareas de César en ambos dispositivos. Historial en línea de tiempo. Usar logo real de RYC; mientras falte, **RYC Control de Plagas**.

#### Colores

| Uso                                           | Color          |
| --------------------------------------------- | -------------- |
| Acciones principales y encabezados destacados | Verde #166534  |
| Fondo de página                               | #F4F7F5        |
| Superficies de formularios y paneles          | Blanco #FFFFFF |
| Texto principal                               | #1F2937        |
| Bordes                                        | #CBD5E1        |
| Errores                                       | #B91C1C        |

#### Tipografía

Manrope 600 para encabezados; Source Sans 3, 400 para texto/formularios/tablas y 600 para etiquetas. Fuentes locales, alternativa sans-serif del sistema. Base 16 px/altura 1.5; etiquetas 14 px; título 28 px, 24 px en celular.

#### Login

Contenedor de ancho disponible, máximo **420 px**, centrado horizontal/vertical si cabe; alto según contenido y desplazamiento si excede la pantalla. Exterior 16 px en celular, 24 px mayor; interior 24 px, 32 px desde 640 px; radio 12 px; separación encabezado/formulario 24 px. Campos, botones, etiquetas y errores siguen las [convenciones](#convenciones-de-presentación).

#### Presentación de la administración y el portal

Contenido máximo **1280 px**. Navegación: lateral **240 px**, encabezado **64 px**, comportamiento en [Navegación](#navegación). Registro: una columna, máximo **520 px**, estilo login. Formularios, listados y accesibilidad: [convenciones comunes](#convenciones-de-presentación). Agrupar tareas por contacto, lugar, condiciones, programación, trabajo y documentos, con datos precargados y siguiente acción visible.

### Experiencia de uso de César

Celular y computadora ofrecen las mismas funciones y conservan cliente, ubicación y atención.

#### Registro por etapas y reutilización

La [ficha](#panel-de-administración-de-césar) reúne contacto, lugar, condiciones, pago, servicio, entrega y seguimiento, con datos disponibles precargados. Coincidencias de nombre/teléfono no fusionan clientes. El catálogo evita reescribir productos; cantidades, tratamiento y recomendaciones se comprueban por atención.

#### Guardado de formularios

Confirmar la acción guarda tras validar. Fallos o sesión vencida conservan el texto mientras la página siga abierta. Cancelar/salir con cambios exige confirmación. Guardar requiere conexión y sesión válida; aplicar [contexto común](#cómo-se-organiza-cada-página).

#### Acciones y estado

La ficha muestra registrado, pendiente y siguiente acción. Programar enlaza solicitud/visita; confirmar dinero recalcula saldo; publicar finaliza servicio/visita. César confirma decisiones, dinero, horario y tratamiento. Celular prioriza dato/acción siguiente; computadora admite dos columnas y tablas.

### Empresas, sedes y cuentas

**Empresa**: ficha administrativa. **Sede**: ubicación empresarial con historial propio. Existen sin cuenta; la asociación determina qué puede consultar cada cuenta.

#### Permisos de consulta y solicitud

El historial incluye visitas, plagas, productos, tratamientos, recomendaciones, pagos, recibos, facturas y próximas visitas.

| Cuenta               | Alcance                                                                                                                     |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Principal de empresa | Historial y atención de todas sus sedes.                                                                                    |
| De sede              | Historial y atención solo de la sede asignada.                                                                              |
| Particular           | Sus ubicaciones y atenciones.                                                                                               |
| Sin asociación       | Perfil, ID, solicitudes propias; consultoría con correo verificado. Pagos/documentos de órdenes nacidas de sus solicitudes. |
| César                | Todos los clientes, sedes y atenciones desde Administración.                                                                |

- Una cuenta se asocia a un solo particular/empresa; una empresa admite varias cuentas personales, cada cuenta de sede a una sede.
- Historia empresarial sin sede: solo César y cuentas principales hasta clasificarla.
- La solicitud conserva su cuenta autora. Con asociación activa, el cliente y sedes autorizados limitan incluso las órdenes propias anteriores.
- El servidor verifica permisos al listar, abrir, actuar, reportar pagos y descargar; cambiar ID en la dirección web no amplía acceso.
- El historial pertenece al cliente/lugar, no a la cuenta. Administración permanece separada del portal.

#### Ejemplo de acceso por sede

Una empresa tiene Sede A y Sede B:

| Cuenta           | Historial de A | Historial de B |
| ---------------- | -------------- | -------------- |
| Principal        | Sí             | Sí             |
| Cuenta de Sede A | Sí             | No             |
| Cuenta de Sede B | No             | Sí             |
| César            | Sí             | Sí             |

#### Justificación

Separar sedes protege el historial por lugar; las credenciales individuales identifican quién solicita o informa pagos.

### Asociación mediante ID

**ID** identifica la cuenta mediante **UUID v4** (identificador único universal, versión 4), visible con **Copiar ID** en Mi cuenta.

César busca el ID, comprueba nombre/correo verificado y autorización por WhatsApp/llamada a número conocido u otra vía verificable. El ID desde un contacto desconocido no basta. Para empresa selecciona Todas las sedes o Una sede propia.

Controles, registro de autorización, cambios y retirada: [Ficha del cliente y cuentas autorizadas](#ficha-del-cliente-y-cuentas-autorizadas). Reutilizar historial sin duplicar; mantener separados los clientes homónimos.

### Consultoría y aceptación del servicio

RYC atiende en **toda Costa Rica**. Solicitar no cuesta. La consultoría inicial es gratuita en todo el **cantón de San Carlos, Alajuela**; fuera del cantón se cotiza y exige el 100% confirmado antes de la visita, incluidos otros cantones de Alajuela. Tratamiento con propuesta independiente. Una nueva visita para necesidad conocida también exige condiciones y aceptación confirmadas por César.

#### Precio de la consultoría

En San Carlos, el importe es **₡0** y no se exige reporte de pago. Fuera del cantón, **César decide e introduce manualmente el precio de la visita**; el sistema guarda ese monto y la moneda CRC/USD, sin aplicar una fórmula de distancia o tarifas. El importe cobrado debe ser positivo y admitir hasta dos decimales, según las reglas de las órdenes.

Antes de aceptar se muestran lugar, concepto, monto, moneda e instrucciones. La aceptación conserva esa cotización; cambiar un importe aceptado exige nueva aceptación y revisión de los pagos registrados. La consultoría se cobra aparte del tratamiento y no se descuenta automáticamente de él. Para iniciar la visita cobrada se exige el 100% confirmado.

#### Formulario de consultoría

El portal guarda y precarga cuenta/lugar; el formulario público solo prepara WhatsApp. Campos, en orden:

| Campo                       | Regla                                             |
| --------------------------- | ------------------------------------------------- |
| Tipo de solicitante \*      | Particular/Empresa.                               |
| Nombre de contacto \*       | 2–100; precargado desde cuenta.                   |
| Nombre de empresa           | Obligatorio para Empresa; 2–150.                  |
| Teléfono \*                 | Teléfono común.                                   |
| Correo de contacto \*       | Verificado de la cuenta, solo lectura.            |
| Provincia \*                | Selector territorial, inicialmente sin selección. |
| Cantón \*                   | Dependiente de provincia.                         |
| Distrito \*                 | Dependiente de cantón.                            |
| Dirección \*                | 10–500.                                           |
| Descripción del problema \* | 10–2000.                                          |
| Fecha preferida             | Regla común.                                      |

Con asociación, cliente fijo y ubicación activa autorizada; territorio/dirección de solo lectura. Cuenta de sede: su sede; principal: cualquier sede activa propia. Sin asociación, territorio/dirección editables según [reglas comunes](#campos-del-registro).

#### Estados de la consultoría

César gestiona los estados administrativos. La decisión del trabajo la registra el cliente desde el portal o César por el canal acordado; leer no cambia estados.

| Estado                            | Acción y siguiente estado                                                               |
| --------------------------------- | --------------------------------------------------------------------------------------- |
| Recibida                          | Revisar → En revisión; cancelar → Cancelada.                                            |
| En revisión                       | Confirmar visita → Consultoría programada; cancelar → Cancelada.                        |
| Consultoría programada            | Registrar atención → Consultoría realizada; cancelar antes de atender → Cancelada.      |
| Consultoría realizada             | Preparar propuesta con lugar, descripción y precio → Pendiente de decisión del trabajo. |
| Pendiente de decisión del trabajo | Registrar decisión y canal → Aceptada o No aceptada.                                    |

Se permite programar con pago pendiente. Cancelar conserva motivo, pagos y documentos para revisión. Aceptada, No aceptada y Cancelada cierran seguimiento; corregir conserva fecha/motivo y solicitud.

#### Cómo se registra la aceptación del trabajo

Propuesta: cliente, ubicación, descripción de 10–2000, total positivo de hasta dos decimales y moneda CRC/USD. Anticipo **50%**, redondeado a dos decimales; saldo = total − anticipo.

Cliente confirma sobre solicitud autorizada; César registra respuesta externa con fecha/canal. Aceptar crea una orden anterior al servicio con origen si existe, concepto, descripción, monto, moneda y condiciones. No confirma dinero ni asocia cuentas. Rechazar conserva decisión sin orden.

#### Orden y situación financiera

La consultoría cobrada y el trabajo aceptado generan órdenes distintas; cada una conserva servicio, ubicación, precio y condiciones. Estados con fecha/responsable: **Aceptada** al aceptar; **En atención** al iniciar; **Finalizada** al terminar; **Cancelada** con motivo.

Cada orden utiliza una sola moneda: CRC o USD. Sus pagos y saldos se registran en esa moneda. Los resúmenes de varias órdenes mantienen CRC y USD separados, sin convertirlos.

Pago separado: **Sin pagos confirmados**, **Pago parcial**, **Pago completo** o **Saldo a favor pendiente de revisión**. Solo dinero confirmado reduce deuda; pendientes, rechazados y facturas no descuentan.

#### Datos del reporte de pago

| Campo                  | Regla                                                                       |
| ---------------------- | --------------------------------------------------------------------------- |
| Orden \*               | Autorizada y fija; cliente, lugar, total y moneda de solo lectura.          |
| Concepto \*            | Consultoría, anticipo o saldo, según orden.                                 |
| Monto \*               | Monto común.                                                                |
| Medio \*               | SINPE Móvil solo en CRC. Transferencia bancaria o efectivo en la moneda de la orden.                                            |
| Fecha/hora del pago \* | Real, no futura; America/Costa_Rica.                                        |
| Referencia bancaria    | Obligatoria para SINPE Móvil o transferencia; 2–100.                                |
| Comprobante bancario   | Obligatorio para SINPE Móvil o transferencia; PDF/JPG/PNG, tipo real, máximo 5 MiB. |
| Comentario             | Hasta 1000; visible para cliente autorizado y César.                        |

El portal y Administración muestran la moneda de la orden. Para una orden en USD, se deshabilita SINPE Móvil. En una transferencia, la cuenta de destino y el importe recibido deben corresponder a la moneda de la orden. Las mismas reglas se comprueban al guardar un reporte y al registrar un pago recibido. El [Banco Central de Costa Rica](https://www.bccr.fi.cr/cr/es/sistema-de-pagos/servicios-sinpe/servicios-dirigidos-a-personas.html) exige una cuenta en colones para SINPE Móvil.

#### Comunicación y seguimiento de los pagos

Reunir reportes de todos los canales en la misma orden. César comunica resultado por el canal acordado y registra cuándo/cómo. Estado junto al pago: Pendiente de revisión, Confirmado o Rechazado con motivo; sin mensajes automáticos a WhatsApp.

#### Archivos, permisos y alcance comercial

Archivos privados y autorizados: César adjunta recibos/documentos fiscales; cliente reporta pagos y datos de facturación. Se excluyen emisión fiscal automática, pasarelas, conciliación bancaria automática, contratos e integración de conversaciones.

### Clientes, ubicaciones y servicios

#### Cliente particular

| Campo                 | Regla                                       |
| --------------------- | ------------------------------------------- |
| Nombre completo \*    | 2–100.                                      |
| Teléfono principal \* | Teléfono común.                             |
| Correo de contacto    | Correo común; cliente permitido sin correo. |
| Identificación        | Hasta 30; conservar formato real.           |
| Nota interna          | Hasta 2000, privada.                        |
| Estado \*             | Activo inicialmente; Activo/Inactivo.       |

#### Empresa

| Campo                   | Regla                                 |
| ----------------------- | ------------------------------------- |
| Razón social \*         | 2–150.                                |
| Nombre comercial        | Hasta 150.                            |
| Identificación          | Hasta 30; formato del documento real. |
| Contacto principal \*   | 2–100.                                |
| Teléfono de contacto \* | Teléfono común.                       |
| Correo de contacto      | Correo común.                         |
| Nota interna            | Hasta 2000, privada.                  |
| Estado \*               | Activo inicialmente; Activo/Inactivo. |

Identificación no asocia automáticamente; aplicar [comprobación por ID](#asociación-mediante-id).

#### Servicio realizado

Conservar cliente/lugar, visita de origen si existe, fecha real, tipo (consultoría/tratamiento/seguimiento), plagas, productos/cantidades, tratamiento, recomendaciones, notas internas y próxima atención programada. Relacionar orden, confirmados y documentos cuando corresponda. Campos y publicación en [Servicio y tratamiento realizado](#servicio-y-tratamiento-realizado).

Desactivar clientes, empresas, ubicaciones y catálogos conserva historial y bloquea uso nuevo. Las correcciones de servicios finalizados conservan fecha/motivo.

### Plagas, productos y tratamientos

César mantiene los catálogos y registra los elementos realmente utilizados.

#### Catálogo de plagas

Nombre obligatorio de 2–100; descripción opcional hasta 1000; estado Activo/Inactivo.

#### Catálogo de productos

Nombre comercial obligatorio de 2–150; ingrediente activo opcional hasta 150, referencia interna/proveedor hasta 100 y nota hasta 1000; estado Activo/Inactivo.

#### Registro del tratamiento

- Plagas: una o varias; sin ellas, marcar Preventivo y justificar con 10–2000 caracteres.
- Descripción: 10–2000, obligatoria en Tratamiento; zona opcional hasta 500.
- Por producto utilizado: producto, cantidad decimal positiva y unidad **mL, L, g, kg o unidad**. No exigir químico no utilizado.
- Método real opcional hasta 500; recomendaciones y observaciones internas opcionales hasta 2000 cada una.

Registrar lo informado por César; no prescribir químicos/dosis ni copiar cantidades/tratamientos de otra atención. Notas internas privadas.

#### Publicación del historial

Distinguir propuesta, programación y servicio publicado. Solo el último muestra tratamiento real, sin notas internas; admite históricos incompletos según [Información histórica](#información-histórica).

### Visitas y calendario

César crea/confirma visitas; el cliente solicita atención o cambios y consulta lo confirmado.

#### Datos de una visita

Cliente, ubicación, tipo (consultoría/tratamiento/seguimiento), inicio, duración **15–480 minutos**, descripción hasta 500, estado Programada/En curso/Realizada/Cancelada y motivo de cambio/cancelación. Formulario en [Programación](#programación-y-estado-de-una-visita).

#### Reglas

- Zona **America/Costa_Rica**; programación nueva presente/futura; impedir superposición entre visitas activas y bloqueos de César. Reservar traslados manualmente y prever duración suficiente.
- Reprogramar conserva fecha anterior/motivo; cancelar, visita/motivo. El cliente solicita y César confirma.
- Frecuencia en días sugiere próxima fecha; César confirma creación. Finalizar registra servicio real.
- Atención nueva cobrada exige orden aceptada: **100% confirmado** para consultoría fuera de San Carlos; **50%** para trabajo. Comprobar al iniciar y al finalizar/publicar directamente sin inicio, incluso sin visita de origen. Saldo restante no bloquea publicar.
- Históricos no se bloquean por orden/pagos antiguos desconocidos.

#### Presentación

FullCalendar Standard: Mes, Semana y Lista en Administración; próximas visitas en portal con fecha/hora/lugar/estado. Fechas día/mes/año y horas de 24 h.

### Información histórica

Carga manual de clientes activos, lugares y servicios relevantes para César. Conservar origen histórico y fecha de incorporación separados de fecha real disponible. Adjuntar originales disponibles; sin inventar archivos/respuestas de Hacienda.

Dato desconocido: **No registrado**; fecha desconocida: **Fecha no registrada**, al final. Empresa sin sede: solo César/principal hasta clasificar. No exige cuenta; asociación posterior consulta los mismos registros. [Registro anterior](#registro-de-servicios-anteriores) permite ubicación/fecha desconocidas.

### Tecnología, alojamiento y entrega

#### Tecnologías

| Parte                                       | Tecnología                                                                                  |
| ------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Aplicación                                  | Laravel 13 y PHP 8.4.                                                                       |
| Interfaz                                    | Livewire, Blade y Tailwind CSS, con starter kit oficial.                                    |
| Base de datos                               | MySQL.                                                                                      |
| Autenticación                               | Herramientas del starter kit, configuradas según las reglas de registro e inicio de sesión. |
| Calendario                                  | FullCalendar Standard.                                                                      |
| Comprobantes, recibos y documentos fiscales | Archivos en almacenamiento privado y persistente.                                           |
| Correos                                     | Servicio SMTP para verificación y recuperación.                                             |
| Repositorio                                 | GitHub                                                                                      |

**Términos:** PHP ejecuta lógica del servidor; CSS, estilos; SQL consulta datos; SMTP envía correo; HTTPS cifra acceso web. XML estructura datos; PDF documentos; JPG/PNG imágenes.

Starter kit oficial para acceso, interfaz/negocio en un proyecto; fijar versiones al prepararlo. Referencias: [Laravel](https://laravel.com/docs/13.x/releases), [Argon2id](https://laravel.com/docs/13.x/hashing).

César aprueba número internacional público, cobros, instrucciones de efectivo, textos y fotos. Incorporarlos inicialmente y probar contacto en ambos dispositivos.

#### Alojamiento de la demostración y del piloto

**T078 — Preparación** organiza versiones, instrucciones, datos aprobados y entorno local (MySQL, correo de prueba, archivos privados); **T079 — Modelo de datos** carga esos datos.

**T101 — Publicación en Railway**, a cargo de D4, desarrollador responsable del despliegue: Laravel, MySQL, variables, HTTPS y volúmenes persistentes para datos y archivos privados. El escenario con SMTP requiere **Railway Pro o superior**, según su [política de correo saliente](https://docs.railway.com/networking/outbound-networking). Comprobar envío, descargas autorizadas y permanencia tras reinicios/actualizaciones. Brian y Jeremy documentan dependencias/aceptación.

Los [costos de infraestructura](#infraestructura-y-operación-prevista) son provisiones, sin contratación ni precio garantizado.

#### Respaldo y entrega

Condiciones del escenario:

- Respaldo diario de datos/documentos: **siete copias diarias y cuatro semanales**, gestionadas por el procedimiento de T102 — Respaldos. Comprobar esa retención; los [respaldos nativos de Railway](https://docs.railway.com/volumes/backups) tienen plazos propios y no sustituyen la copia externa cifrada.
- Originales fiscales: **al menos cinco años**; rotar copias no los elimina. [Decreto 44739-H, considerando III](https://www.pgrweb.go.cr/DOCS/NORMAS/1/VIGENTE/D/2020-2029/2020-2024/2024/19326/16FAC2.HTML). Revisar obligaciones y conservación adicional con RYC antes de ejecutar.
- Copia semanal cifrada fuera del alojamiento, bajo control de RYC.
- Restaurar copia válida en entorno de prueba y comprobar consulta de datos/archivos antes de entregar.
- Versión HTTPS, datos de demostración y guía. Datos reales solo tras validar permisos, archivos, respaldo y aceptación.

En el curso se documentan procedimientos/casos; resultados ficticios rotulados simulados.

### Páginas del sistema y su contenido

#### Convenciones de presentación

Aplicar el [diseño común](#diseño-y-comportamiento-en-dispositivos):

| Elemento              | Regla                                                                                                                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Idioma y tamaños      | Español. Pequeña <640 px; intermedia 640–1023; amplia ≥1024. Exterior 16/24/32 px respectivamente.                                                                                                |
| Formulario de gestión | Ancho disponible, máximo 960 px; blanco, interior 24 px, radio 12 px.                                                                                                                             |
| Título/acciones       | Título arriba, acciones al final; celular: botones de ancho completo, apilados, separación 12 px.                                                                                                 |
| Campos                | Etiqueta visible a 8 px; grupos a 16 px; \* y leyenda para obligatorios.                                                                                                                          |
| Controles             | Alto mínimo 48 px; correo, texto con teclado telefónico, contraseña oculta y números según campo.                                                                                                 |
| Texto/columnas        | Texto extenso en área de ancho completo, inicialmente 96 px de alto, ampliable. Una columna bajo 640 px; dos iguales desde 640, separación 16 px. Dirección, descripción y notas a todo el ancho. |
| Listados              | Filtros arriba; 20 registros/página, Anterior/Siguiente abajo. Tarjetas bajo 1024 px; tablas desde 1024, mismos datos/acciones; comparación horizontal adicional.                                 |
| Confirmaciones        | Centradas, máximo 420 px, interior 24 px; descripción, Cancelar/confirmar y desplazamiento vertical.                                                                                              |
| Contraseña            | Mostrar contraseña/Ocultar contraseña al final del campo, sin cambiar valor.                                                                                                                      |
| Accesibilidad         | Teclado, etiquetas, áreas táctiles 44 × 44 px; foco verde de 2 px separado 2 px.                                                                                                                  |
| Guardado              | **Guardando…**, botón inhabilitado; repetir no duplica registros.                                                                                                                                 |
| Validación            | Texto/color de error debajo; conservar valores y enfocar primer campo inválido.                                                                                                                   |
| Inicio/carga          | Datos disponibles, opcionales sin valor vacíos; **Cargando…**, habilitar dependientes al terminar.                                                                                                |
| Sin resultados        | **No hay registros para mostrar.** Ofrecer Limpiar filtros si existen.                                                                                                                            |
| Error                 | **No se pudo completar la operación. Inténtalo de nuevo.** Conservar contenido cuando corresponda.                                                                                                |
| Éxito                 | **Contacto guardado**, **Pago confirmado**, **Visita programada** o **Servicio publicado**; registro actualizado.                                                                                 |
| Autorización          | **No tienes permiso para consultar esta información.** Ocultar contenido.                                                                                                                         |
| Sesión finalizada     | **Tu sesión terminó. Inicia sesión para continuar**; conservar texto mientras la página siga abierta.                                                                                             |

Acceso: una columna, medidas de [Login](#login); recuperación usa ese contenedor y registro máximo 520 px.

#### Mensajes de validación de campos

Los límites indicados entre llaves se sustituyen por los valores de la tabla del campo correspondiente.

| Condición                                       | Mensaje                                                              |
| ----------------------------------------------- | -------------------------------------------------------------------- |
| Campo obligatorio vacío                         | Completa este campo.                                                 |
| Correo incorrecto                               | Escribe un correo válido.                                            |
| Texto fuera de un intervalo                     | Escribe entre {mínimo} y {máximo} caracteres.                        |
| Texto que supera un máximo                      | No superes {máximo} caracteres.                                      |
| Teléfono inválido                               | Escribe un teléfono de 8 dígitos; puedes incluir +506 y separadores. |
| Opción inválida o ajena al cliente autorizado   | Selecciona una opción válida.                                        |
| Cantidad o monto no positivo                    | Escribe un número mayor que cero.                                    |
| Duración fuera de límites                       | Escribe una duración de entre 15 y 480 minutos.                      |
| Frecuencia inválida                             | Escribe un número entero de días entre 1 y 365.                      |
| Fecha preferida en el pasado                    | Selecciona hoy o una fecha futura.                                   |
| Fecha y hora de programación nueva en el pasado | Selecciona una fecha y hora actuales o futuras.                      |
| Fecha de atención o documento en el futuro      | La fecha no puede ser futura.                                        |
| Formato de fecha o de hora inválido             | Escribe una fecha y hora válidas.                                    |
| Comprobante o recibo no permitido               | Adjunta un archivo PDF, JPG o PNG.                                   |
| Documento fiscal no permitido                   | Adjunta un XML original o un PDF de representación, según el campo.  |
| Archivo demasiado grande                        | El archivo no puede superar 5 MiB.                                   |
| Final de bloqueo anterior o igual al inicio     | El final debe ser posterior al inicio.                               |

Los opcionales vacíos no generan error. Los valores introducidos cumplen formato y límites; al registrar en el sistema se comprueban también en servidor. El [Formulario de contacto por WhatsApp](#formulario-de-contacto-por-whatsapp) solo prepara el mensaje y no registra datos.

#### Navegación

Esta sección describe la aplicación completa. En los [incrementos del plan](#sprints-y-sprint-backlogs), los enlaces se habilitan al entregar cada página completa: inicialmente César accede a Catálogos y el cliente a Mi cuenta; los paneles se convierten en el destino de entrada cuando están disponibles. La disponibilidad por sprint se aplica también a los accesos entre páginas definidos abajo.

| Área                    | Menú, en orden                                                                            |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| Landing Page            | Servicios; Cómo trabajamos; Zonas; Contacto; Contactar por WhatsApp; Ver mi historial.    |
| Portal del cliente      | Inicio; Pagos y documentos; Mi cuenta; Contactar por WhatsApp.                            |
| Administración de César | Inicio (Panel de César); Clientes; Calendario; Catálogos; Cobros y documentos; Mi cuenta. |
| Cuenta                  | Cerrar sesión.                                                                            |

RYC al inicio del encabezado. Lateral visible desde 1024 px; debajo, **Menú** abre/cierra, seleccionar y Escape cierran. La Landing utiliza su [encabezado público](#landing-page-de-ryc).

Historial/próximas visitas requieren correo verificado y asociación activa; demás funciones según [permisos](#empresas-sedes-y-cuentas). Sin asociación: **Aún no tienes un historial asociado. Comunica tu ID a César si ya has recibido servicios.**

##### Enlaces entre páginas de distintos sprints

Una página se acepta cuando sus funciones propias y componentes necesarios están completos y utilizables. **El enlace a otra página independiente puede habilitarse después**, al entregarse esa historia. Hasta entonces, el acceso se mantiene oculto. La navegación y los permisos se comprueban al integrar la página de destino; se reutiliza T092 — Menús, sin reconstruir la página de origen ni volver a contar sus puntos.

Esta regla solo permite diferir navegación. Un formulario, cálculo, permiso, dato o componente necesario para usar la página debe estar terminado en su sprint. La [Guía Scrum, Incremento y DoD](https://scrumguides.org/scrum-guide.html#increment), exige un incremento utilizable que cumpla la Definición de Terminado; la regla de enlaces es la forma acordada de aplicar ese criterio en este producto.

| Página de origen | Comportamiento hasta entregar el destino | Activación e integración |
| --- | --- | --- |
| H01 — Landing, S1 | Permite registro e inicio de sesión desde S1; oculta el acceso «Ver mi historial» mientras no exista el panel del cliente. | H05, S4: habilitar el acceso al historial, pasando por login si falta sesión. |
| H02 — Login y H03 — Registro, S1 | Tras entrar, el cliente va a H08 — Mi cuenta. César va a H11 — Catálogos. | H07, S3: César entra a su panel. H05, S4: el cliente entra al suyo; el registro también utiliza ese destino. |
| H08 — Mi cuenta y H11 — Catálogos, S1 | Los menús muestran solo las páginas entregadas y permitidas para el rol. | Administración: Clientes/Cobros en S2 e Inicio/Calendario en S3. Cliente: Inicio en S4 y Pagos y documentos en S5. |
| H09 — Clientes, S2 | Todas sus funciones propias e históricos están disponibles; oculta «Registrar contacto» y los accesos al panel de atenciones. | H07, S3: T028 — Contacto y T029 — Solicitudes integran esos accesos con el cliente precargado. |
| H05 — Panel del cliente, S4 | Resumen, solicitudes, visitas e historial completos; pagado/pendiente mediante T087. «Ver mis pagos» permanece oculto. | H06, S5: T022 — Consulta de pagos habilita el enlace y comprueba navegación y permisos desde H05. |

La verificación del correo utiliza T009 — Verificación de correo desde S1; mientras H05 no esté disponible, el aviso y el reenvío se presentan en Mi cuenta. H04 entrega sus dos páginas juntas en S1. Los accesos entre H07 y H10 se integran en S3; los de H07 hacia Clientes y Cobros usan páginas ya terminadas en S2. La reutilización de formularios de Cobros dentro de Atenciones se integra con H07 en S3, conservando H12 completa en S2.

#### Cómo se organiza cada página

Una fila por página; H04 reúne los dos pasos de recuperación.

| Área                    | Página y contenido                                                                                | Historia                                                         |
| ----------------------- | ------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| Pública                 | [Landing Page](#landing-page-de-ryc): presentación, servicios, zonas y WhatsApp.                  | [H01](#h01-conocer-ryc-y-contactar-desde-la-landing-page)        |
| Acceso                  | [Inicio de sesión](#inicio-de-sesión): ingreso, registro y recuperación.                          | [H02](#h02-iniciar-sesión-en-la-aplicación-web)                  |
| Acceso                  | [Crear cuenta](#crear-cuenta): registro opcional.                                                 | [H03](#h03-crear-una-cuenta-de-cliente)                          |
| Acceso                  | [Recuperar acceso](#recuperar-acceso): solicitar enlace.                                          | [H04](#h04-recuperar-el-acceso-desde-olvidé-mi-contraseña)       |
| Acceso                  | [Cambiar contraseña](#cambiar-contraseña-por-recuperación): guardar contraseña.                   | [H04](#h04-recuperar-el-acceso-desde-olvidé-mi-contraseña)       |
| Portal del cliente      | [Panel del cliente](#panel-del-cliente): resumen, solicitudes, visitas, historial y verificación. | [H05](#h05-consultar-mi-resumen-y-gestionar-mis-atenciones)      |
| Portal del cliente      | [Pagos y documentos](#pagos-y-documentos): pagos, filtros, reportes, facturación y descargas.     | [H06](#h06-consultar-mis-pagos-y-documentos)                     |
| Administración de César | [Panel de César](#panel-de-administración-de-césar): pendientes, listado y atención.              | [H07](#h07-consultar-pendientes-y-gestionar-las-atenciones)      |
| Compartida              | [Mi cuenta](#mi-cuenta): perfil e ID.                                                             | [H08](#h08-consultar-y-administrar-mi-cuenta)                    |
| Administración de César | [Clientes](#clientes): ficha, ubicaciones, cuentas e históricos.                                  | [H09](#h09-gestionar-clientes-ubicaciones-y-cuentas-autorizadas) |
| Administración de César | [Calendario](#calendario): visitas y bloqueos.                                                    | [H10](#h10-programar-visitas-y-administrar-la-disponibilidad)    |
| Administración de César | [Catálogos](#catálogos): plagas/productos.                                                        | [H11](#h11-administrar-los-catálogos-de-plagas-y-productos)      |
| Administración de César | [Cobros y documentos](#cobros-y-documentos): pagos, archivos y entregas.                          | [H12](#h12-verificar-cobros-y-gestionar-documentos-y-entregas)   |

**Contexto común:** formularios largos dentro de su sección; confirmaciones breves en diálogo. Guardar actualiza; Cancelar descarta cambios pendientes tras confirmar. Conservar registro, datos guardados, pestaña y filtros. Celular apila secciones. Listados y accesos rápidos utilizan los mismos registros/permisos.

#### Landing Page y acceso a la aplicación web

##### Landing Page de RYC

**Pública**, con [secciones y orden](#contenido-y-recorrido) aprobados por César. Una columna; desde 1024 px, texto/foto en dos si existe imagen autorizada. Sin datos de clientes ni sustitución de condiciones.

Encabezado con RYC, navegación, WhatsApp y **Ver mi historial**. Celular: **Menú** despliega sin tapar controles; contacto accesible. Enlaces internos, foco y teclado siguen el contenido.

**Contactar por WhatsApp** prepara saludo; **Preparar mi consulta** abre el [formulario](#formulario-de-contacto-por-whatsapp); **Crear cuenta**, registro. **Ver mi historial** se habilita con H05 en S4 y pasa por login si falta sesión, según [Navegación](#enlaces-entre-páginas-de-distintos-sprints). Sin número autorizado y probado en ambos dispositivos se bloquea publicar contacto.

###### Formulario de contacto por WhatsApp

Una columna, máximo 640 px; [campos y comportamiento](#formulario-breve-para-preparar-el-mensaje). **Continuar en WhatsApp** y **Copiar mensaje** validan en navegador. **Contactar sin formulario** prepara saludo; fallo de apertura/copia ofrece número/texto manuales. Pedir revisar y enviar en WhatsApp; abrir, copiar o regresar nunca muestra **Solicitud recibida** ni **Visita confirmada**.

##### Inicio de sesión

**Público. Orden:** RYC, **Iniciar sesión**, correo, contraseña, **Entrar**, recuperación, registro. Campos obligatorios/vacíos; correo común y contraseña oculta con **Mostrar contraseña**.

**Entrar** o Enter envían. El destino depende del rol y las [páginas entregadas](#enlaces-entre-páginas-de-distintos-sprints): inicialmente César va a Catálogos y el cliente a Mi cuenta; después, a sus paneles. Se mantiene el aviso de verificación si falta. **Olvidé mi contraseña** abre [Recuperar acceso](#recuperar-acceso); **Crear cuenta**, [registro](#crear-cuenta); **Volver a RYC**, Landing. WhatsApp sin sesión.

Errores: **El correo o la contraseña no coinciden.** / **Demasiados intentos. Espera un minuto y vuelve a intentarlo.** Aplicar [seguridad/sesión](#registro-e-inicio-de-sesión).

##### Crear cuenta

**Público**, una columna, [campos del registro](#campos-del-registro) en orden; nombre/correo/teléfono de una línea y contraseñas ocultas con mostrar/ocultar.

**Crear cuenta** valida, genera cuenta/ID y abre Mi cuenta hasta que H05 esté disponible; desde S4 abre el Panel. El aviso de verificación usa T009 en ambos destinos. No crea empresa ni autoriza historial. **Ya tengo cuenta** abre login.

Mensajes: **Escribe entre 8 y 128 caracteres.**, **Las contraseñas no coinciden.**, **Este correo ya está registrado. Inicia sesión o recupera tu acceso.**

##### Recuperar acceso

**Público**, desde Olvidé mi contraseña. Correo obligatorio, vacío, con regla común.

**Enviar enlace** responde para cualquier correo: **Si el correo corresponde a una cuenta, recibirás un enlace para recuperar el acceso.** Enlace de [30 minutos y un uso](#opciones-del-login). **Volver a iniciar sesión** abre login.

##### Cambiar contraseña por recuperación

Segundo paso con enlace válido. Nueva contraseña y Confirmar contraseña obligatorias/vacías, con [reglas del registro](#campos-del-registro).

**Guardar contraseña** invalida enlace/sesiones anteriores, muestra **Contraseña actualizada** y abre login; **Volver a iniciar sesión** también lleva allí. Enlace vencido/usado: **El enlace de recuperación no es válido. Solicita uno nuevo.**

#### Portal del cliente

##### Panel del cliente

**Cliente autenticado. Orden:**

1. Nombre y aviso de correo sin verificar.
2. Tarjetas: servicios recientes, próxima visita, pagado/pendiente. Una columna en celular, dos desde 640 px, separación 16 px.
3. **Solicitar consultoría**, **Solicitar nueva visita** si se permite, **Contactar por WhatsApp**. Texto: **Visita inicial gratuita en San Carlos; fuera del cantón se cotiza.**
4. Pestañas Solicitudes (inicial), Próximas visitas e Historial.

**Ver solicitudes**, **Ver próxima visita** y **Ver historial** eligen pestaña y llevan al inicio de su contenido. Un listado visible; pestañas accesibles con teclado también en celular. Detalles/formularios permanecen dentro del panel según [contexto común](#cómo-se-organiza-cada-página).

**H05 se acepta completa en S4** con su resumen pagado/pendiente mediante T087 y todas sus funciones propias. **Ver mis pagos** permanece oculto hasta que H06 se entrega en S5; habilitar y comprobar ese acceso a [Pagos y documentos](#pagos-y-documentos) corresponde a H06, según la [regla de enlaces](#enlaces-entre-páginas-de-distintos-sprints). Atención consulta los mismos pagos/archivos. Aplicar [permisos](#empresas-sedes-y-cuentas); sin asociación, mostrar vínculo, acceso a Mi cuenta para copiar ID y solicitudes propias.

###### Verificación del correo en el portal

Cuenta autenticada sin verificar: correo, instrucción de revisar mensaje, **Reenviar correo de verificación**, Mi cuenta y **Cerrar sesión**; perfil disponible.

Enlace de **60 minutos** para esa cuenta; reenvío bloqueado **60 segundos** con espera visible. Verificar actualiza Panel/habilita funciones. Error: **El enlace de verificación no es válido. Solicita uno nuevo.**

###### Solicitudes y seguimiento del cliente

Solo propias; no cambiar estados administrativos. Listado: fecha, tipo, lugar, estado, **Ver detalle**. Filtros Consultoría/Nueva visita y estado; **Limpiar filtros**. Detalle: datos enviados, costo, decisiones y programación.

Costo pendiente: **Aceptar costo de consultoría** / **No aceptar costo**, confirmando total/lugar según [decisión](#consultoría-y-aceptación-del-servicio). **Ir a pagos** muestra la orden y sus importes dentro del detalle, mediante T086/T087 ya disponibles: funciona en S4 y no redirige a H06. La consulta general, filtros y reporte de pagos de H06 llegan en S5. WhatsApp conserva referencia y decisiones en la misma solicitud.

###### Formulario de consultoría del portal

Correo verificado; [campos, orden y ubicación](#formulario-de-consultoría). **Enviar solicitud** guarda Recibida y abre detalle. **Consultar por WhatsApp** usa referencia, tipo y lugar guardados, sin duplicar ni incluir pagos/documentos.

Texto: **Enviar la solicitud no tiene costo. La visita inicial es gratuita en el cantón de San Carlos; fuera de ese cantón se cotiza y se paga antes de realizarla. La fecha indicada es una preferencia.**

###### Formulario de nueva visita

Cuenta verificada/asociada; cliente/contacto de solo lectura.

| Campo, en orden | Regla                                                                           |
| --------------- | ------------------------------------------------------------------------------- |
| Ubicación \*    | Selector de activas autorizadas; una se precarga, varias inician sin selección. |
| Teléfono \*     | Común, precargado desde cuenta si existe.                                       |
| Descripción \*  | Vacía; 10–2000.                                                                 |
| Fecha preferida | Vacía; regla común.                                                             |

**Enviar solicitud** guarda Recibida y abre detalle; **Cancelar** cierra conservando Solicitudes. WhatsApp reutiliza referencia.

Sin ubicaciones: **Contacta a César para registrar o activar el lugar de atención.** Texto: **Enviar la solicitud es gratuito. César confirmará la programación y las condiciones del servicio.**

###### Propuesta del trabajo y decisión del cliente

Cuenta solicitante autorizada: propuesta, lugar, total/moneda, anticipo, saldo y decisión. Documentos disponibles desde que se adjuntan, antes o después del trabajo.

Solo pendiente: **Aceptar servicio** / **No aceptar**. Confirmaciones: **¿Confirmas que aceptas este servicio por el monto indicado?** / **¿Confirmas que no deseas contratar este servicio?** **Cancelar** conserva decisión.

Aplicar [aceptación](#cómo-se-registra-la-aceptación-del-trabajo); mostrar referencia/anticipo/saldo y **Ir a pagos** dentro del detalle. **Completar datos de facturación** envía a revisión; WhatsApp lleva referencia y respuesta externa cierra la misma decisión pendiente.

###### Próximas visitas y solicitud de cambios

Mostrar fecha/hora, ubicación, tipo, duración y estado; identificar canceladas. Solo Programada ofrece **Solicitar cambio**: Reprogramación/Cancelación, motivo 2–1000 y fecha preferida opcional solo al reprogramar.

**Enviar solicitud** muestra **Cambio solicitado**; visita original continúa hasta revisión de César. En curso/Realizada no permiten estos cambios desde portal.

###### Historial de servicios del cliente

Línea de tiempo descendente; filtros ubicación/fechas, **Aplicar filtros**, **Limpiar filtros**. Mostrar fecha, lugar, tipo y **Ver detalle** con plagas, tratamiento, productos/cantidades/unidades, recomendaciones y recibos.

Solo publicados/autorizados, sin notas internas; deuda no oculta servicio. Datos desconocidos y empresa sin sede: [Información histórica](#información-histórica).

##### Pagos y documentos

**Cliente con correo verificado y [permisos](#empresas-sedes-y-cuentas)**. Pagos, reportes, facturación y archivos; detalle de orden con total, pagado y pendiente. Panel del cliente utiliza los mismos registros.

###### Pagos y reportes del cliente

Listado: fecha, referencia del servicio, lugar, monto/moneda, medio, estado y **Ver detalle**. Filtros Fecha desde/hasta, Estado, Medio y Ubicación si hay varias; **Aplicar filtros**, **Limpiar filtros**. Mes actual inicialmente.

Detalle: total, pagado, pendiente, instrucciones, comprobantes, documentos y WhatsApp. **Informar pago** usa [datos del reporte](#datos-del-reporte-de-pago), orden fija. Cambiar medio confirma retirar adjunto no enviado. **Enviar reporte** guarda Pendiente de revisión y muestra **Pago reportado. César debe confirmar que recibió el dinero.** **Cancelar** conserva detalle.

Estado junto al pago: **Pendiente de revisión**, César debe comprobar; **Confirmado**, dinero comprobado; **Rechazado**, motivo y **Reportar corrección**, conservando reporte anterior. César revisa en Administración.

Sumar debajo solo confirmados que cumplen filtros, por recepción real en America/Costa_Rica, **CRC/USD separados**. No sumar pendientes, rechazados ni facturas. Correcciones usan monto/fecha vigentes con seguimiento; cambios de asociación actualizan permisos. Saldo a favor queda en revisión.

Listado sin resultados: **No hay registros para mostrar.** Subtotal sin confirmados: **No hay pagos confirmados en este periodo**.

###### Datos de facturación de la orden

**Completar datos de facturación** abre los datos de la persona o empresa a cuyo nombre se emitirá la factura. Muestra la orden, su total y moneda en modo de solo lectura. Precarga los datos disponibles del receptor para confirmarlos o corregirlos en esa orden. El cliente autorizado puede usar **Enviar datos** para que César los revise. César también puede completarlos desde Administración, aunque el cliente no tenga cuenta. Se solicitan al preparar la factura, de forma independiente al registro de clientes y pagos.

| Campo | Regla |
| --- | --- |
| Nombre o razón social | Obligatorio para la factura electrónica, de 3 a 100 caracteres. Usar el nombre de quien debe recibir la factura. |
| Tipo y número de identificación | Obligatorios para la factura electrónica. Admitir cédula física, jurídica, DIMEX, NITE u otro tipo que admita el emisor para el comprobante. Validar el formato según el tipo y conservar el número como texto, hasta 20 caracteres. |
| Correo para documentos | Requerido cuando el cliente solicita recibirlos por correo. Formato de correo válido, hasta 160 caracteres. |
| Provincia, cantón y distrito | Requeridos para la factura electrónica si el receptor tiene domicilio en Costa Rica. Usar los selectores territoriales comunes. |
| Dirección detallada | Requerida para el domicilio en Costa Rica, de 5 a 160 caracteres. Registrar la dirección de facturación del receptor, que puede ser distinta del lugar del servicio. Indicar el barrio si se dispone del dato y el facturador lo solicita. |
| Actividad económica del receptor | Registrar el código confirmado cuando el facturador lo requiera para ese comprobante. |
| Información adicional | Opcional, hasta 1000 caracteres. Puede incluir una referencia de compra indicada por el cliente. |

César confirma los datos antes de emitir en el facturador externo. Las correcciones aplican a la orden y conservan la ficha general del cliente. **DIMEX**: Documento de Identidad Migratorio para Extranjeros. **NITE**: Número de Identificación Tributaria Especial. Referencias: [Anexos de Hacienda, versión 4.4](https://www.hacienda.go.cr/docs/ANEXOS_Y_ESTRUCTURAS_V4.4.pdf#page=22) y [Guía de Tico Factura](https://www.hacienda.go.cr/docs/GuiaEmisiondecomprobanteselectronicos.pdf#page=9).

###### Documentos y descargas del cliente

Listado: tipo, referencia, fecha, orden/servicio, lugar, monto/moneda y estado fiscal. Filtros tipo, lugar y fechas; **Aplicar filtros**, **Limpiar filtros**.

**Descargar recibo**, **Ver PDF**, **Descargar XML** y **Descargar respuesta** si existe. Conservar originales/correcciones; aplicar [permisos](#empresas-sedes-y-cuentas), [históricos](#información-histórica) y [estado fiscal](#documentos-fiscales-de-la-atención). Mostrar entregas autorizadas; disponibilidad en portal no prueba entrega por WhatsApp.

#### Administración de César

##### Panel de administración de César

**César.** Resumen arriba, listado debajo. La ficha reúne **Contacto y lugar, Propuesta, Programación, Pagos, Servicio y Documentos**, con referencia, cliente, ubicación y siguiente acción visibles.

| Resumen, en orden                    | Datos/acción                                                               |
| ------------------------------------ | -------------------------------------------------------------------------- |
| Visitas de hoy                       | Hora, cliente, lugar, estado; Abrir atención/Iniciar visita si se permite. |
| Solicitudes pendientes               | Portal y contactos recibidos guardados por César.                          |
| Pagos por verificar/saldos al cierre | Orden, cliente, monto/moneda; Revisar pago.                                |
| Documentos pendientes                | Referencia, respuesta/entrega pendiente; Abrir documentos.                 |

Encabezado: **Registrar contacto**, **Buscar cliente**, **Programar visita**. Tarjeta Solicitudes selecciona listado; otras abren atención/orden en su sección.

Listado de contactos, consultorías, nuevas visitas y servicios; búsqueda contacto/empresa y filtros tipo/estado. Aplicar [contexto común](#cómo-se-organiza-cada-página); Calendario/Cobros reutilizan registros.

Resumen: una columna celular, dos desde 1024 px. En celular precede al listado; elegir atención abre formularios. Conservar foco al abrir/cerrar ficha; teclado disponible. Solo datos del servidor: enlace público de WhatsApp no crea filas.

###### Registro rápido de un contacto

Desde Panel o ficha del cliente; **Buscar cliente** por nombre/teléfono/identificación, precargado desde ficha. Cliente activo y ubicación completa se exigen antes de cotizar/programar.

| Campo, en orden        | Regla                                                                                   |
| ---------------------- | --------------------------------------------------------------------------------------- |
| Cliente existente      | Selector con búsqueda; vacío salvo desde ficha. Solo activos para atención nueva.       |
| Nombre del contacto \* | 2–100; precargado al elegir cliente, editable si llama otra persona.                    |
| Teléfono \*            | Común; precargado si existe.                                                            |
| Lugar indicado         | Vacío/dato conocido, hasta 500; sin considerar ubicación verificada.                    |
| Motivo \*              | 10–2000; consulta recibida por César.                                                   |
| Fecha preferida        | Regla común.                                                                            |
| Origen \*              | WhatsApp inicialmente; Llamada/Presencial/Otro medio acordado. Otro: descripción 2–100. |

**Guardar contacto** valida y abre ficha Recibida con referencia/origen/fecha; no crea automáticamente cliente, empresa, cuenta, lugar definitivo, orden, pago o visita. **Cancelar** aplica cambios pendientes.

Elegir/crear cliente y ubicación reutiliza contacto. Coincidencias: **Abrir registro existente** / **Continuar como contacto distinto**, sin fusionar/asociar. WhatsApp no envía documentos ni cambia seguimiento. Celular una columna/acciones apiladas; computadora hasta dos, motivo a todo el ancho.

###### Consultorías y propuesta del trabajo

Listado: fecha, contacto, tipo, empresa, lugar, origen Portal/WhatsApp/registro de César, estado y **Ver detalle**. Filtros estado/tipo/contacto-empresa. **Registrar contacto** abre su formulario; detalle reúne solicitud, lugar, cotización, orden, pagos, visita y decisiones.

César introduce el precio manual fuera de San Carlos; dentro se fija ₡0. Acciones: **Revisar solicitud**, **Revisar costo**, **Programar consultoría**, **Registrar consultoría realizada**, **Preparar propuesta**, **Registrar decisión**, **Cancelar consultoría**, según [costo](#consultoría-y-aceptación-del-servicio), [estados](#estados-de-la-consultoría) y [aceptación](#cómo-se-registra-la-aceptación-del-trabajo). Exigir cliente/lugar completos para cotizar/programar. Leer/elegir cliente no cambia estados ni asocia. Cancelación previa: motivo 2–1000; corrección: fecha/motivo.

Compartir propuesta al contacto autorizado por WhatsApp y registrar envío; también visible a cuenta solicitante autorizada. Decisión: resultado, fecha real, canal Portal/WhatsApp/Llamada/Presencial/Otro medio acordado y nota opcional hasta 1000; sin duplicar orden.

**Preparar mensaje** copia referencia/lugar/condiciones, sin enviar ni confirmar recepción. Registrar realización aplica [pago previo](#visitas-y-calendario).

###### Nuevas visitas y cambios por revisar

Listado: fecha, cliente, lugar, tipo Nueva visita/Cambio de visita, preferencia, estado y **Ver detalle**.

Estados de nueva visita: **Recibida, En revisión, Programada, Cancelada**; de cambio: **Recibida, En revisión, Aplicada, No aplicada**.

**Revisar solicitud**, **Programar visita**, **Aplicar cambio**, **No aplicar**; cancelar/no aplicar exige motivo 2–1000. Revisar conserva agenda; aplicar registra cambio/cancelación y resultado en portal. Programar enlaza una visita; trabajo nuevo con cobro exige propuesta y orden aceptadas. Puede programarse con pago pendiente; iniciar exige el anticipo confirmado.

###### Programación y estado de una visita

| Campo, en orden | Regla                                                                                                                   |
| --------------- | ----------------------------------------------------------------------------------------------------------------------- |
| Cliente \*      | Selector, sin selección; activos.                                                                                       |
| Ubicación \*    | Dependiente, inhabilitada hasta cliente; solo sus activas.                                                              |
| Tipo \*         | Selector Consultoría/Tratamiento/Seguimiento; sin selección.                                                            |
| Orden de cobro  | Selector dependiente, obligatorio para atención nueva cobrada; aceptada del mismo cliente/lugar, sin selección inicial. |
| Inicio \*       | Fecha/hora vacía; presente/futura.                                                                                      |
| Duración \*     | Entero vacío; 15–480 minutos.                                                                                           |
| Descripción     | Vacía, hasta 500.                                                                                                       |
| Estado \*       | Solo lectura, Programada inicialmente; acciones autorizadas.                                                            |

Filas: cliente/ubicación; tipo/duración; orden; fecha/hora; descripción. Mostrar pago requerido/confirmado; desde solicitud, cliente/lugar precargados y fijos.

**Guardar visita/Cancelar**. Programada: **Iniciar visita/Reprogramar/Cancelar visita**. En curso: **Finalizar atención** con servicio real. Realizada/Cancelada conserva seguimiento. Reprogramar pide inicio, duración y motivo 2–1000; cancelar, confirmación/motivo; corregir finalizados, motivo.

Aplicar [agenda y pago previo](#visitas-y-calendario), incluida publicación directa. Mensajes: **Ese horario se superpone con otra visita o bloqueo de agenda.** / **Falta confirmar el pago requerido para iniciar esta atención.**

###### Servicio y tratamiento realizado

Listado: fecha, cliente, lugar, tipo, estado, **Ver detalle**; filtros cliente/lugar/tipo/fechas. Grupos: Datos de atención, Plagas y productos, Tratamiento, Recomendaciones, Observaciones internas.

Para nuevos: cliente, ubicación, fecha real no futura y tipo obligatorios; visita precarga cliente/lugar/orden. Aplicar [campos del servicio](#servicio-realizado) y [tratamiento](#registro-del-tratamiento). Plagas múltiples; **Añadir producto/Quitar fila**, producto vertical en celular y tabla en computadora.

**Finalizar y publicar** confirma/valida datos y [pago previo](#visitas-y-calendario); publica servicio, marca visita Realizada y muestra saldo, sin exigir deuda restante pagada. Excepción histórica y notas privadas vigentes. **Corregir servicio** conserva motivo 2–1000, fecha y seguimiento.

###### Pagos y documentos dentro de la ficha de atención

Pagos: orden, comprobantes, confirmados, saldo y [revisión](#revisión-de-pagos-recibidos). Documentos: [recibos](#recibos-no-fiscales), [fiscales](#documentos-fiscales-de-la-atención) y [entregas](#entrega-de-documentos-de-la-atención). Reutilizar formularios con cliente/orden precargados, sin salir de atención.

##### Clientes

**César.** Listado, registro/edición y ficha. Mostrar nombre/razón social, tipo, contacto, teléfono, estado; buscar nombre/razón social/teléfono/identificación, filtrar Particular/Empresa y Activo/Inactivo.

**Ver/Editar/Desactivar/Reactivar/Nuevo cliente**. Celular: **Abrir ficha** principal; resto en menú identificado. Desactivar con confirmación conserva ficha, lugares, asociaciones e historial, permite consulta autorizada y bloquea atención nueva hasta reactivar. Coincidencias no fusionan/asocian.

###### Formulario de cliente particular o empresa

Elegir tipo y [campos](#clientes-ubicaciones-y-servicios). Primera fila: nombre/teléfono o razón social/nombre comercial; correo/identificación juntos, notas a todo el ancho; demás en orden y una columna celular.

**Guardar cliente/Cancelar**. Editar precarga y fija tipo. No exige cuenta ni correo; Activo inicial, notas privadas.

###### Ficha del cliente y cuentas autorizadas

Encabezado: nombre/razón social, tipo, estado. Secciones: Datos, Atenciones, Ubicaciones, Cuentas, Historial, Pagos y Documentos. H09 se acepta completa en S2 con sus funciones propias e históricos. Los accesos al panel de atenciones y **Registrar contacto** se habilitan con H07 en S3, manteniendo cliente y referencias precargados según la [regla de enlaces](#enlaces-entre-páginas-de-distintos-sprints).

Cuentas: nombre, correo, ID, alcance, sede, fecha. **Asociar cuenta** pide ID; **Buscar cuenta** muestra nombre/correo verificado. Errores: **Introduce un ID de cuenta válido.** / **No se encontró una cuenta con ese ID.**

Comprobar [autorización por ID](#asociación-mediante-id): canal WhatsApp/Llamada/Otro medio acordado (Otro: descripción 2–100) y **He confirmado que esta persona está autorizada para consultar este historial**. Empresa: Todas las sedes/Una sede propia; particular: sus ubicaciones, sin selector empresarial.

**Guardar asociación** exige correo verificado/autorización; registra responsable, fecha, cuenta, cliente, alcance, sede y canal. **Cambiar alcance**: nueva comprobación, motivo 2–1000, antes/después y fecha. **Retirar asociación** confirma y revoca el acceso concedido por esa asociación. Las solicitudes y órdenes propias siguen sujetas a los [permisos generales](#permisos-de-consulta-y-solicitud). No duplicar; retirar anterior antes de otro cliente.

###### Ubicaciones del cliente

Listado: nombre, dirección, provincia/cantón/distrito, estado; **Editar/Desactivar/Reactivar**. Formulario: cliente fijo, nombre, territorio, dirección, acceso, frecuencia, estado según [Ubicación](#ubicaciones-del-cliente). Activo inicial; frecuencia opcional de 1–365 días enteros, acordada con César, sin recomendar tratamiento.

**Guardar ubicación/Cancelar** cierra en página de origen; desde atención, guardar selecciona lugar y conserva otros datos. Inactiva conserva historial y bloquea atención nueva.

###### Registro de servicios anteriores

**Registrar servicio anterior** abre Registro histórico desde ficha; cliente obligatorio, lugar/fecha pueden desconocerse. Aplicar [históricos](#información-histórica) y límites de datos introducidos. Revisar/publicar habilita consulta autorizada.

**Clasificar sede** exige sede de la misma empresa y fecha/responsable/motivo. Sin ubicación no generar próxima visita.

##### Calendario

**César.** Mes/Semana/Lista, periodo visible, **Hoy/Anterior/Siguiente**. Visita con hora/cliente/lugar; seleccionar abre detalle/acciones.

**Programar visita** reutiliza [formulario](#programación-y-estado-de-una-visita); guardar/cancelar conserva periodo. Zona/formatos según [Visitas](#visitas-y-calendario).

**Bloquear horario**: descripción 2–500 e inicio/final obligatorios, final posterior; traslado/indisponibilidad sin cliente. Impedir solapamientos; modificar/retirar conserva seguimiento.

**Sugerir próxima visita** = fecha del servicio finalizado + frecuencia del lugar. César revisa horario/duración/conflictos y confirma; sugerir no reserva.

##### Catálogos

**César.** Plagas/Productos con búsqueda por nombre, filtro de estado y [campos](#plagas-productos-y-tratamientos). Listar nombre/descripción/estado de plagas; nombre comercial/ingrediente/referencia/estado de productos. Nombre/ingrediente de una línea, descripción/nota de varias.

**Guardar/Cancelar/Editar/Desactivar/Reactivar**; Activo inicial. Desactivar confirma, conserva referencias históricas y excluye uso nuevo.

##### Cobros y documentos

**César.** Pagos, Recibos y Documentos fiscales. La ficha muestra el total y la moneda acordados, el dinero confirmado y el saldo. Desde la misma orden se usan estas acciones, también cuando el cliente carece de cuenta:

1. **Registrar pago recibido** guarda cuánto entró, en qué fecha y por qué medio. La moneda viene de la orden. Adjuntar el comprobante bancario cuando lo exige el medio.
2. **Revisar datos de facturación** confirma a nombre de quién se emitirá la factura. César puede completar [los datos del receptor](#datos-de-facturación-de-la-orden) en la misma ficha.
3. **Adjuntar documento fiscal** guarda el XML y el PDF de la factura ya emitida. Su total y moneda se cotejan con el XML. **Registrar entrega** deja constancia de cuándo y por qué medio se envió al cliente.

Los formularios se reutilizan desde la atención con cliente, lugar y orden precargados.

###### Revisión de pagos recibidos

Listado: fecha, cliente, sede, orden, concepto, medio, monto, referencia, estado, **Revisar**. Filtros estado (inicial Pendiente de revisión), cliente/sede/medio/fechas. Detalle: reporte, instrucciones, comprobante, verificaciones y saldo; origen Portal/WhatsApp/Registro de César, cliente/orden precargados desde atención.

Para SINPE Móvil o transferencia, César comprueba el ingreso y su moneda en la cuenta bancaria de RYC según las [reglas de pago](#datos-del-reporte-de-pago). Para efectivo, comprueba que recibió físicamente el dinero; no se exige referencia ni comprobante bancario. En todos los medios, solo la confirmación de César reduce el saldo.

- **Confirmar pago**: monto/fecha reales precargados; diferencias exigen motivo 2–1000 y **He comprobado que RYC recibió este dinero**, una vez.
- **Rechazar reporte**: motivo 2–1000 junto al pago; comunicar resultado por canal acordado.
- **Registrar pago recibido**: cliente/orden/concepto/medio/monto/fecha y [referencia/archivo según medio](#datos-del-reporte-de-pago), también sin cuenta.
- **Corregir registro de pago**: motivo, antes/después y responsable, sin alterar facturas.
- **Adjuntar recibo/Adjuntar documento fiscal/Revisar datos de facturación**.

Duplicado abre existente: **Esta referencia ya tiene un pago confirmado. Revisa el registro.** Exceso: **Saldo a favor pendiente de revisión**, sin devolver ni aplicar a otra orden automáticamente.

###### Recibos no fiscales

Constancias de dinero confirmado. Listado: referencia, cliente/lugar, orden/pago, fecha, monto/moneda; **Ver/Descargar/Sustituir archivo**. Filtros cliente/lugar/referencia/fechas. Desde pago confirmado precargar cliente/orden/pago/monto/moneda.

| Campo        | Regla                                                                  |
| ------------ | ---------------------------------------------------------------------- |
| Cliente \*   | Con o sin cuenta.                                                      |
| Orden        | Obligatoria en cobro nuevo; aceptada, sin exigir servicio finalizado.  |
| Pago         | Obligatorio en recibo nuevo; confirmado.                               |
| Servicio     | Opcional cuando exista; no exigir para anticipo.                       |
| Referencia   | Obligatoria en nuevo, hasta 100; histórico desconocido: No registrado. |
| Fecha        | Obligatoria en nuevo; real, no futura.                                 |
| Monto/moneda | Obligatorios en nuevo; positivo, dos decimales, CRC/USD del pago.      |
| Archivo \*   | PDF/JPG/PNG, tipo real, máximo 5 MiB.                                  |
| Nota interna | Hasta 1000, privada.                                                   |

Mostrar nombre/tamaño y **Quitar archivo** antes de enviar. **Guardar recibo/Cancelar**; nombre generado/archivo privado. Sustituir conserva versión/motivo 2–1000, sin aplicar a facturas. Históricos conservan relaciones conocidas; Clasificar sede usa lugar del mismo cliente con seguimiento.

###### Documentos fiscales de la atención

Facturas/notas externas. Listado: tipo, consecutivo, cliente/sede, orden, emisión, total/moneda, estado, **Ver detalle**. Filtros cliente/sede/tipo/estado/fechas. **Adjuntar documento** abre:

| Campo                 | Regla                                                                                                                                    |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Cliente/orden         | Obligatorios en nuevos; cliente y sede de orden, sin mezclar sedes.                                                                      |
| Tipo \*               | Factura electrónica, nota de crédito/débito.                                                                                             |
| Consecutivo/clave \*  | Copiados del XML, no generados: consecutivo de 20 dígitos y clave de 50 caracteres, respetando el formato del emisor; únicos por emisor. |
| Emisión \*            | Fecha/hora real, no futura.                                                                                                              |
| Total/moneda \*       | Total positivo del XML, hasta cinco decimales, sin recortar su precisión; moneda igual a la orden. No modifica el saldo.                 |
| Relación con cobro \* | Consultoría/anticipo/saldo/total.                                                                                                        |
| Pago relacionado      | Uno o varios de la misma orden.                                                                                                          |
| Documento corregido   | Obligatorio en notas/reemplazo rechazado; original de la misma orden.                                                                    |
| XML original          | Obligatorio en nuevo; válido, máximo 5 MiB, sin resolver entidades externas.                                                             |
| PDF                   | Obligatorio en nuevo; válido, máximo 5 MiB.                                                                                              |
| Respuesta de Hacienda | Cuando exista; XML, máximo 5 MiB, misma clave.                                                                                           |
| Estado \*             | Solo lectura: Pendiente de respuesta; Aceptado/Rechazado solo según XML de respuesta válido.                                             |

Archivos: nombre/tamaño, **Quitar archivo** antes de guardar. **Guardar documento** valida formato/pertenencia y coteja metadatos/XML; no valida en línea con Hacienda. Sin respuesta, Pendiente. **Adjuntar respuesta** conserva archivo/actualiza estado sin sustituir original. Formatos de referencia: [Hacienda, anexos 4.4, encabezado y total](https://www.hacienda.go.cr/docs/ANEXOS_Y_ESTRUCTURAS_V4.4.pdf). Los históricos conservan originales y datos disponibles según [Información histórica](#información-histórica).

**Ver PDF/Descargar XML/Descargar respuesta/Adjuntar nota relacionada**, esta a original de misma orden. **Adjuntar comprobante corregido** enlaza nuevo/rechazado, conservando ambos; no eliminar/reemplazar facturas ni fabricar históricos. Revisar [receptor](#datos-de-facturación-de-la-orden) sin alterar ficha maestra.

###### Entrega de documentos de la atención

**Preparar entrega** descarga archivos/copia recomendaciones, sin enlaces públicos permanentes. **Registrar entrega**, dentro de orden:

| Campo           | Regla                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------- |
| Destinatario \* | Precargado, 2–150.                                                                          |
| Canal \*        | Inicialmente vacío: WhatsApp/correo/presencial/otro acordado; Otro exige descripción 2–100. |
| Fecha/hora \*   | Actual editable, no futura.                                                                 |
| Elementos \*    | Uno o más documentos/recomendaciones de atención.                                           |

**He realizado esta entrega** conserva datos, responsable y fecha de declaración. Descargar, adjuntar o abrir WhatsApp no registra entrega ni acredita lectura.

#### Cuenta compartida por portal y administración

##### Mi cuenta

**Cliente y César, perfil propio.** Nombre, correo, teléfono e ID; correo/ID de solo lectura. **Copiar ID** muestra **ID copiado**. **Editar datos** habilita nombre/teléfono con [reglas del registro](#campos-del-registro); **Guardar cambios/Cancelar**. **Recuperar contraseña** abre recuperación; **Cerrar sesión** invalida sesión y abre login. Desde S1, una cuenta de cliente sin verificar dispone aquí del aviso y reenvío de T009 mientras H05 no esté entregada; se aplican las mismas [reglas de verificación](#verificación-del-correo-en-el-portal).

### Comprobaciones del sistema

Documentar entradas, pasos y resultados esperados de estos casos; rotular **simulado** cualquier resultado ficticio. Cada enlace remite a las reglas y mensajes aplicables.

| Grupo y reglas                                                                               | Casos y resultado esperado                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Registro y acceso](#registro-e-inicio-de-sesión)                                            | Rechazar datos inválidos conservando lo válido; crear solo cliente. Sin verificar, editar perfil pero no solicitar. Rechazar enlaces inválidos, vencidos o usados; recuperación una sola vez.                                                                                                                                                                                   |
| [Asociaciones y permisos](#empresas-sedes-y-cuentas)                                         | Copiar/asociar ID correcto y revocar el acceso concedido al retirar la asociación. Comprobar aparte los permisos sobre solicitudes y órdenes propias. Probar dos clientes y dos sedes sin consultas ni descargas ajenas. Restringir historia sin sede y órdenes anteriores al alcance activo.                                                                                   |
| [Solicitudes y aceptación](#solicitudes-y-seguimiento-del-cliente)                           | Rechazar empresa sin nombre, fecha pasada, lugar inactivo/ajeno o aceptación sin propuesta pendiente. Cancelar conserva decisión; aceptar crea una orden.                                                                                                                                                                                                                       |
| [Agenda y cambios](#visitas-y-calendario)                                                    | Cambio solicitado conserva visita hasta decisión de César. Rechazar superposición con visita/bloqueo sin reservar horario.                                                                                                                                                                                                                                                      |
| [Clientes](#clientes) y [catálogos](#catálogos)                                              | Registrar sin cuenta/correo. Desactivar conserva historial y bloquea uso nuevo; producto previo sigue visible.                                                                                                                                                                                                                                                                  |
| [Cobro previo](#consultoría-y-aceptación-del-servicio)                                                  | San Carlos ₡0; fuera 100% confirmado y trabajo 50%, incluso al publicar directamente. San Carlos conserva importe cero; fuera se guarda el precio manual de César. La aceptación conserva monto, moneda, condiciones e instrucciones.                                                                                                                                                                                                                                |
| [Pagos](#revisión-de-pagos-recibidos)                                                        | Una orden en USD no admite SINPE Móvil y la transferencia debe coincidir con la moneda de la orden. Repetir reporte/referencia no duplica dinero. Pendientes/rechazados no reducen saldo; efectivo confirmado sin cuenta sí. Deuda restante permite publicación.                                                                                                                                                                                                                    |
| [Servicios](#servicio-y-tratamiento-realizado)                                               | Rechazar tratamiento sin plaga/justificación preventiva y cantidades no positivas. Publicar tratamiento y recomendaciones reales, sin notas internas.                                                                                                                                                                                                                           |
| [Historia anterior](#registro-de-servicios-anteriores)                                       | Lugar desconocido: **No registrado**; fecha desconocida: **Fecha no registrada**. No generar visita ni inventar datos.                                                                                                                                                                                                                                                          |
| [Recibos](#recibos-no-fiscales) y [documentos fiscales](#documentos-fiscales-de-la-atención) | Rechazar tipo/tamaño inválido, extensión falsa, identificadores fiscales incompletos, respuesta XML de otra clave y entidades externas. Conservar el total original del XML hasta cinco decimales. Versionar recibo; conservar originales, notas y corregido enlazado al rechazado. Facturas/estado fiscal no alteran saldo. Admitir anticipos y documentos antes de finalizar. |
| [Datos de facturación](#datos-de-facturación-de-la-orden) | Completar y revisar un receptor nacional para una orden con o sin cuenta. Exigir identificación y domicilio cuando correspondan, validar formatos y conservar el total, la moneda, el saldo y la ficha general. |
| [Contacto público](#formulario-de-contacto-por-whatsapp)                                     | Sin cuenta en celular/computadora; preservar tildes, saltos y opcionales. Abrir/copiar no registra ni reserva; fallos ofrecen número/texto.                                                                                                                                                                                                                                     |
| [Contacto administrativo](#registro-rápido-de-un-contacto)                                   | Guardar sin ficha/lugar completos; reutilizar referencia sin duplicar. Cotizar/programar exige cliente y ubicación comprobados.                                                                                                                                                                                                                                                 |
| [Canales y entrega](#entrega-de-documentos-de-la-atención)                                   | Portal/WhatsApp conservan solicitud, orden y dinero únicos. Entregar sin cuenta; asociación posterior conserva archivos. Adjuntar/descargar no entrega ni acredita lectura.                                                                                                                                                                                                     |
| [Consulta de pagos](#pagos-y-reportes-del-cliente)                                           | Combinar/limpiar filtros de fecha, estado, medio y ubicación; mostrar motivo de rechazo. Sumar solo confirmados del periodo por moneda; descargar recibos/facturas desde el mismo detalle.                                                                                                                                                                                      |
| [Panel del cliente](#panel-del-cliente)                                                      | Tarjetas abren su pestaña y un listado a la vez; guardar/cancelar conserva contexto. Ver mis pagos abre Pagos y documentos cuando se entrega H06 en S5; correo/asociación limitan acceso.                                                                                                                                                                                                                   |
| Uso general                                                                                  | Reenvíos sin duplicados; completar con teclado y pantalla pequeña. César recorre celular/computadora; registrar dificultades y correcciones.                                                                                                                                                                                                                                    |

---

## Semana 4 · Interacción e integración entre procesos

> **Fecha lectiva de referencia:** miércoles 7 de octubre de 2026, correspondiente a la Semana 4.
>
> **Resumen:** Product Backlog inicial y continuidad entre planificación, ejecución y seguimiento.

El material de Semana 4 introduce el Product Backlog inicial, la selección de trabajo para un sprint y su seguimiento. El desarrollo consolidado del backlog, la DoD y los Sprint Backlogs se presenta en [Semana 5](#semana-5--integración-dod-y-sprint-backlogs).

El backlog alimenta la planificación del sprint; sus tareas describen la ejecución prevista y las comprobaciones permiten revisar el resultado y ajustar el plan. La [DoD](#criterios-de-terminación-y-aceptación) define la calidad exigida. La estimación vigente y la proyección de entregas se documentan en [Semana 6](#semana-6--estimación-y-planificación-de-entregas).

---

## Semana 5 · Integración, DoD y Sprint Backlogs

> **Fecha lectiva de referencia:** miércoles 14 de octubre de 2026, correspondiente a la Semana 5.
>
> **Resumen:** Consolidación del Product Backlog, criterios de calidad, Sprint Backlog 1 y planificación del escenario de cinco sprints.

El material de esta semana pide la DoD y el Sprint Backlog 1 a partir del backlog iniciado en Semana 4. Este apartado reúne el backlog detallado, las tareas y las historias con sus subdivisiones. Los cinco Sprint Backlogs describen la ejecución hipotética; sus fechas se mantienen como referencias del escenario. Las [estimaciones, capacidad y costos](#estimación-y-asignación-de-las-tareas) se desarrollan en Semana 6.

### Product Backlog priorizado

El Product Backlog reúne **12 historias principales**. H05, H07, H09 y H12 contienen cuatro subdivisiones cada una: **16 subdivisiones en total**. La estimación vigente es de **124 puntos de historia**, adoptada como línea base de planificación de la simulación según la [formalización documentada](#formalización-de-los-puntos-de-historia).

La tabla se presenta por identificador. El **Orden de prioridad** combina valor operativo y dependencias: acceso, Landing y catálogos primero; clientes y cobros después; agenda y atención completas antes del Portal del cliente. Recuperación y Mi cuenta se incluyen con el acceso para ofrecer un recorrido completo. Los resúmenes se construyen después de las funciones que producen sus datos.

| Historia principal | Subdivisiones | Orden de prioridad | Prioridad | Puntos vigentes |
| --- | --- | ---: | --- | ---: |
| [H01: Conocer RYC y contactar desde la Landing Page](#h01-conocer-ryc-y-contactar-desde-la-landing-page) | — | 3 | Alta | 5 |
| [H02: Iniciar sesión en la aplicación web](#h02-iniciar-sesión-en-la-aplicación-web) | — | 1 | Alta | 5 |
| [H03: Crear una cuenta de cliente](#h03-crear-una-cuenta-de-cliente) | — | 4 | Alta | 5 |
| [H04: Recuperar el acceso desde Olvidé mi contraseña](#h04-recuperar-el-acceso-desde-olvidé-mi-contraseña) | — | 5 | Alta | 5 |
| [H05: Consultar mi resumen y gestionar mis atenciones](#h05-consultar-mi-resumen-y-gestionar-mis-atenciones) | H05.1–H05.4 | 11 | Media | 18 (subtotal) |
| [H06: Consultar mis pagos y documentos](#h06-consultar-mis-pagos-y-documentos) | — | 12 | Media | 8 |
| [H07: Consultar pendientes y gestionar las atenciones](#h07-consultar-pendientes-y-gestionar-las-atenciones) | H07.1–H07.4 | 10 | Alta | 20 (subtotal) |
| [H08: Consultar y administrar Mi cuenta](#h08-consultar-y-administrar-mi-cuenta) | — | 6 | Alta | 3 |
| [H09: Gestionar clientes, ubicaciones y cuentas autorizadas](#h09-gestionar-clientes-ubicaciones-y-cuentas-autorizadas) | H09.1–H09.4 | 7 | Alta | 21 (subtotal) |
| [H10: Programar visitas y administrar la disponibilidad](#h10-programar-visitas-y-administrar-la-disponibilidad) | — | 9 | Alta | 8 |
| [H11: Administrar los catálogos de plagas y productos](#h11-administrar-los-catálogos-de-plagas-y-productos) | — | 2 | Alta | 5 |
| [H12: Verificar cobros y gestionar documentos y entregas](#h12-verificar-cobros-y-gestionar-documentos-y-entregas) | H12.1–H12.4 | 8 | Alta | 21 (subtotal) |
| **Total** | **16 subdivisiones en 4 historias principales** | — | **10 principales Alta / 2 principales Media** | **124** |

Los subtotales de las cuatro historias desglosadas incluyen sus subdivisiones. Los puntos se suman una sola vez: **44 puntos de las ocho historias sin subdividir + 80 de las dieciséis subdivisiones = 124**. Los puntos expresan esfuerzo relativo, complejidad e incertidumbre. Las horas-persona se conservan en la tabla de estimaciones técnicas.

Terminar una historia principal desglosada exige comprobar todas sus subdivisiones y los componentes comunes que correspondan. Propuestas, órdenes, saldos, permisos y facturación utilizan los mismos registros y se construyen y estiman una vez.

### Criterios utilizados para priorizar

1. **Preparación y acceso completos:** modelo, estilos, permisos necesarios, correo, cuenta de César, registro, recuperación y Mi cuenta antes de depender de ellos. La Landing y los catálogos aportan valor desde el primer sprint.
2. **Datos administrativos antes del autoservicio:** particulares, empresas, sedes, cuentas autorizadas, antecedentes, cobros y documentos permiten operar sin exigir una cuenta al cliente.
3. **Operación antes de resúmenes:** agenda, contacto, cotización manual, aceptación, pago previo y tratamiento antes del resumen administrativo; el resumen del cliente espera sus consultas de solicitudes, visitas, historial y el cálculo de pagado/pendiente (T087), mientras que el enlace a Pagos y documentos se habilita al entregarse H06 en S5.
4. **Páginas completas:** todas las tareas propias, subdivisiones, componentes, validaciones y acciones de una página deben estar listas al aceptarla. Los enlaces a otras páginas independientes siguen la [regla de navegación](#enlaces-entre-páginas-de-distintos-sprints); no permiten posponer funciones propias.
5. **Reutilización comprobada:** cada componente se construye y estima una vez, antes de su primera página o en ese mismo sprint. Las páginas siguientes verifican su integración dentro de sus propias tareas.
6. **Capacidad y calidad:** respetar dependencias, disponibilidad por especialidad, revisión y DoD. Si el conjunto no cabe, revisar recursos y presupuesto manteniendo los cinco sprints, sin declarar trabajo incompleto como terminado.

### Criterios de terminación y aceptación

**Calidad del producto representado — Definición de Terminado (DoD):**

Cada historia y página debe cumplir todos sus criterios y tareas propios, incluidas las subdivisiones y los componentes comunes necesarios, dentro del sprint de entrega. Una página parcial no se acepta ni suma puntos. Un enlace a otra página independiente puede activarse al entregarse su destino, conforme a la [regla de navegación](#enlaces-entre-páginas-de-distintos-sprints); esto no deja incompletas las funciones aceptadas ni permite aplazar validaciones o permisos. Además se aplican los siguientes criterios de calidad:

1. **Pruebas:** definir los casos unitarios, de integración y manuales aplicables, con entradas, pasos y resultados esperados; resolver los fallos que impidan aceptar la historia.
2. **Seguridad:** comprobar validaciones y permisos en el servidor para proteger los registros y archivos de cada cliente y sede.
3. **Uso en dispositivos:** comprobar celular, computadora y teclado, con etiquetas, foco visible y conservación del registro abierto y sus datos al guardar o cancelar.
4. **Revisión técnica:** otro Developer revisa cada cambio de código antes de integrarlo. Se registran el revisor y su visto bueno tras resolver las observaciones que impiden integrar.
5. **Integración:** incorporar los cambios a la rama principal y comprobarlos en el entorno de pruebas previsto, conservando las funciones anteriores; los formularios compartidos utilizan los mismos registros y todos los componentes necesarios están disponibles antes de aceptar la página.
6. **Documentación:** actualizar la documentación mínima de la función y su evidencia de comprobación, diferenciando resultados ejecutados y supuestos simulados.

**Control del expediente, estimaciones y presupuesto:** cada una de las 105 tareas registra su resultado, dependencias, sprint, profesional y estimaciones. La planificación conserva los 105 identificadores y los totales de esfuerzo; las revisiones de secuencia y recursos quedan justificadas. Las sumas y los bloques deben ser consistentes y el presupuesto, recalculable. Los cambios justificados de estimación o presupuesto conservan el motivo y los valores anteriores y actualizan los cálculos y apartados afectados. Brian y Jeremy realizan la revisión cruzada del expediente.

**Aceptación final del escenario:** S5 exige HTTPS, correo, persistencia, restauración, guía y aceptación, con riesgos, cambios y resultados documentados.

En el curso se documentan los casos y la evidencia esperada de esa ejecución; los resultados supuestos se rotulan **simulados**. El cierre académico exige coherencia y revisión documental, sin entregar una aplicación funcional real.

### Sprints y Sprint Backlogs

El escenario termina en **10 semanas y 5 sprints de 2 semanas**, incluido el cierre. **Cada una de las 12 historias principales se construye y acepta completa en un solo sprint**, con todas sus tareas propias, subdivisiones y componentes necesarios. H04 reúne dos páginas que se entregan juntas; las demás historias conservan su página. Son **13 páginas, 16 subdivisiones y 105 tareas únicas**.

Cada sprint incluye una **Sprint Review planificada** en su fecha de referencia, facilitada por SM como Scrum Master del escenario. La [Semana 9](#semana-9--funciones-responsabilidades-y-equipo-del-proyecto) desarrolla las actas de Review y Retrospective de S1 como caso documental, con resultados y comentarios supuestos identificados. Las demás revisiones permanecen planificadas; ninguna se presenta como una reunión real realizada.

Las ocho historias sin subdividir y las dieciséis subdivisiones conservan las 24 unidades de estimación y los **124 puntos**, contados una vez. Las cuatro subdivisiones de cada principal se entregan juntas; no se acepta una página a medias para completar sus otras partes después.

Se reservan bloques para las **1.482 horas-persona desfavorables**, sin reducir las estimaciones **466 / 926 / 1.482 h**. Cada tarea tiene un sprint, profesional y bloque. **T009 — Verificación de correo y T026 — Descargas de documentos** se tratan como componentes comunes: se preparan antes de las páginas que los reutilizan y mantienen sus ID y horas. T094, T098 y T103 se completan cada una en un solo sprint; ya no se reparten en etapas de sprints distintos.

Cada página se integra, prueba y documenta en su sprint según la DoD. La reutilización no vuelve a cobrar la construcción de un componente; las comprobaciones de integración de una nueva página están incluidas en sus tareas. S5 añade regresión y aceptación global. El curso entrega el expediente teórico; las ejecuciones y resultados representados se identifican como **simulados**.

#### Sprint 1: base técnica, acceso completo, Landing y catálogos

**Semanas simuladas 1–2; revisión de referencia 23/09/2026.**

**Objetivo:** Habilitar la Landing, el acceso completo, Mi cuenta y los catálogos de César, con correo y entorno disponibles.

**Incremento previsto:** Se entregan Landing, login, registro, las dos páginas de recuperación, Mi cuenta y Catálogos. Cada página incluye sus componentes y comprobaciones. César comienza en Catálogos y el cliente en Mi cuenta; los menús y enlaces solo ofrecen páginas ya disponibles. Los paneles pasan a ser el destino de entrada al entregarse completos.

**Sprint Backlog:** 26 tareas únicas; **216 h base y 342 h reservadas** para cubrir el caso desfavorable. **Puntos:** 28.

| Historia o trabajo común | Tareas incluidas | Base (h) | Desfavorable (h) |
| --- | --- | --- | --- |
| H01 — Conocer RYC y contactar desde la Landing Page | T001, T002 | 20 | 30 |
| H02 — Iniciar sesión en la aplicación web | T003, T004 | 14 | 22 |
| H03 — Crear una cuenta de cliente | T005, T006 | 16 | 24 |
| H04 — Recuperar el acceso desde Olvidé mi contraseña | T007, T008 | 8 | 12 |
| H08 — Consultar y administrar Mi cuenta | T041, T042 | 10 | 16 |
| H11 — Administrar los catálogos de plagas y productos | T064–T067 | 24 | 40 |
| Componentes y tareas comunes | T009, T078–T083, T088, T092, T093, T100, T101 | 124 | 198 |

**Acciones de riesgo del Sprint Backlog:** AR01, AR02, AR06, AR08, AR09, AR10 y AR12, con estado inicial **Por hacer**, conforme al [plan de Semana 8](#acciones-de-riesgo-en-los-sprint-backlogs). Detallan controles de las tareas existentes; se conservan sus responsables técnicos, estimaciones y puntos.

**Aceptación:** verificar la página completa, sus componentes, pruebas, permisos, precedencia y carga profesional. Ninguna tarea propia o componente necesario queda pendiente para aceptar esa página.

**Sprint Review planificada — 23/09/2026 (simulada):** dura hasta 2 h y la facilita SM como Scrum Master. Participan César (PO), Jeremy (D7), Brian (SM) y los demás profesionales activos del sprint. César interviene como miembro del Scrum Team durante la revisión prevista; Jeremy explica la solución técnica y Brian facilita el evento y registra acuerdos. Los [roles](#roles-de-la-simulación) y su disponibilidad pertenecen al escenario, sin acreditar reuniones reales. La participación de César se coordina conforme al [Plan de Comunicaciones](#interesados-y-comunicaciones-académicas). Se revisarían Landing, inicio de sesión, registro, recuperación, Mi cuenta y Catálogos (H01–H04, H08 y H11; 28 puntos) frente al Sprint Goal, los criterios de aceptación y la DoD. La [acta de Semana 9](#acta-de-sprint-review-del-sprint-1) representa ese cierre y sus observaciones como supuestos académicos; no acredita una reunión ni pruebas reales.

#### Sprint 2: clientes, cobros y documentos completos

**Semanas simuladas 3–4; revisión de referencia 07/10/2026.**

**Objetivo:** Completar Clientes y Cobros y documentos, con todas sus subdivisiones, permisos y archivos.

**Incremento previsto:** César gestiona particulares, empresas, sedes, cuentas e información anterior; verifica dinero y administra recibos, facturas externas y entregas. La carga histórica conserva su excepción de datos incompletos. Se utilizan registros existentes o ficticios para comprobar estos recorridos; las pantallas de atenciones nuevas llegan completas en S3.

**Sprint Backlog:** 29 tareas únicas; **262 h base y 434 h reservadas** para cubrir el caso desfavorable. **Puntos:** 42.

| Historia o trabajo común | Tareas incluidas | Base (h) | Desfavorable (h) |
| --- | --- | --- | --- |
| H09 — Gestionar clientes, ubicaciones y cuentas autorizadas | T043–T055 | 98 | 154 |
| H12 — Verificar cobros y gestionar documentos y entregas | T068–T077 | 92 | 154 |
| Componentes y tareas comunes | T026, T086, T087, T089–T091 | 72 | 126 |

**Acciones de riesgo del Sprint Backlog:** AR01–AR06, AR08, AR09, AR11 y AR12, con estado inicial **Por hacer**, conforme al [plan de Semana 8](#acciones-de-riesgo-en-los-sprint-backlogs). Detallan controles de las tareas existentes; se conservan sus responsables técnicos, estimaciones y puntos.

**Mejoras incorporadas desde la Retrospective de S1:** [AM01 — Componentes, AM02 — Decisiones y AM03 — Evidencia](#acciones-de-mejora-para-el-sprint-2), con responsables y fechas del escenario en Semana 9. Permanecen **Por hacer**; son controles dentro del trabajo y las bolsas existentes, sin nuevos ID T, puntos ni horas duplicadas.

**Aceptación:** verificar la página completa, sus componentes, pruebas, permisos, precedencia y carga profesional. Ninguna tarea propia o componente necesario queda pendiente para aceptar esa página.

**Sprint Review planificada — 07/10/2026 (simulada):** dura hasta 2 h y la facilita SM como Scrum Master. Participan César (PO), Jeremy (D7), Brian (SM) y los demás profesionales activos del sprint. César interviene como miembro del Scrum Team durante la revisión prevista; Jeremy explica la solución técnica y Brian facilita el evento y registra acuerdos. Los [roles](#roles-de-la-simulación) y su disponibilidad pertenecen al escenario, sin acreditar reuniones reales. Se revisarían Clientes y Cobros y documentos (H09 y H12 con sus ocho subdivisiones; 42 puntos), en especial los permisos por sede y que solo el dinero confirmado reduzca saldos. Todavía no se ha realizado y no tiene resultados registrados.

#### Sprint 3: agenda y atención administrativa completas

**Semanas simuladas 5–6; revisión de referencia 21/10/2026.**

**Objetivo:** Completar Calendario y el Panel de administración de César, desde contacto hasta servicio publicado.

**Incremento previsto:** Se entregan programación, cambios, bloqueos, cotización manual, aceptación, pago previo, tratamiento, recomendaciones, publicación y correcciones. El resumen administrativo se termina después de las funciones que generan sus datos. El portal posterior reutiliza estas operaciones y los mismos registros.

**Sprint Backlog:** 24 tareas únicas; **206 h base y 330 h reservadas** para cubrir el caso desfavorable. **Puntos:** 28.

| Historia o trabajo común | Tareas incluidas | Base (h) | Desfavorable (h) |
| --- | --- | --- | --- |
| H07 — Consultar pendientes y gestionar las atenciones | T027–T040 | 124 | 202 |
| H10 — Programar visitas y administrar la disponibilidad | T056–T063 | 66 | 102 |
| Componentes y tareas comunes | T084, T085 | 16 | 26 |

**Acciones de riesgo del Sprint Backlog:** AR01, AR02, AR04, AR06, AR08–AR10 y AR12, con estado inicial **Por hacer**, conforme al [plan de Semana 8](#acciones-de-riesgo-en-los-sprint-backlogs). Detallan controles de las tareas existentes; se conservan sus responsables técnicos, estimaciones y puntos.

**Aceptación:** verificar la página completa, sus componentes, pruebas, permisos, precedencia y carga profesional. Ninguna tarea propia o componente necesario queda pendiente para aceptar esa página.

**Sprint Review planificada — 21/10/2026 (simulada):** dura hasta 2 h y la facilita SM como Scrum Master. Participan César (PO), Jeremy (D7), Brian (SM) y los demás profesionales activos del sprint. César interviene como miembro del Scrum Team durante la revisión prevista; Jeremy explica la solución técnica y Brian facilita el evento y registra acuerdos. Los [roles](#roles-de-la-simulación) y su disponibilidad pertenecen al escenario, sin acreditar reuniones reales. Se revisarían Calendario y el Panel de administración (H07 con sus cuatro subdivisiones y H10; 28 puntos), desde el contacto hasta el servicio publicado, incluido el bloqueo del inicio sin pago previo confirmado. Todavía no se ha realizado y no tiene resultados registrados.

#### Sprint 4: Panel del cliente completo y respaldos

**Semanas simuladas 7–8; revisión de referencia 04/11/2026.**

**Objetivo:** Completar el Panel del cliente y los respaldos verificables, reutilizando la administración y los cálculos de cobro ya terminados.

**Incremento previsto:** El cliente consulta su resumen (incluidos importes pagados y pendientes por moneda mediante T087), solicitudes, propuestas, visitas e historial; envía solicitudes propias sin exigir WhatsApp, decide propuestas y descarga documentos de sus atenciones con T026. Conforme a la regla de menús y navegación (T092), el acceso a Pagos y documentos se habilita en S5 cuando se entrega H06. Se comprueban los cobros y documentos administrativos (T094), la continuidad sin cuenta (T098) y el respaldo completo con restauración (T102).

**Sprint Backlog:** 15 tareas únicas; **130 h base y 204 h reservadas** para cubrir el caso desfavorable. **Puntos:** 18.

| Historia o trabajo común | Tareas incluidas | Base (h) | Desfavorable (h) |
| --- | --- | --- | --- |
| H05 — Consultar mi resumen y gestionar mis atenciones | T010–T021 | 80 | 126 |
| Componentes y tareas comunes | T094, T098, T102 | 50 | 78 |

**Acciones de riesgo del Sprint Backlog:** AR01–AR12, según las dependencias de H05 y T094/T098/T102, con estado inicial **Por hacer**, conforme al [plan de Semana 8](#acciones-de-riesgo-en-los-sprint-backlogs). Detallan controles de las tareas existentes; se conservan sus responsables técnicos, estimaciones y puntos.

**Aceptación:** verificar la página completa, sus componentes, pruebas, permisos, precedencia y carga profesional. Ninguna tarea propia o componente necesario queda pendiente para aceptar esa página.

**Sprint Review planificada — 04/11/2026 (simulada):** dura hasta 2 h y la facilita SM como Scrum Master. Participan César (PO), Jeremy (D7), Brian (SM) y los demás profesionales activos del sprint. César interviene como miembro del Scrum Team durante la revisión prevista; Jeremy explica la solución técnica y Brian facilita el evento y registra acuerdos. Los [roles](#roles-de-la-simulación) y su disponibilidad pertenecen al escenario, sin acreditar reuniones reales. Se revisarían el Panel del cliente (H05 con sus cuatro subdivisiones; 18 puntos), las comprobaciones de T094 y T098 y la evidencia de respaldos de T102. Todavía no se ha realizado y no tiene resultados registrados.

#### Sprint 5: Pagos y documentos, validación integral y cierre

**Semanas simuladas 9–10; revisión de referencia 18/11/2026.**

**Objetivo:** Completar Pagos y documentos del cliente y ejecutar la validación integral, la guía definitiva y la aceptación conjunta del escenario.

**Incremento previsto:** El cliente busca y filtra sus pagos por moneda, consulta el estado y los motivos de rechazo, informa pagos realizados y adjunta comprobantes privados en Pagos y documentos (H06), habilitándose el enlace correspondiente desde el Panel del cliente. Dentro de H06, T022 (D3) y T024 (D2) se construyen en paralelo (`0–16`) contra los componentes ya terminados en S2 (T068, T070, T087 y T089) y se integran en T025 (`16–28`) antes de preparar la guía definitiva (T103, `28–44`) y finalizar la validación de uso con César (T097, `28–46`). Mientras se construye H06, T095 (`0–24`) comprueba el aislamiento sobre los módulos administrativos, descargas (T026) y vistas del panel ya terminados en S1–S4; una vez completada H06 en la hora 28, T097 (`28–46`) valida el uso integral con César e incorpora la verificación de permisos y aislamiento de Pagos y documentos. El sprint completa además la regresión de atención e interfaz (T096 y T099), la aceptación conjunta (T104) y el cierre documental (T105).

**Sprint Backlog:** 11 tareas únicas; **112 h base y 172 h reservadas** para cubrir el caso desfavorable. **Puntos:** 8.

| Historia o trabajo común | Tareas incluidas | Base (h) | Desfavorable (h) |
| --- | --- | --- | --- |
| H06 — Consultar mis pagos y documentos | T022–T025 | 34 | 54 |
| Componentes y tareas comunes | T095–T097, T099, T103–T105 | 78 | 118 |

**Acciones de riesgo del Sprint Backlog:** ejecución de controles en H06 y revisión final de AR01–AR12 y de los riesgos residuales, con estado inicial **Por hacer**, conforme al [plan de Semana 8](#acciones-de-riesgo-en-los-sprint-backlogs). Detallan controles de las tareas existentes; se conservan sus responsables técnicos, estimaciones y puntos.

**Aceptación:** verificar la página completa de H06 y su integración con el panel, contrastar los resultados de la regresión integral y la guía definitiva con todas las páginas terminadas, y corregir y volver a verificar cualquier fallo antes del cierre simulado.

**Sprint Review planificada — 18/11/2026 (simulada):** dura hasta 2 h y la facilita SM como Scrum Master. Participan César (PO), Jeremy (D7), Brian (SM) y los demás profesionales activos del sprint. César interviene como miembro del Scrum Team durante la revisión prevista; Jeremy explica la solución técnica y Brian facilita el evento y registra acuerdos. Los [roles](#roles-de-la-simulación) y su disponibilidad pertenecen al escenario, sin acreditar reuniones reales. Se revisarían Pagos y documentos (H06; 8 puntos), los resultados de la regresión integral (T095–T097 y T099), la guía de T103 y la aceptación conjunta de T104 antes del cierre de T105. Todavía no se ha realizado y no tiene resultados registrados.

### Backlog técnico de implementación

**75 tareas propias por página y 30 comunes**, definidas y estimadas una vez. Cada historia indica persona, página/reglas y autor documental; las tablas conservan resultado y dependencias. Cliente y César utilizan los mismos registros compartidos.

Las 12 historias principales organizan las funciones por objetivo y página. H05, H07, H09 y H12 se detallan en 16 subdivisiones, cada una con sus tareas y criterios. Cada sprint selecciona páginas completas; las cuatro subdivisiones de una principal se terminan juntas. T009 — Verificación de correo y T026 — Descargas se construyen como componentes comunes y se reutilizan. [Agile Alliance: historias de usuario](https://agilealliance.org/glossary/user-stories/).

#### Simbología de las historias y las tareas

| Símbolo      | Significado                                                                                        |
| ------------ | -------------------------------------------------------------------------------------------------- |
| H01–H12      | Historia principal por objetivo/página; H01 Landing y H08 Mi cuenta. H04 reúne dos páginas. |
| H05.1–H05.4, H07.1–H07.4, H09.1–H09.4, H12.1–H12.4 | Las 16 subdivisiones de las cuatro historias principales desglosadas. |
| T001–T105    | Tarea de construcción, preparación o comprobación; rangos incluyen extremos, comas separan tareas. |
| Común | Compartida, construida y contabilizada una vez; disponible antes de aceptar cada página que la utiliza. |
| Dependencias | Tareas que deben terminar antes; — sin prerrequisitos registrados.                                 |
| h            | Horas-persona: 8 h = ocho horas individuales.                                                      |
| S1–S5        | Sprints 1 a 5.                                                                                     |
| O/Base/P     | Esfuerzo favorable/central/desfavorable.                                                           |
| Bloque reservado | Posición dentro de 64 h efectivas/sprint, con duración desfavorable; no son horas del reloj. Un esfuerzo menor libera parte del bloque.                     |

Los ID ordenan el catálogo; prioridad/dependencias ordenan ejecución. T078–T081 preparan la aplicación en Sprint 1 aunque tengan número mayor. Total: **12 historias principales, 16 subdivisiones en 4 de ellas, 13 páginas y 105 tareas**.

**Responsable documental:** Brian, Jeremy o Brian y Jeremy, como autores reales del expediente. **Cliente/César:** usuarios de la aplicación. **Ejecutor del escenario:** persona identificada en [puestos](#puestos-experiencia-y-dedicación); D7 es Jeremy y SM es Brian. Ser autor de una historia no implica ejecutar todas sus tareas técnicas.

#### Dependencias de construcción y reglas de uso

Las dependencias indican qué componentes deben estar disponibles para **construir** una tarea. Las condiciones que el sistema exige al **utilizarla** siguen en Semana 3: cuenta autorizada, correo verificado, cliente y sede correctos, propuesta aceptada, pago previo, tratamiento real y documentos privados.

Formularios y consultas pueden construirse con el modelo y probarse con datos ficticios mientras otro profesional termina la pantalla que guarda esos datos. Esto no permite operar con datos inválidos, publicar sin validaciones ni aceptar una unidad sin integración y DoD. El registro rápido sigue admitiendo contacto sin ficha o lugar completos; las órdenes y los pagos no dependen de que exista una cuenta de portal.

| Trabajo reorganizado | Motivo y control conservado |
| --- | --- |
| Diseño, formularios y catálogos | Usan campos y estilos aprobados. Guardar requiere el modelo; el acceso administrativo se comprueba al operar. |
| Acceso y búsqueda por ID | Utilizan cuentas y UUID ya guardados; no necesitan terminar antes la pantalla de registro o de copiar ID. |
| Órdenes, cobros y recibos | Se construyen contra el modelo común. En ejecución se exige aceptación y dinero confirmado según cada operación; el reporte del cliente es opcional. |
| Formularios de solicitud y permisos | La persistencia y la asociación exigen correo verificado y autorizaciones. Construir el formulario no equivale a habilitar su envío. |
| Agenda, tratamiento, publicación e historial | Comparten modelos y validaciones. Publicar comprueba el trabajo real y el anticipo; las consultas solo muestran servicios publicados autorizados. |
| Railway y comprobaciones | HTTPS, correo y archivos privados están disponibles en S1; los respaldos completos se comprueban en S4. Cada página cumple su DoD al entregarse; S5 agrega regresión y aceptación global. |

**Dependencias revisadas:** T093 — Listados usa modelo, estilos y menús; T046 — Listado de clientes la reutiliza, por lo que se invierte la espera anterior. T091 — Actualización responde a cambios del modelo y no necesita esperar las pantallas que los provocan. La carga anterior de H09 utiliza su excepción histórica, no los controles de un servicio nuevo. La consulta administrativa de solicitudes/cambios usa sus registros del modelo; los formularios del cliente se integran en S4.

Los grupos de datos generales, plagas/productos, tratamiento y recomendaciones se construyen en paralelo dentro de H07; T038 — Publicación espera todos ellos y el pago previo. Recibos y XML tienen validaciones propias y no esperan la pantalla de otro tipo de documento. Los formularios de órdenes, asociación y entrega se apoyan en el modelo; al utilizarse comprueban clientes, sedes, dinero y archivos existentes. Antes de aceptar H09/H12 se integran todas esas acciones y sus permisos en S2. El resumen administrativo espera publicación, agenda, cobros y documentos; el resumen del cliente en S4 espera sus consultas de solicitudes, visitas e historial y el cálculo de pagado/pendiente (T087), mientras que en S5 se construyen en paralelo T022 (D3) y T024 (D2) contra los componentes de S2 y se integran en T025 antes de aceptar H06 y habilitar su enlace desde el panel.

#### H01: Conocer RYC y contactar desde la Landing Page

**Historia:** Persona interesada: conocer RYC y contactar por WhatsApp sin registrarme.

**Página y reglas:** [Landing Page de RYC](#landing-page-de-ryc). **Responsable documental:** Jeremy.

| ID   | Tarea                           | Resultado comprobable                                                          | Dependencias |
| ---- | ------------------------------- | ------------------------------------------------------------------------------ | ------------ |
| T001 | Construir la Landing adaptable. | Contenido aprobado, público y adaptable; WhatsApp principal y portal opcional. | T080 |
| T002 | Preparar mensaje y copia. | Formulario valida sin guardar solicitud; contacto directo y copia manual. | T083 |

**Componentes comunes:** T083 — WhatsApp. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H02: Iniciar sesión en la aplicación web

**Historia:** Cliente y César: ingresar con su cuenta y acceder a sus funciones.

**Página y reglas:** [Inicio de sesión](#inicio-de-sesión). **Responsable documental:** Jeremy.

| ID   | Tarea                    | Resultado comprobable                                                                                          | Dependencias |
| ---- | ------------------------ | -------------------------------------------------------------------------------------------------------------- | ------------ |
| T003 | Construir login. | Correo, contraseña, mostrar/ocultar y enlaces de registro/recuperación. | T082 |
| T004 | Validar acceso y sesión. | Credenciales, errores, límite de fallos, cierre e inactividad según [seguridad](#registro-e-inicio-de-sesión). | T003, T079, T081 |

**Componentes comunes:** T082 — Diseño de las páginas de acceso; T092 — Menús. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H03: Crear una cuenta de cliente

**Historia:** Persona interesada: crear cuenta para utilizar el portal opcional.

**Página y reglas:** [Crear cuenta](#crear-cuenta). **Responsable documental:** Jeremy.

| ID   | Tarea                      | Resultado comprobable                                                  | Dependencias |
| ---- | -------------------------- | ---------------------------------------------------------------------- | ------------ |
| T005 | Construir registro. | Cinco campos, etiquetas y reglas del [registro](#campos-del-registro). | T082 |
| T006 | Guardar cuenta de cliente. | Validación, UUID v4 y contraseña protegida con Argon2id. | T005, T079 |

**Componentes comunes:** T009 — Verificación de correo; T082 — Diseño de las páginas de acceso. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H04: Recuperar el acceso desde Olvidé mi contraseña

**Historia:** Cliente y César: recuperar acceso desde Olvidé mi contraseña.

**Página y reglas:** [Recuperar acceso y Cambiar contraseña](#recuperar-acceso). **Responsable documental:** Jeremy. Dos páginas: solicitar enlace y [guardar contraseña](#cambiar-contraseña-por-recuperación).

| ID   | Tarea                             | Resultado comprobable                                                 | Dependencias |
| ---- | --------------------------------- | --------------------------------------------------------------------- | ------------ |
| T007 | Solicitar enlace de recuperación. | Correo válido, respuesta genérica y envío cuando corresponde. | T079, T081, T101 |
| T008 | Guardar nueva contraseña. | Enlace válido; invalidar enlace/sesiones, confirmar y volver a login. | T007 |

**Componentes comunes:** T082 — Diseño de las páginas de acceso; T101 — Railway, HTTPS y correo. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H05: Consultar mi resumen y gestionar mis atenciones

**Historia:** Cliente: consultar resumen y gestionar solicitudes, visitas e historial en un panel.

**Página y reglas:** [Panel del cliente](#panel-del-cliente). **Responsable documental:** Jeremy.

**Subdivisiones:** [H05.1 — Solicitar consultorías con correo verificado](#h051--solicitar-consultorías-con-correo-verificado); [H05.2 — Solicitar nuevas visitas y cambios de agenda](#h052--solicitar-nuevas-visitas-y-cambios-de-agenda); [H05.3 — Consultar solicitudes y decidir propuestas](#h053--consultar-solicitudes-y-decidir-propuestas); [H05.4 — Consultar resumen e historial de atenciones](#h054--consultar-resumen-e-historial-de-atenciones).

| ID   | Tarea                               | Resultado comprobable                                                                      | Dependencias           |
| ---- | ----------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------- |
| T010 | Mostrar resumen y pestañas. | Resumen y pestañas completos en S4, con solicitudes, visitas, historial y saldos de T087; conservar filtros. Ocultar el acceso a H06 hasta su entrega; H06 integra el enlace en S5 mediante T022. | T009, T013, T018, T021, T041, T087, T089 |
| T011 | Construir solicitud de consultoría. | Formulario territorial integrado; distinguir solicitud de visita. | T088, T092 |
| T012 | Guardar solicitud de consultoría. | Solicitante/lugar autorizados; fecha preferida no reserva. | T009, T011, T089 |
| T013 | Consultar solicitudes propias. | Listado, detalle y propuesta dentro del panel, conservando contexto. | T012, T089 |
| T014 | Incluir referencia en WhatsApp. | Solicitud, consultoría o propuesta existente; abrir no duplica, cliente envía allí. | T012, T083 |
| T015 | Aceptar propuesta. | Decisión única crea orden, sin confirmar dinero; pagos dentro del detalle. | T009, T012, T084, T086 |
| T016 | Rechazar propuesta. | Confirmación cambia pendiente a No aceptada una vez. | T012, T084 |
| T017 | Solicitar nueva visita. | Ubicación activa autorizada; guardar/cancelar conserva contexto. | T048, T051 |
| T018 | Consultar próximas visitas. | Cuenta asociada: fecha/hora/lugar/estado autorizados. | T051, T059 |
| T019 | Solicitar cambio de visita. | Formulario junto a visita; conservar agenda hasta confirmación de César. | T018, T060 |
| T020 | Consultar historial. | Línea de tiempo con publicados del cliente/sedes autorizados. | T079, T089 |
| T021 | Consultar servicio. | Detalle con plagas/productos/tratamiento/recomendaciones dentro del panel. | T020, T079 |

**Componentes comunes:** T009 — Verificación de correo; T026 — Descargas de documentos; T083 — WhatsApp; T084 — Propuesta; T085 — Aceptación o rechazo del costo de consultoría; T086 — Orden; T087 — Pagado/pendiente; T088 — Territorio; T089 — Permisos; T090 — Facturación; T091 — Actualización; T092 — Menús; T093 — Listados por rol. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H06: Consultar mis pagos y documentos

**Historia:** Cliente: buscar pagos, informar dinero entregado y descargar recibos/facturas.

**Página y reglas:** [Pagos y documentos](#pagos-y-documentos). **Responsable documental:** Jeremy.

| ID   | Tarea                                   | Resultado comprobable                                                            | Dependencias           |
| ---- | --------------------------------------- | -------------------------------------------------------------------------------- | ---------------------- |
| T022 | Mostrar y filtrar pagos. | Filtros, detalle y suma por moneda según [Pagos](#pagos-y-reportes-del-cliente); al entregar H06 en S5, habilitar y comprobar «Ver mis pagos» desde H05, con sus permisos. Construcción en paralelo con T024 contra los componentes de S2. | T068, T070, T087 |
| T023 | Mostrar estado y rechazo. | Estado actualizado, motivo y opción de corregir reporte. | T068 |
| T024 | Informar pago realizado. | [Reporte](#datos-del-reporte-de-pago) con orden fija en estado Pendiente de revisión; se construye en paralelo con T022 contra T087 y T089. | T087, T089 |
| T025 | Guardar comprobante. | Archivo privado, tipo/tamaño según medio y efectivo sin archivo; integra T022 y T024 antes de aceptar H06. | T022, T024 |

**Componentes comunes:** T026 — Descargas de documentos; T086 — Orden; T087 — Pagado/pendiente; T089 — Permisos; T090 — Facturación; T091 — Actualización; T092 — Menús; T093 — Listados por rol. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H07: Consultar pendientes y gestionar las atenciones

**Historia:** César: consultar pendientes y gestionar contacto, programación, cobros y servicio desde un panel.

**Página y reglas:** [Panel de administración de César](#panel-de-administración-de-césar). **Responsable documental:** Brian.

**Subdivisiones:** [H07.1 — Registrar contactos y valorar consultorías](#h071--registrar-contactos-y-valorar-consultorías); [H07.2 — Gestionar consultorías y comprobar el anticipo](#h072--gestionar-consultorías-y-comprobar-el-anticipo); [H07.3 — Registrar el tratamiento y las recomendaciones reales](#h073--registrar-el-tratamiento-y-las-recomendaciones-reales); [H07.4 — Publicar y corregir atenciones desde el panel operativo](#h074--publicar-y-corregir-atenciones-desde-el-panel-operativo).

| ID   | Tarea                            | Resultado comprobable                                                                                       | Dependencias                 |
| ---- | -------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------- |
| T027 | Mostrar pendientes de César. | Resumen administrativo después de las funciones de atención, agenda, dinero y documentos; tarjetas, ficha y filtros con datos reales disponibles o casos ficticios. | T029, T038, T059, T068, T075, T077 |
| T028 | Registrar contacto recibido. | Guardar y abrir ficha; cliente/lugar pueden completarse después. En S3 habilita «Registrar contacto» desde Clientes con el cliente precargado. | T079, T092 |
| T029 | Listar solicitudes. | Contactos/solicitudes guardados y su ficha; en S3 integra los accesos desde Clientes por referencia. El enlace público no genera filas. | T028, T079, T089 |
| T030 | Gestionar consultoría. | Estados, decisiones y cancelación conservan seguimiento y pago previo. | T029, T031, T033, T085 |
| T031 | Registrar precio de consultoría. | San Carlos ₡0; fuera César introduce monto y moneda manualmente. La aceptación conserva cotización e instrucciones según [precio](#precio-de-la-consultoría). | T028, T045, T048 |
| T032 | Registrar decisión externa. | Aceptación/rechazo con fecha y canal. | T084, T086 |
| T033 | Verificar pago previo. | Bloquear inicio/publicación directa sin [pago requerido](#visitas-y-calendario). | T068, T087 |
| T034 | Registrar servicio. | Cliente/lugar/orden/visita y excepción histórica; las acciones de atención se integran con T033 antes de aceptar H07. | T045, T048, T079, T086 |
| T035 | Registrar plagas/productos. | Plagas, cantidades positivas, unidades y prevención; grupo integrado con los datos generales antes de publicar. | T065, T067, T079 |
| T036 | Registrar tratamiento. | Conservar descripción, método real y zona atendida. | T079, T080 |
| T037 | Registrar recomendaciones/notas. | Recomendaciones para cliente; notas internas privadas. | T079, T080 |
| T038 | Publicar atención. | Publicar solo cuando están completos tratamiento, plagas/productos, recomendaciones y pago previo; el saldo restante no bloquea. | T033–T037, T079 |
| T039 | Corregir servicio. | Conservar motivo, fecha y seguimiento. | T038 |
| T040 | Reutilizar ficha de atención. | Precargar cliente/lugar/orden y acciones; crear ubicación conserva contexto. | T028, T086 |

**Componentes comunes:** T026 — Descargas de documentos; T084 — Propuesta; T085 — Aceptación o rechazo del costo de consultoría; T086 — Orden; T087 — Pagado/pendiente; T088 — Territorio; T089 — Permisos; T090 — Facturación; T091 — Actualización; T092 — Menús; T093 — Listados por rol. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H08: Consultar y administrar Mi cuenta

**Historia:** Cliente y César: consultar su perfil y actualizar los datos permitidos.

**Página y reglas:** [Mi cuenta](#mi-cuenta). **Responsable documental:** Jeremy.

| ID   | Tarea              | Resultado comprobable                                 | Dependencias |
| ---- | ------------------ | ----------------------------------------------------- | ------------ |
| T041 | Mostrar/copiar ID. | Identificador visible y copia con ID copiado. | T079, T092 |
| T042 | Editar perfil. | Nombre/teléfono validados; correo/ID de solo lectura. | T041 |

**Componentes comunes:** T009 — Verificación de correo; T092 — Menús. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H09: Gestionar clientes, ubicaciones y cuentas autorizadas

**Historia:** César: conservar clientes/lugares y controlar las cuentas autorizadas para su historial.

**Página y reglas:** [Clientes](#clientes). **Responsable documental:** Brian. T050 — Buscar cuenta, T051 — Asociar, T052 — Retirar y T054 — Relacionar históricos: Brian y Jeremy.

**Subdivisiones:** [H09.1 — Registrar y mantener clientes particulares y empresas](#h091--registrar-y-mantener-clientes-particulares-y-empresas); [H09.2 — Administrar ubicaciones y frecuencias de visita](#h092--administrar-ubicaciones-y-frecuencias-de-visita); [H09.3 — Asociar y revocar cuentas con permisos por sede](#h093--asociar-y-revocar-cuentas-con-permisos-por-sede); [H09.4 — Incorporar antecedentes y clasificarlos por sede](#h094--incorporar-antecedentes-y-clasificarlos-por-sede).

| ID   | Tarea                                    | Resultado comprobable                                                          | Dependencias           |
| ---- | ---------------------------------------- | ------------------------------------------------------------------------------ | ---------------------- |
| T043 | Construir formulario particular. | Campos, obligatoriedad y límites de [Cliente particular](#cliente-particular). | T080 |
| T044 | Construir formulario empresa. | Razón social, contacto y demás [campos empresariales](#empresa). | T080 |
| T045 | Guardar/editar cliente. | Particulares/empresas sin exigir cuenta. | T043, T044, T079 |
| T046 | Listar/desactivar clientes. | Conservar datos e historial. | T045, T081, T089, T092, T093 |
| T047 | Construir formulario ubicación. | Datos del lugar y cliente propietario. | T079, T092 |
| T048 | Gestionar ubicaciones. | Identificar lugar por visita y permitir desactivarlo. | T045, T047, T088 |
| T049 | Registrar frecuencia. | Opcional, entero de 1–365 días. | T048 |
| T050 | Buscar cuenta por ID. | Mostrar nombre y correo verificado. | T006, T079, T081 |
| T051 | Asociar cuenta autorizada. | Comprobación registrada y cambios de alcance con seguimiento. | T009, T050, T079, T089 |
| T052 | Retirar asociación. | Conservar cambio y revocar el acceso concedido por la asociación. | T051 |
| T053 | Registrar servicio anterior. | Conservar datos conocidos, origen histórico y desconocidos. | T045, T079, T089 |
| T054 | Relacionar historial/recibos anteriores. | Asociación posterior sin duplicados; sin sede, solo acceso principal/César. | T051, T053, T055, T073, T075 |
| T055 | Clasificar historia por sede. | Solo César/principal hasta asignar sede con seguimiento. | T048, T079, T089 |

**Componentes comunes:** T009 — Verificación de correo; T026 — Descargas de documentos; T088 — Territorio; T089 — Permisos; T092 — Menús; T093 — Listados por rol. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H10: Programar visitas y administrar la disponibilidad

**Historia:** César: organizar visitas y disponibilidad, resolviendo cambios sin conflictos.

**Página y reglas:** [Calendario](#calendario). **Responsable documental:** Brian.

| ID   | Tarea                           | Resultado comprobable                                                                                  | Dependencias           |
| ---- | ------------------------------- | ------------------------------------------------------------------------------------------------------ | ---------------------- |
| T056 | Revisar/programar nueva visita. | Trabajo nuevo con cobro: propuesta y orden aceptadas para programar; anticipo confirmado para iniciar. | T045, T048, T059, T086 |
| T057 | Resolver cambio solicitado. | Aplicada/No aplicada; agenda cambia solo al confirmar. | T060, T079 |
| T058 | Construir programación. | [Formulario](#programación-y-estado-de-una-visita) reutilizado en atención/Calendario. | T048, T092 |
| T059 | Guardar visita. | Validar fecha/duración y ausencia de solapamiento. | T058 |
| T060 | Reprogramar/cancelar visita. | Conservar programación anterior y motivo. | T059 |
| T061 | Mostrar Calendario. | Mes/Semana/Lista, zona prevista, detalle/acciones y formulario compartido. | T059, T092 |
| T062 | Sugerir próxima visita. | Frecuencia en días; César confirma, sugerencia no reserva. | T049, T079 |
| T063 | Bloquear horario. | Motivo conservado; rechazar solapamiento de visitas nuevas. | T059, T061 |

**Componentes comunes:** T086 — Orden; T087 — Pagado/pendiente; T091 — Actualización; T092 — Menús; T093 — Listados por rol. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H11: Administrar los catálogos de plagas y productos

**Historia:** César: mantener plagas/productos para seleccionarlos en cada atención.

**Página y reglas:** [Catálogos](#catálogos). **Responsable documental:** Brian.

| ID   | Tarea                           | Resultado comprobable                             | Dependencias |
| ---- | ------------------------------- | ------------------------------------------------- | ------------ |
| T064 | Construir formulario plagas. | Nombre, descripción y estado. | T080 |
| T065 | Guardar/desactivar plaga. | Conservar referencias históricas. | T064, T079 |
| T066 | Construir formulario productos. | Nombre, ingrediente, referencia, nota y estado. | T080 |
| T067 | Guardar/desactivar producto. | Conservar referencias en tratamientos anteriores. | T066, T079 |

**Componentes comunes:** T092 — Menús; T093 — Listados por rol. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### H12: Verificar cobros y gestionar documentos y entregas

**Historia:** César: comprobar cobros y conservar documentos y entregas.

**Página y reglas:** [Cobros y documentos](#cobros-y-documentos). **Responsable documental:** Brian.

**Subdivisiones:** [H12.1 — Confirmar, rechazar y corregir cobros](#h121--confirmar-rechazar-y-corregir-cobros); [H12.2 — Guardar y versionar recibos de pagos confirmados](#h122--guardar-y-versionar-recibos-de-pagos-confirmados); [H12.3 — Custodiar facturas electrónicas externas y correcciones](#h123--custodiar-facturas-electrónicas-externas-y-correcciones); [H12.4 — Registrar la entrega de documentos y recomendaciones](#h124--registrar-la-entrega-de-documentos-y-recomendaciones).

| ID   | Tarea                                 | Resultado comprobable                                                            | Dependencias     |
| ---- | ------------------------------------- | -------------------------------------------------------------------------------- | ---------------- |
| T068 | Confirmar/rechazar reporte. | Solo dinero verificado reduce saldo; rechazo motivado, sin duplicar referencias. | T079, T081, T087 |
| T069 | Registrar pago externo/efectivo. | Misma orden y comprobantes, sin duplicar reporte del portal. | T068 |
| T070 | Corregir pago/registrar exceso. | Motivo, importes y responsable; exceso sin reembolso automático. | T068 |
| T071 | Construir carga de recibo. | Pago confirmado, cliente/orden precargados, servicio opcional; admite anticipo. | T079, T081, T101 |
| T072 | Guardar archivo del recibo. | Validar tipo/tamaño, nombre generado, archivo privado. | T071 |
| T073 | Relacionar recibo. | Orden/pago/cliente en nuevos; relaciones conocidas en históricos. | T068, T072, T086 |
| T074 | Sustituir recibo conservando versión. | Motivo y archivo anterior; no aplica a factura emitida. | T073 |
| T075 | Adjuntar documento fiscal externo. | XML/PDF/respuesta/metadatos privados con validaciones propias; integra orden y facturación antes de aceptar H12, sin depender del formulario de recibos. | T079, T081, T101 |
| T076 | Conservar originales/correcciones. | Notas relacionadas y corregido enlazado a rechazado. | T075 |
| T077 | Preparar/registrar entrega. | Seleccionar archivos existentes, preparar entrega y registrar destinatario/canal/fecha; integra recibos y documentos en H12 y atención posterior, sin exigir cuenta. | T079, T081, T086, T101 |

**Componentes comunes:** T026 — Descargas de documentos; T086 — Orden; T087 — Pagado/pendiente; T089 — Permisos; T090 — Facturación; T091 — Actualización; T092 — Menús; T093 — Listados por rol. [Uso por persona](#componentes-utilizados-en-las-páginas).

#### Componentes y tareas comunes

T009, T026 y T078–T105 cubren correo, descargas, preparación, componentes reutilizados, pruebas, alojamiento y cierre. Cada tarea se construye, asigna y estima una vez. Las páginas que la necesitan indican su uso; no se reconstruye en un sprint posterior.

##### Preparación inicial de la aplicación web

**Autores documentales:** Brian y Jeremy; T081 — Cuenta administrativa, Brian. Preparar proyecto/datos/diseño/permisos; César aprueba los [datos iniciales](#tecnologías).

| ID   | Tarea                             | Resultado comprobable                                                                                                                                      | Dependencias |
| ---- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| T078 | Preparar proyecto y dependencias. | Versiones/instrucciones, entorno local y datos aprobados según [Alojamiento](#alojamiento-de-la-demostración-y-del-piloto); Railway en T101 — Publicación. | — |
| T079 | Definir modelo y cargar datos. | Cuentas, clientes/sedes, solicitudes, órdenes, servicios, pagos, archivos y entregas relacionados. | T078 |
| T080 | Definir estilos comunes. | Colores, tipografía, controles y espacios según [Diseño](#diseño-y-comportamiento-en-dispositivos). | — |
| T081 | Configurar cuenta de César. | Permiso administrativo fuera del registro público. | T079 |

##### Componentes utilizados en las páginas

**Autores documentales:** Brian y Jeremy. Jeremy: T009 — Verificación de correo, T026 — Descargas de documentos, T082 — Diseño de las páginas de acceso, T083 — WhatsApp, T085 — Aceptación o rechazo del costo de consultoría, T090 — Facturación. Brian: T084 — Propuesta, T087 — Pagado/pendiente, T093 — Listados por rol.

| Componente                      | Cliente/visitante                            | César                                 |
| ------------------------------- | -------------------------------------------- | ------------------------------------- |
| T009 — Verificación de correo | Verifica su correo y reenvía el enlace. | Comprueba el correo verificado al asociar. |
| T026 — Descargas de documentos | Recibos, facturas y originales autorizados. | Documentos de atenciones e historial. |
| T082 — Diseño de las páginas de acceso                   | Login, registro, recuperación.               | Login y recuperación.                 |
| T083 — WhatsApp                 | Contacto público o solicitud.                | Recibe; registra con T028 — Contacto. |
| T084 — Propuesta                | Consulta.                                    | Prepara.                              |
| T085 — Aceptación o rechazo del costo de consultoría | Acepta o rechaza el precio de la consultoría inicial. | Registra la respuesta recibida fuera del portal. |
| T086 — Orden                    | Consulta condiciones.                        | Administra.                           |
| T087 — Pagado/pendiente         | Consulta importes.                           | Registra/revisa/corrige.              |
| T088 — Territorio               | Indica/selecciona lugar autorizado.          | Comprueba.                            |
| T089 — Permisos                 | Sus registros/archivos.                      | Autoriza/administra.                  |
| T090 — Facturación              | Envía datos.                                 | Completa/revisa.                      |
| T091 — Actualización            | Consulta cambios autorizados.                | Confirma acciones sobre el mismo componente desde S2.                    |
| T092 — Menús                    | Portal.                                      | Administración.                       |
| T093 — Listados por rol | Sus registros en H05 — Panel y H06 — Pagos. | Listados de Administración de César. |

| ID   | Tarea                                      | Resultado comprobable                                                                                                        | Dependencias           |
| ---- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------- |
| T009 | Verificar correo. | Envío, verificación y componente de aviso/reenvío preparados en S1; el Panel del cliente los reutiliza según [verificación](#verificación-del-correo-en-el-portal). | T006 |
| T026 | Consultar y descargar recibos/facturas. | Recibo, PDF, XML y respuesta autorizados; admite orden propia sin asociación. | T079, T089 |
| T082 | Diseñar las páginas de acceso. | Diseño de login, registro y recuperación con anchos, espacios y desplazamiento previstos. | T080 |
| T083 | Preparar contacto WhatsApp. | Número aprobado/mensaje codificado abren en ambos dispositivos; usuario envía allí. | T001 |
| T084 | Guardar/mostrar propuesta. | César prepara; WhatsApp comparte y portal consulta, sin exigir cuenta. | T045, T079, T086 |
| T085 | Registrar aceptación o rechazo del costo de consultoría. | El cliente responde en el portal o César registra la respuesta externa; conservar fecha y canal. Aceptar crea la orden de consultoría con T086. | T031, T086 |
| T086 | Conservar orden aceptada. | Cliente/sede, solicitante si existe, total/moneda/condiciones; cuenta opcional. | T079 |
| T087 | Calcular pagado/pendiente. | Consultoría, anticipo y saldo según [condiciones](#consultoría-y-aceptación-del-servicio); solo dinero confirmado descuenta. | T079 |
| T088 | Construir selectores territoriales. | Catálogo y niveles dependientes compartidos entre solicitudes/ubicaciones. | T079, T092 |
| T089 | Aplicar permisos a datos/archivos. | Comprobar correo y alcance en consultas/acciones/descargas según [permisos](#empresas-sedes-y-cuentas). | T006, T079 |
| T090 | Recibir/revisar datos de factura. | César completa o revisa el receptor según [los campos de facturación](#datos-de-facturación-de-la-orden), sin alterar la ficha general. | T086, T088, T089 |
| T091 | Actualizar seguimiento relacionado. | Componente común probado en S2: una confirmación actualiza los registros y vistas relacionados. Calendario, paneles y pagos lo reutilizan al integrar sus acciones. | T079, T086, T087 |
| T092 | Construir menús adaptables. | Estructura según [Navegación](#navegación) y [Diseño](#diseño-y-comportamiento-en-dispositivos); ocultar destinos no entregados y reutilizar el componente al integrar cada página. Inicialmente César entra a Catálogos y el cliente a Mi cuenta. | T080 |
| T093 | Construir tarjetas y tablas para cliente y César. | Tarjetas en celular y tablas en computadora desde S1, con los mismos datos y acciones por rol y sin ampliar sus permisos. | T079, T080, T092 |

##### Pruebas de la aplicación web

**Autores documentales:** Brian y Jeremy. Documentar entradas, pasos y resultado esperado de los [casos](#comprobaciones-del-sistema); resultados ficticios rotulados simulados.

| ID   | Tarea                                    | Resultado comprobable                                                                                                                                               | Dependencias                                                   |
| ---- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| T094 | Comprobar cobros/documentos. | Comprobación integrada de cobros, anticipo, efectivo, recibos, documentos y correcciones en S4; el reporte y comprobante del portal (T024–T025) se comprueban en S5. | T026, T033, T069, T070, T075, T076 |
| T095 | Comprobar aislamiento. | Aislamiento entre dos clientes y sedes en servicios, visitas, cobros administrativos y descargas XML/PDF ya entregados en S1–S4 (`0–24`); orden propia no abre historial ajeno. | T018, T021, T026, T055 |
| T096 | Comprobar atención completa. | Contacto sin cuenta, consulta gratis/cobrada, decisiones, anticipo, servicio, saldo, entrega e historial opcional. | T015, T026, T032, T038, T056, T094, T098 |
| T097 | Validar uso con César. | César en Administración y equipo en Portal (`28–46`, tras H06): paneles y páginas completos en celular/computadora, pestañas, filtros, comprobantes, permisos/aislamiento de Pagos y documentos y guardar/cancelar; dificultades/correcciones registradas. | T010, T014, T022, T023, T025, T027, T042, T077, T091, T093, T094, T099 |
| T098 | Comprobar continuidad sin cuenta/portal. | Comprobar juntos en S4 el recorrido sin cuenta y la asociación posterior: un historial, archivos y dinero sin duplicados. | T002, T014, T021, T026, T028, T032, T051, T054, T069, T077 |
| T099 | Comprobar interfaz integrada. | S5: regresión de acceso, menús, paneles y calendario en celular/computadora, teclado, foco, etiquetas y áreas táctiles; cada página ya fue comprobada al entregarse. | T008, T010, T018, T029, T061, T082, T092 |

##### Entorno de entrega y respaldos

**Autores documentales:** Brian y Jeremy; T101 — Publicación, Brian. Entorno común para toda la aplicación.

| ID   | Tarea                           | Resultado comprobable                                                                                                                                                 | Dependencias                            |
| ---- | ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------- |
| T100 | Preparar datos ficticios. | Conjunto ficticio completo conforme al modelo, preparado en S1; se reutiliza al probar cada página, sin datos reales de clientes. | T079 |
| T101 | Publicar/configurar Railway. | Railway con HTTPS, SMTP y archivos privados disponible en S1; despliegue y comprobación de cada página en su sprint, con persistencia privada. | T078 |
| T102 | Configurar/comprobar respaldos. | Copias, conservación fiscal y restauración consultable según [Respaldo](#respaldo-y-entrega). | T101 |

##### Guía, aceptación y cierre

**Autores documentales:** Brian y Jeremy.

| ID   | Tarea                      | Resultado comprobable                                                                                                           | Dependencias          |
| ---- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | --------------------- |
| T103 | Preparar guía para César. | Guía definitiva en S5 después de completar H06 y con todas las páginas y respaldos disponibles; revisar su concordancia durante la aceptación conjunta. | T010, T022, T023, T025, T027, T042, T061, T077, T101, T102 |
| T104 | Preparar la aceptación con César. | Jeremy (D7) reúne el alcance y la evidencia técnica de QA1/QA2 y prepara la revisión de las 12 historias principales, sus 16 subdivisiones y las tareas comunes tras T001–T103. César (PO) representa la decisión de aceptación según [criterios](#criterios-de-terminación-y-aceptación); Brian (SM) facilita el evento sin ejecutar pruebas. La preparación no equivale a una aprobación real. | T001–T103 |
| T105 | Documentar cierre. | Aceptación, resultados y lecciones conservados. | T104 |

#### Reutilización y comprobación de los componentes comunes

Cada componente tiene una sola construcción y una sola estimación. T009 — Verificación de correo, T093 — Listados por rol y el entorno se completan en S1; T026 — Descargas, T091 — Actualización y los componentes de cobro y permisos quedan disponibles en S2. Las páginas posteriores reutilizan ese trabajo y comprueban su integración dentro de sus propias tareas.

T094 — Cobros/documentos y T098 — Continuidad se completan en S4; T103 — Guía, en S5. Sus alcances completos y horas no cambian. Las pruebas generales de cierre son adicionales a las pruebas y criterios ya cumplidos por cada página: no justifican aceptar antes una función incompleta.

### Historias de usuario desarrolladas — Especificación formal según plantilla

#### Introducción y metodología de desarrollo

**Proyecto:** Sistema de Gestión para RYC Control de Plagas
**Curso:** Administración de Proyectos Informáticos (ISW-912)
**Integrantes:** Brian Rodríguez Pérez y Jeremy Rodríguez Esquivel
**Universidad Técnica Nacional — Sede Regional San Carlos**
**Profesora:** Yesenia Calvo Araya\
**Profesor:** Deiver Cubero Molina

Las historias de usuario describen las funcionalidades y el comportamiento esperado del sistema desde la perspectiva de las personas que interactúan con él: César Rodríguez Corrales como administrador y operador técnico, y los clientes particulares o empresariales que contratan los servicios de control de plagas.

El **Product Backlog** contiene **12 historias principales, H01–H12**, y **16 subdivisiones dentro de H05, H07, H09 y H12**. Las historias sin subdividir y las subdivisiones suman **124 puntos de historia**; las cuatro principales desglosadas muestran únicamente el subtotal de sus partes. Se adopta la estructura establecida en la plantilla oficial de la asignatura (**UserStoryTemplate.docx**), asegurando que cada historia defina con precisión su alcance, valor y condiciones de aceptación:

- **Título e identificador:** H01–H12 para historias principales; H05.1–H05.4, H07.1–H07.4, H09.1–H09.4 y H12.1–H12.4 para sus subdivisiones, vinculadas con el backlog técnico y los Sprint Backlogs.
- **Tareas técnicas relacionadas:** Vínculo con las tareas de implementación (T001–T105) del backlog técnico.
- **Estructura canónica:** Formulación mediante la tríada **Como [rol en el sistema], quiero [capacidad funcional concreta], para [beneficio o valor obtenido]**.
- **Criterios de aceptación verificables:** Definición estructurada mediante **Dado que [contexto o precondición], cuando [evento o acción realizada], entonces [resultado observable]**, cubriendo casos de éxito, validaciones y restricciones operativas.
- **Prioridad:** Clasificación de valor de negocio (Alta o Media).
- **Estimación en puntos:** escala de Fibonacci de 1, 2, 3, 5 y 8 para historias sin subdividir y subdivisiones. Cada principal desglosada muestra la suma de sus cuatro partes, sin añadir una estimación independiente.
- **Justificación de la estimación:** Explicación concisa de los factores determinantes del esfuerzo relativo.
- **Notas adicionales:** Delimitaciones de alcance, reglas de negocio y restricciones operativas.

El catálogo se presenta por familias: H01, H02, H03, H04, H05 con H05.1–H05.4, H06, H07 con H07.1–H07.4, H08, H09 con H09.1–H09.4, H10, H11 y H12 con H12.1–H12.4. Cada subdivisión aplica los criterios de su principal que correspondan a su alcance, además de sus criterios específicos.

#### Historia H01: Conocer RYC y contactar desde la Landing Page

**Tareas técnicas relacionadas:** T001, T002, T083

**Historia de usuario**

Como persona interesada en contratar un servicio de control de plagas,
quiero consultar en la página web pública información sobre la empresa, los servicios que ofrece, las zonas de atención y las condiciones generales, así como preparar un mensaje de contacto directo por WhatsApp,
para conocer si RYC resuelve mi problema de plagas y comunicarme de forma inmediata sin necesidad de registrarme ni crear una cuenta en el sistema.

**Criterios de aceptación**

1. Dado que una persona ingresa a la Landing Page pública, cuando el contenido carga, entonces visualiza la presentación de RYC, el perfil técnico del operador, los servicios disponibles y la cobertura en toda Costa Rica y las condiciones de consultoría: gratuita en el cantón de San Carlos y cotizada con pago previo fuera de él.
2. Dado que la persona desea comunicarse directamente, cuando selecciona la opción rápida de WhatsApp, entonces se abre una conversación dirigida al número telefónico autorizado de RYC.
3. Dado que la persona utiliza el formulario de contacto, cuando completa nombre, teléfono, lugar y descripción del problema, entonces el sistema valida los datos y prepara un mensaje codificado con esa información estructurada.
4. Dado que falta un dato obligatorio en el formulario, cuando la persona intenta continuar, entonces el sistema indica de forma visual cuál campo debe completar.
5. Dado que la persona abre WhatsApp o copia el mensaje, cuando regresa a la página, entonces el sistema no registra automáticamente una solicitud en la base de datos ni reserva citas de atención.
6. Dado que WhatsApp no puede abrirse en el dispositivo, cuando ocurre el fallo de protocolo, entonces la interfaz ofrece el número autorizado y el contenido del texto para copiarlos manualmente al portapapeles.

**Prioridad:** Alta.
**Estimación:** 5 puntos de historia.
**Justificación de la estimación:** Integra diseño web adaptable de acceso público, validación de formularios en el cliente, codificación URI multiplataforma y contingencias de copiado al portapapeles sin persistencia en base de datos.
**Notas adicionales:** La publicación de información comercial requiere aprobación de César; el formulario público no guarda registros huérfanos; los precios y la disponibilidad están sujetos a evaluación técnica; el acceso al portal es opcional.

#### Historia H02: Iniciar sesión en la aplicación web

**Tareas técnicas relacionadas:** T003, T004, T082, T092

**Historia de usuario**

Como usuario registrado del sistema (cliente o César),
quiero iniciar sesión mediante mi correo electrónico y contraseña,
para acceder de forma segura a las funciones y datos que me corresponden según mi rol y permisos autorizados.

**Criterios de aceptación**

1. Dado que el usuario ingresa credenciales válidas, cuando el sistema las comprueba, entonces inicia su sesión y lo lleva al destino disponible para su rol: César a Catálogos hasta entregar H07 en S3; el cliente a Mi cuenta hasta entregar H05 en S4. Después utiliza el panel correspondiente, según [Navegación](#enlaces-entre-páginas-de-distintos-sprints).
2. Dado que las credenciales son incorrectas, cuando el usuario intenta ingresar, entonces el sistema rechaza el acceso con un mensaje neutro sin revelar cuál dato falló.
3. Dado que se registran múltiples intentos fallidos consecutivos, cuando se alcanza el umbral de seguridad establecido, entonces el sistema restringe temporalmente nuevos intentos.
4. Dado que el usuario permanece inactivo durante sesenta minutos, cuando vence la sesión, entonces el sistema exige autenticarse nuevamente para continuar.
5. Dado que el usuario presiona cerrar sesión, cuando ejecuta la acción, entonces el sistema invalida la sesión activa y redirige a la pantalla de acceso.

**Prioridad:** Alta.
**Estimación:** 5 puntos de historia.
**Justificación de la estimación:** Manejo de sesiones seguras, autenticación mediante huellas de contraseña (hashes) generadas con Argon2id, redirección por roles, mitigación de fuerza bruta y políticas de expiración por inactividad.
**Notas adicionales:** El registro público nunca otorga permisos administrativos; las restricciones deben comprobarse en el servidor y no limitarse a ocultar elementos visuales en el navegador.

#### Historia H03: Crear una cuenta de cliente

**Tareas técnicas relacionadas:** T005, T006, T009, T082

**Historia de usuario**

Como cliente interesado en utilizar las funciones del portal web,
quiero registrar una cuenta personal mediante mis datos básicos de contacto y credenciales,
para ingresar a la plataforma y dar seguimiento digital a mis solicitudes, visitas y documentos autorizados.

**Criterios de aceptación**

1. Dado que una persona ingresa a la opción de crear cuenta, cuando completa nombre, correo electrónico, teléfono opcional, contraseña y confirmación, entonces el sistema registra la cuenta con rol de cliente.
2. Dado que el correo electrónico ya pertenece a una cuenta registrada, cuando se intenta registrarlo nuevamente, entonces el sistema impide el duplicado y muestra una advertencia adecuada.
3. Dado que la contraseña no cumple las condiciones de seguridad o no coincide con su confirmación, cuando se intenta guardar, entonces el sistema solicita corregirla detallando los requisitos pendientes.
4. Dado que el registro se completa exitosamente, cuando se almacena la cuenta, entonces asigna un ID único, muestra el aviso de verificación y abre Mi cuenta hasta entregar H05; desde S4 abre el Panel del cliente.

**Prioridad:** Alta.
**Estimación:** 5 puntos de historia.
**Justificación de la estimación:** Validación de datos personales, control de unicidad de correos, hashing de contraseñas con Argon2id y asignación de identificadores únicos para procesos de vinculación.
**Notas adicionales:** Crear una cuenta no genera automáticamente una ficha comercial de cliente ni da acceso a servicios anteriores; la asociación con el historial requiere verificación y autorización de César.

#### Historia H04: Recuperar el acceso desde Olvidé mi contraseña

**Tareas técnicas relacionadas:** T007, T008, T082, T101

**Historia de usuario**

Como usuario registrado del sistema que olvidó su contraseña,
quiero solicitar un enlace seguro de recuperación a mi correo electrónico,
para establecer una nueva contraseña y restablecer el acceso a mi cuenta.

**Criterios de aceptación**

1. Dado que el usuario solicita recuperación de contraseña, cuando ingresa su correo, entonces el sistema muestra una confirmación general sin revelar si la cuenta existe en la base de datos.
2. Dado que el correo corresponde a una cuenta activa, cuando se procesa la solicitud, entonces se envía un enlace de recuperación con un token de un solo uso vigente por treinta minutos.
3. Dado que el usuario accede mediante un enlace válido y vigente, cuando introduce y confirma su nueva contraseña, entonces el sistema actualiza la clave y anula el token utilizado.
4. Dado que el enlace expiró o ya fue utilizado previamente, cuando se intenta usar, entonces el sistema rechaza la operación e invita a solicitar uno nuevo.

**Prioridad:** Alta.
**Estimación:** 5 puntos de historia.
**Justificación de la estimación:** Generación y validación de tokens criptográficos de un solo uso con expiración temporal, plantillas de correo transaccional y prevención de enumeración de usuarios.
**Notas adicionales:** Los enlaces tienen vigencia estricta de 30 minutos y quedan inutilizados tras su primer uso exitoso; el cambio de contraseña invalida sesiones anteriores.

#### Historia H05: Consultar mi resumen y gestionar mis atenciones

**Tareas técnicas relacionadas:** T009, T010, T011, T012, T013, T014, T015, T016, T017, T018, T019, T020, T021, T026, T083, T084, T085, T086, T087, T088, T089, T090, T091, T092, T093

**Historia de usuario**

Como cliente registrado,
quiero verificar mi correo, solicitar consultorías y nuevas visitas, evaluar propuestas de trabajo, consultar citas programadas con opción de solicitar cambios y revisar el historial de tratamientos de mis ubicaciones autorizadas,
para coordinar de forma integral la atención de plagas en mis inmuebles y contar con trazabilidad técnica de los servicios recibidos.

**Criterios de aceptación**

1. Dado que el cliente accede mediante el enlace recibido en su correo electrónico, cuando el sistema valida el token de confirmación, entonces marca el correo como verificado y habilita las acciones protegidas del portal.
2. Dado que el cliente tiene su correo verificado, cuando completa el formulario de consultoría (ubicación territorial, problema y teléfono), entonces la solicitud se registra con estado Recibida y genera una referencia única.
3. Dado que la consultoría solicitada corresponde a una ubicación fuera de San Carlos, cuando se revisan las condiciones, entonces el sistema notifica que el servicio queda sujeto a cotización previa y pago confirmado antes de realizar la visita.
4. Dado que el cliente solicita una nueva visita técnica, cuando selecciona una de sus ubicaciones activas autorizadas e ingresa el motivo, entonces el sistema registra la solicitud con estado Recibida conservando la fecha preferida sin bloquear la agenda.
5. Dado que existe una propuesta de trabajo pendiente, cuando el cliente abre su detalle, entonces visualiza descripción, total, moneda, anticipo del 50 % y saldo del 50 %, pudiendo aceptar o rechazar el trabajo de forma definitiva.
6. Dado que el cliente acepta formalmente la propuesta, cuando se procesa la decisión, entonces se genera la orden de trabajo correspondiente sin acreditar dinero automáticamente.
7. Dado que el cliente tiene visitas en estado Programada, cuando solicita reprogramación o cancelación indicando su motivo, entonces se genera una solicitud de cambio para revisión de César sin alterar la cita activa en la agenda.
8. Dado que una cuenta verificada aún no tiene historial asociado, cuando el cliente completa el formulario de consultoría cumpliendo las condiciones del territorio, entonces puede solicitar una consultoría inicial sin necesidad de que César haya asociado previamente registros a esa cuenta.
9. Dado que el cliente consulta su historial, cuando revisa los servicios finalizados y publicados que está autorizado a consultar, entonces puede visualizar fecha, plagas identificadas, tratamiento aplicado, químicos y recomendaciones de sus sedes autorizadas, sin tener acceso a las notas internas privadas de César.
10. Dado que H05 se entrega en S4 antes de H06, cuando el cliente utiliza el panel, entonces su resumen y funciones propias operan completos y «Ver mis pagos» permanece oculto. H06 habilita y comprueba ese acceso en S5, sin reabrir H05 como historia pendiente.

**Prioridad:** Media.
**Estimación total:** 18 puntos, subtotal de H05.1–H05.4. Las subdivisiones se estiman individualmente y se suman una vez.
**Justificación de la estimación:** Agrupación de gran amplitud funcional que integra verificación de correos, lógica territorial de consultorías, validación de permisos por sede para evitar acceso a registros ajenos, aceptación de condiciones con esquemas 50/50, gestión de agenda y consulta de historiales técnicos.
**Notas adicionales:** La página y todas sus subdivisiones se completan juntas en S4, mostrando el resumen de importes pagados y pendientes mediante T087 y habilitando el enlace a Pagos y documentos cuando se entrega H06 en S5; solicitar atención no reserva automáticamente citas en el calendario; aceptar una propuesta genera la orden pero el anticipo del 50 % debe confirmarse antes de iniciar el tratamiento; César decide si aprueba las reprogramaciones.

##### H05.1 — Solicitar consultorías con correo verificado

**Puntos:** 5. **Prioridad:** Media. **Entrega prevista:** S4, junto con su historia principal.

**Historia:** Como cliente, quiero verificar mi correo y enviar una consultoría con una referencia única, para solicitar atención sin tener que registrar directamente una cita.

**Tareas asociadas:** T011, T012, T014. **Dependencias clave:** T009, T083, T088, T089, T092.

**Criterios de aceptación:**

1. Dado que el cliente verifica su correo y completa los datos obligatorios, cuando envía una consultoría, entonces esta se guarda como Recibida, con referencia única, sin reservar horario.

2. Dado que la consultoría es fuera de San Carlos, cuando se consulta su detalle o se prepara el mensaje para WhatsApp, entonces se advierte la cotización y el pago previo, sin crear solicitudes duplicadas.

**Justificación de los puntos:** Combina verificación, formulario territorial y continuidad del mismo contacto sin automatizar WhatsApp.

##### H05.2 — Solicitar nuevas visitas y cambios de agenda

**Puntos:** 5. **Prioridad:** Media. **Entrega prevista:** S4, junto con su historia principal.

**Historia:** Como cliente autorizado, quiero solicitar nuevas visitas y pedir cambios sobre las programadas, para coordinar la atención sin modificar la agenda de César por mi cuenta.

**Tareas asociadas:** T017, T018, T019. **Dependencias clave:** T048, T051, T059, T060.

**Criterios de aceptación:**

1. Dado que una cuenta tiene acceso a una ubicación activa, cuando solicita una nueva visita, entonces se registra la petición sin reservar una fecha automáticamente.

2. Dado que existe una visita Programada, cuando el cliente pide cancelarla o reprogramarla, entonces se envía la solicitud de cambio y la visita original continúa hasta que César resuelva.

**Justificación de los puntos:** La autorización por ubicación y la diferencia entre solicitar y modificar la agenda añaden reglas de negocio.

##### H05.3 — Consultar solicitudes y decidir propuestas

**Puntos:** 5. **Prioridad:** Media. **Entrega prevista:** S4, junto con su historia principal.

**Historia:** Como cliente, quiero revisar mis solicitudes y aceptar o rechazar propuestas de trabajo, para conocer y decidir las condiciones antes de contratar.

**Tareas asociadas:** T013, T015, T016. **Dependencias clave:** T009, T012, T084, T086, T089.

**Criterios de aceptación:**

1. Dado que una solicitud pertenece a la cuenta autorizada, cuando el cliente la consulta, entonces ve su estado y la propuesta disponible sin acceder a datos de otros clientes.

2. Dado que existe una propuesta pendiente, cuando la acepta, entonces se crea una única orden con anticipo y saldo, sin confirmar dinero; cuando la rechaza, no se crea orden.

**Justificación de los puntos:** Requiere control del estado de la propuesta y una decisión única enlazada a órdenes y permisos.

##### H05.4 — Consultar resumen e historial de atenciones

**Puntos:** 3. **Prioridad:** Media. **Entrega prevista:** S4, junto con su historia principal.

**Historia:** Como cliente autorizado, quiero ver mi resumen y los servicios publicados de mis ubicaciones, para consultar tratamientos y recomendaciones sin solicitar otra vez la información.

**Tareas asociadas:** T010, T020, T021. **Dependencias clave:** T009, T013, T018, T041, T079, T087, T089.

**Criterios de aceptación:**

1. Dado que el cliente tiene acceso a una sede, cuando abre el historial o un servicio publicado, entonces solo aparecen atenciones autorizadas y no se muestran notas internas.

2. Dado que consulta el panel, cuando cambia entre sus secciones, entonces conserva los filtros y puede acceder al detalle del servicio publicado.

**Justificación de los puntos:** Reutiliza los registros y permisos desarrollados previamente para presentar un resumen y consulta.

#### Historia H06: Consultar mis pagos y documentos

**Tareas técnicas relacionadas:** T022, T023, T024, T025, T026, T086, T087, T089, T090, T091, T092, T093

**Historia de usuario**

Como cliente que contrató servicios de RYC,
quiero consultar el estado financiero de mis órdenes, reportar pagos realizados adjuntando comprobantes y descargar recibos o facturas disponibles,
para conocer mis saldos pendientes, acreditar transferencias y conservar el respaldo documental de mis atenciones.

**Criterios de aceptación**

1. Dado que el cliente consulta la sección de pagos de una orden autorizada, cuando carga la vista, entonces visualiza el monto pactado, el dinero efectivamente confirmado y el saldo pendiente en la única moneda de esa orden, CRC o USD.
2. Dado que el cliente reporta un pago por SINPE Móvil o transferencia bancaria, cuando usa un medio permitido para la moneda de la orden e ingresa el monto, número de referencia y adjunta comprobante (PDF, JPG, PNG hasta 5 MiB), entonces el reporte queda almacenado como Pendiente de revisión.
3. Dado que el cliente envía un reporte de pago, cuando se guarda el registro, entonces el saldo de la orden no se reduce hasta que César confirme que recibió el dinero: ingreso bancario para SINPE o transferencia y recepción física para efectivo.
4. Dado que existen recibos o facturas electrónicas autorizadas para su atención, cuando el cliente selecciona descargar, entonces obtiene los archivos disponibles (PDF, XML de factura y respuesta de Hacienda, cuando exista) mediante descarga autenticada y segura.
5. Dado que un reporte de pago fue rechazado por César, cuando el cliente consulta el detalle, entonces visualiza el motivo justificado y dispone de la opción para ingresar un nuevo reporte corregido.
6. Dado que H06 se entrega en S5, cuando el cliente selecciona «Ver mis pagos» desde H05, entonces abre Pagos y documentos con los mismos permisos de su cuenta. H06 se acepta con ese acceso integrado.

**Prioridad:** Media.
**Estimación:** 8 puntos de historia.
**Justificación de la estimación:** Manejo de información financiera con monedas segregadas (CRC y USD), carga segura de archivos con validación de tipo real y límites de tamaño, y descargas controladas mediante endpoints autenticados.
**Notas adicionales:** La página se completa en S5 (construyendo T022 y T024 en paralelo e integrándolas en T025 antes de su aceptación); reportar un pago no extingue la deuda; solo los pagos confirmados por César descuentan saldo; los documentos fiscales se generan externamente y se consultan a modo de repositorio.

#### Historia H07: Consultar pendientes y gestionar las atenciones

**Tareas técnicas relacionadas:** T026, T027, T028, T029, T030, T031, T032, T033, T034, T035, T036, T037, T038, T039, T040, T084, T085, T086, T087, T088, T089, T090, T091, T092, T093

**Historia de usuario**

Como César, administrador y responsable operativo de RYC,
quiero registrar contactos recibidos, gestionar solicitudes de consultoría según su zona geográfica, preparar propuestas y registrar decisiones, registrar en campo los datos reales de los tratamientos aplicados y publicar los servicios finalizados,
para organizar integralmente el ciclo de atención comercial y técnico de la empresa, asegurando un historial fidedigno y trazable.

**Criterios de aceptación**

1. Dado que César recibe una consulta por llamada o WhatsApp, cuando la registra con datos básicos, entonces crea una ficha de seguimiento con estado Recibida sin exigir ubicación definitiva.
2. Dado que César evalúa una consultoría en San Carlos, cuando la revisa, entonces se determina gratuita sin requerir cobro; si es fuera del cantón, introduce manualmente el precio de la cotización y permite programar la visita con pago pendiente, pero impide iniciar la atención cobrada o publicarla sin el pago previo requerido confirmado.
3. Dado que César prepara una propuesta de tratamiento, cuando ingresa el monto total, entonces el sistema calcula automáticamente el anticipo del 50 % y el saldo del 50 %.
4. Dado que el cliente aprueba la propuesta por canal externo (WhatsApp o llamada), cuando César registra la decisión, fecha y canal, entonces se genera la orden de trabajo correspondiente sin duplicar registros.
5. Dado que César finaliza un servicio en campo, cuando documenta la atención, entonces asocia cliente, ubicación, fecha real, plagas identificadas desde el catálogo (o justifica servicio preventivo), productos químicos con cantidades exactas y unidad de medida.
6. Dado que César ingresa notas de la atención, cuando las guarda, entonces el sistema separa de forma estricta las recomendaciones públicas para el cliente de las observaciones internas privadas de administración.
7. Dado que César intenta publicar un servicio de tratamiento que requería anticipo del 50 % sin que este figure como pago confirmado en la orden, cuando presiona publicar, entonces el sistema bloquea la acción hasta que se verifique el pago previo.
8. Dado que la atención se publica exitosamente, cuando existe una visita en agenda asociada, entonces su estado pasa a Realizada y se habilita la consulta en el portal del cliente.

**Prioridad:** Alta.
**Estimación total:** 20 puntos, subtotal de H07.1–H07.4. Las subdivisiones se estiman individualmente y se suman una vez.
**Justificación de la estimación:** Historia central de la administración operativa que abarca captura comercial de prospectos, validación geográfica de consultorías, cálculo de anticipos 50/50, persistencia de tratamientos químicos en campo, verificación de pagos previos y auditoría de publicaciones.
**Notas adicionales:** La página y todas sus subdivisiones se completan juntas en S3; el software no prescribe dosis químicas automáticas, sino que registra lo efectivamente aplicado por César; las notas privadas nunca se exponen al cliente.

##### H07.1 — Registrar contactos y valorar consultorías

**Puntos:** 5. **Prioridad:** Alta. **Entrega prevista:** S3, junto con su historia principal.

**Historia:** Como César, quiero registrar contactos recibidos y calcular las condiciones iniciales de una consultoría, para dar seguimiento a personas con o sin cuenta web.

**Tareas asociadas:** T028, T029, T031. **Dependencias clave:** T045, T048, T079, T089, T092.

**Criterios de aceptación:**

1. Dado que César recibe un mensaje o llamada, cuando registra el contacto, entonces crea una ficha Recibida sin exigir aún una ubicación definitiva.

2. Dado que revisa la zona de consultoría, cuando registra el precio, entonces conserva ₡0 dentro de San Carlos o el importe y la moneda introducidos manualmente fuera del cantón.

**Justificación de los puntos:** Abarca contacto multicanal y reglas territoriales sin duplicar el registro inicial.

##### H07.2 — Gestionar consultorías y comprobar el anticipo

**Puntos:** 5. **Prioridad:** Alta. **Entrega prevista:** S3, junto con su historia principal.

**Historia:** Como César, quiero actualizar consultorías y verificar el pago requerido antes de iniciar una atención, para cumplir las condiciones aceptadas por el cliente.

**Tareas asociadas:** T030, T033, T040. **Dependencias clave:** T028, T029, T031, T068, T085, T086, T087.

**Criterios de aceptación:**

1. Dado que existe una consultoría, cuando César actualiza su estado o recupera la ficha, entonces se conservan solicitud, cliente y ubicación sin duplicarlos.

2. Dado que el servicio exige pago previo, cuando se intenta iniciar o publicar sin el importe confirmado, entonces el sistema bloquea la operación y muestra lo pendiente.

**Justificación de los puntos:** Integra estados, reglas de anticipo y acceso a la misma ficha de atención.

##### H07.3 — Registrar el tratamiento y las recomendaciones reales

**Puntos:** 5. **Prioridad:** Alta. **Entrega prevista:** S3, junto con su historia principal.

**Historia:** Como César, quiero documentar el servicio realizado con plagas, productos, cantidades y recomendaciones, para conservar evidencia técnica fiel de cada tratamiento.

**Tareas asociadas:** T034, T035, T036, T037. **Dependencias clave:** T045, T048, T065, T067, T079, T080, T086.

**Criterios de aceptación:**

1. Dado que registra una atención, cuando selecciona las plagas y productos realmente utilizados, entonces guarda cantidades positivas con unidades válidas o justifica el servicio preventivo.

2. Dado que añade recomendaciones y observaciones, cuando guarda el registro, entonces las notas internas quedan separadas de la información visible al cliente.

**Justificación de los puntos:** Manejo de datos técnicos, validaciones y separación entre recomendaciones y notas privadas.

##### H07.4 — Publicar y corregir atenciones desde el panel operativo

**Puntos:** 5. **Prioridad:** Alta. **Entrega prevista:** S3, junto con su historia principal.

**Historia:** Como César, quiero gestionar decisiones externas y publicar o corregir servicios desde mi panel, para mantener visible el estado real de las atenciones.

**Tareas asociadas:** T027, T032, T038, T039. **Dependencias clave:** T029, T033, T034, T035, T036, T037, T059, T068, T075, T077, T079, T084, T086.

**Criterios de aceptación:**

1. Dado que el cliente decide por un canal externo, cuando César registra la decisión, entonces se conserva fecha y canal y no se duplica la orden.

2. Dado que la atención cumple los controles previos y contiene datos del servicio, cuando César la publica, entonces queda disponible para el cliente autorizado; si la corrige, conserva el motivo y el seguimiento.

**Justificación de los puntos:** Integra panel, decisiones, publicación y correcciones con varias dependencias administrativas.

#### Historia H08: Consultar y administrar Mi cuenta

**Tareas técnicas relacionadas:** T009, T041, T042, T092

**Historia de usuario**

Como usuario autenticado del sistema (César o cliente),
quiero consultar mis datos personales, actualizar teléfono o nombre permitido y copiar mi ID de cuenta al portapapeles,
para mantener mis datos de contacto correctos y disponer de mi identificador para los procesos de vinculación autorizada.

**Criterios de aceptación**

1. Dado que el usuario ingresa a Mi cuenta, cuando carga la página, entonces visualiza su nombre completo, correo electrónico, teléfono y su identificador alfanumérico único (ID de cuenta).
2. Dado que el usuario modifica su nombre o número de teléfono con valores válidos, cuando guarda los cambios, entonces el perfil se actualiza en el sistema.
3. Dado que el usuario visualiza su correo electrónico y su ID de cuenta, cuando interactúa con el formulario, entonces ambos campos permanecen bloqueados en modo de solo lectura.
4. Dado que presiona el botón copiar ID, cuando ejecuta la acción, entonces el identificador se copia al portapapeles y se muestra una confirmación visual inmediata.

**Prioridad:** Alta.
**Estimación:** 3 puntos de historia.
**Justificación de la estimación:** Operaciones atómicas de consulta y actualización sobre el registro del usuario en sesión, protección de campos inmutables y funcionalidad de portapapeles.
**Notas adicionales:** La interfaz es compartida entre clientes y administración; el ID de cuenta es una clave pública de búsqueda pero no concede acceso por sí solo al historial si César no autoriza la asociación.

#### Historia H09: Gestionar clientes, ubicaciones y cuentas autorizadas

**Tareas técnicas relacionadas:** T009, T026, T043, T044, T045, T046, T047, T048, T049, T050, T051, T052, T053, T054, T055, T088, T089, T092, T093

**Historia de usuario**

Como César, propietario y administrador de RYC Control de Plagas,
quiero registrar y actualizar clientes particulares y empresas con sus diferentes sedes físicas y frecuencias de atención, asociar cuentas del portal con permisos por empresa o sede específica, e incorporar antecedentes de servicios históricos,
para estructurar la base maestra de clientes, controlar quién accede digitalmente a cada inmueble y preservar el historial técnico acumulado de la empresa.

**Criterios de aceptación**

1. Dado que César registra un cliente particular, cuando completa nombre y teléfono obligatorios, entonces se guarda con estado Activo sin exigir correo electrónico ni cuenta web.
2. Dado que registra una empresa, cuando ingresa razón social, nombre de contacto y teléfono, entonces se crea la ficha comercial pudiendo registrar el nombre comercial por separado.
3. Dado que un cliente particular o empresa posee inmuebles, cuando César agrega ubicaciones indicando provincia, cantón, distrito y señas obligatorias, pudiendo registrar una frecuencia sugerida de atención en días como dato opcional, entonces quedan vinculadas unívocamente a su ficha.
4. Dado que César desactiva un cliente o ubicación, cuando confirma la acción, entonces se bloquea su selección para nuevas atenciones pero se conserva íntegro su historial técnico anterior.
5. Dado que un cliente particular o representante de empresa comunica su ID de cuenta, cuando César verifica su identidad por medio confiable, entonces puede asociarlo al cliente particular o a una empresa con acceso a todas las sedes o restringido a una sede física específica.
6. Dado que un usuario con permiso de sede específica inicia sesión en el portal, cuando consulta atenciones o solicita visitas, entonces el sistema restringe su acceso estrictamente a dicha sede autorizada.
7. Dado que César incorpora datos de servicios anteriores al sistema, cuando los registra con la información real disponible, entonces el sistema los rotula como Registro histórico sin inventar datos desconocidos ni facturas ficticias.
8. Dado que César retira una asociación previamente otorgada a un cliente particular o empresa, cuando confirma la desvinculación, entonces el sistema conserva el registro del cambio y revoca de inmediato el acceso que dicha cuenta tenía sobre el cliente o sus sedes.

**Prioridad:** Alta.
**Estimación total:** 21 puntos, subtotal de H09.1–H09.4. Las subdivisiones se estiman individualmente y se suman una vez.
**Justificación de la estimación:** Modela la estructura relacional central del negocio (particulares, empresas, sedes múltiples), permisos por rol, cliente y sede, seguimiento de asociaciones y reglas para incorporar información anterior.
**Notas adicionales:** La página y todas sus subdivisiones se completan juntas en S2; los accesos al panel de atenciones y al registro de contactos se integran con H07 en S3 según [Navegación](#enlaces-entre-páginas-de-distintos-sprints). Una empresa puede tener múltiples sedes independientes; el historial pertenece a la sede y al cliente, no a la cuenta que lo consulta.

##### H09.1 — Registrar y mantener clientes particulares y empresas

**Puntos:** 5. **Prioridad:** Alta. **Entrega prevista:** S2, junto con su historia principal.

**Historia:** Como César, quiero crear, editar y desactivar fichas de clientes particulares y empresas, para mantener sus datos comerciales sin exigirles una cuenta.

**Tareas asociadas:** T043, T044, T045, T046. **Dependencias clave:** T079, T080, T081, T089, T092, T093.

**Criterios de aceptación:**

1. Dado que completa los datos obligatorios del tipo de cliente, cuando guarda la ficha, entonces se registra como Activa aunque no exista correo o usuario web.

2. Dado que desactiva un cliente, cuando confirma la acción, entonces no se utiliza para nuevas atenciones y se preserva su historial.

**Justificación de los puntos:** Diferentes tipos de cliente, validaciones y conservación de registros históricos.

##### H09.2 — Administrar ubicaciones y frecuencias de visita

**Puntos:** 3. **Prioridad:** Alta. **Entrega prevista:** S2, junto con su historia principal.

**Historia:** Como César, quiero registrar las ubicaciones y frecuencias de visita de cada cliente, para programar trabajos en el inmueble correcto.

**Tareas asociadas:** T047, T048, T049. **Dependencias clave:** T045, T079, T088, T092.

**Criterios de aceptación:**

1. Dado que existe un cliente, cuando César crea una ubicación con su territorio y dirección, entonces queda vinculada a esa ficha y no a otra.

2. Dado que registra una frecuencia o desactiva la ubicación, cuando guarda el cambio, entonces la frecuencia solo sugiere una visita y la sede inactiva conserva su historial.

**Justificación de los puntos:** Formulario y mantenimiento acotados que reutilizan cliente y selector territorial.

##### H09.3 — Asociar y revocar cuentas con permisos por sede

**Puntos:** 8. **Prioridad:** Alta. **Entrega prevista:** S2, junto con su historia principal.

**Historia:** Como César, quiero asociar o retirar cuentas del portal verificando identidad y alcance por sede, para proteger el historial privado de cada cliente.

**Tareas asociadas:** T050, T051, T052. **Dependencias clave:** T006, T009, T079, T081, T089.

**Criterios de aceptación:**

1. Dado que recibe un ID de cuenta, cuando comprueba la autorización y asocia una empresa o sede, entonces el usuario solo puede consultar los registros del alcance aprobado.

2. Dado que César retira una asociación, cuando confirma la operación, entonces se revoca ese permiso, se guarda el cambio y no se otorga acceso por conocer únicamente el ID.

**Justificación de los puntos:** Alta incertidumbre y riesgo de seguridad en la autorización por cliente, empresa y sede.

##### H09.4 — Incorporar antecedentes y clasificarlos por sede

**Puntos:** 5. **Prioridad:** Alta. **Entrega prevista:** S2, junto con su historia principal.

**Historia:** Como César, quiero ingresar servicios anteriores y relacionarlos con sus ubicaciones cuando se conozcan, para conservar un historial real sin inventar datos.

**Tareas asociadas:** T053, T054, T055. **Dependencias clave:** T045, T048, T051, T073, T075, T079, T089.

**Criterios de aceptación:**

1. Dado que importa una atención anterior, cuando falta su fecha o ubicación, entonces el sistema conserva el dato como desconocido sin fabricar fechas ni documentos.

2. Dado que un servicio o documento antiguo identifica a la empresa pero no la sede atendida, cuando se consulta, entonces solo César y la cuenta principal de esa empresa pueden verlo. Las cuentas de sede no lo ven hasta que César lo clasifique; después, solo lo consulta la cuenta de la sede correspondiente, además de César y la cuenta principal.

**Justificación de los puntos:** Información incompleta, vínculos con recibos y control de exposición por sede.

#### Historia H10: Programar visitas y administrar la disponibilidad

**Tareas técnicas relacionadas:** T056, T057, T058, T059, T060, T061, T062, T063, T086, T087, T091, T092, T093

**Historia de usuario**

Como César, encargado de realizar las visitas en campo,
quiero agendar citas para mis clientes, reprogramar y cancelar visitas justificadas, reservar bloqueos de tiempo no laboral y consultar mi calendario en vistas de mes, semana y lista,
para organizar eficientemente mis jornadas de trabajo, evitar colisiones de horario y planificar traslados entre cantones.

**Criterios de aceptación**

1. Dado que César programa una visita para un cliente y ubicación activos, cuando define tipo, fecha, hora y duración (de 15 a 480 minutos), entonces se registra con estado Programada siempre que no colisione con otra cita o bloqueo de agenda activo.
2. Dado que una visita o bloqueo coincide total o parcialmente con el intervalo propuesto, cuando se intenta agendar o reprogramar, entonces el sistema detecta la superposición temporal y rechaza la inserción.
3. Dado que César necesita apartar tiempo para traslados intercantonales o asuntos personales, cuando registra un bloqueo de disponibilidad con su motivo, entonces ese periodo queda reservado como no disponible.
4. Dado que una visita requiere cambio de fecha u hora (por decisión de César o atendiendo una solicitud del cliente), cuando César confirma la reprogramación válida con su motivo, entonces el sistema actualiza la agenda y conserva el registro del horario previo.
5. Dado que una visita debe anularse definitivamente, cuando César ingresa el motivo de cancelación, entonces el estado pasa a Cancelada y se libera el espacio en el calendario.
6. Dado que un servicio finalizado en una ubicación tiene configurada una frecuencia preventiva en días, cuando se publica, entonces el sistema genera una sugerencia de próxima visita que requiere confirmación explícita de César antes de agendarse.
7. Dado que César accede a la interfaz del calendario de trabajo, cuando alterna entre las vistas de Mes, Semana y Lista, entonces el sistema presenta las visitas programadas y bloqueos temporales correspondientes al intervalo seleccionado sin perder el contexto operativo.

**Prioridad:** Alta.
**Estimación:** 8 puntos de historia.
**Justificación de la estimación:** Algoritmo de detección de solapamientos temporales en huso horario de Costa Rica (America/Costa_Rica), control de colisiones con bloqueos personales, vistas interactivas de agenda y sugerencias automáticas de seguimiento.
**Notas adicionales:** La página se completa en S3; los únicos estados válidos son Programada, En curso, Realizada y Cancelada; reprogramar es una acción de modificación sobre una visita programada y no un estado nuevo.

#### Historia H11: Administrar los catálogos de plagas y productos

**Tareas técnicas relacionadas:** T064, T065, T066, T067, T092, T093

**Historia de usuario**

Como César, responsable técnico de los tratamientos,
quiero gestionar los catálogos de plagas atendidas y productos plaguicidas utilizados en los tratamientos,
para estandarizar la captura técnica de datos y seleccionar con exactitud las plagas detectadas y químicos aplicados en cada servicio.

**Criterios de aceptación**

1. Dado que César registra una plaga, cuando ingresa su nombre común o científico obligatorio y notas complementarias, entonces se añade al catálogo activo.
2. Dado que César registra un producto, cuando ingresa su nombre comercial obligatorio, pudiendo registrar el ingrediente activo, referencia y notas de manipulación como campos opcionales, entonces queda registrado en el catálogo de productos sin incorporar control de inventarios ni prescripción de dosis.
3. Dado que una plaga o químico deja de utilizarse, cuando César lo desactiva en el catálogo, entonces desaparece de las opciones seleccionables en nuevos servicios.
4. Dado que un elemento desactivado fue utilizado en atenciones anteriores, cuando se consultan servicios históricos, entonces el registro técnico conserva intactos el nombre y los datos originales del tratamiento.

**Prioridad:** Alta.
**Estimación:** 5 puntos de historia.
**Justificación de la estimación:** Mantenimiento de catálogos maestros con validación de nombres, bajas lógicas y aseguramiento de integridad referencial sobre tratamientos pasados.
**Notas adicionales:** La página se completa en S1; el catálogo es estrictamente descriptivo e identificatorio; no prescribe dosis automáticas; todo químico utilizado históricamente permanece visible en los expedientes archivados.

#### Historia H12: Verificar cobros y gestionar documentos y entregas

**Tareas técnicas relacionadas:** T026, T068, T069, T070, T071, T072, T073, T074, T075, T076, T077, T086, T087, T089, T090, T091, T092, T093

**Historia de usuario**

Como César, responsable de la administración de cobros de RYC,
quiero verificar los reportes de pago informados para confirmarlos o rechazarlos, asentar cobros directos en efectivo, adjuntar recibos, custodiar facturas electrónicas externas (XML y PDF) y registrar formalmente la entrega de documentos al cliente,
para asegurar que solo el dinero comprobado reduzca la deuda de las órdenes, mantener organizados los expedientes tributarios y conservar evidencia de las entregas realizadas.

**Criterios de aceptación**

1. Dado que existe un reporte de SINPE o transferencia con comprobante adjunto, cuando César comprueba el ingreso real en la cuenta bancaria de RYC y confirma el movimiento, entonces el estado pasa a Confirmado y se descuenta el importe del saldo de la orden.
2. Dado que un reporte de SINPE o transferencia no coincide con los movimientos bancarios o su comprobante es ilegible, cuando César lo rechaza con un motivo, entonces el saldo permanece intacto y se conserva el registro del rechazo.
3. Dado que César recibe un cobro en efectivo en campo, cuando comprueba que recibió físicamente el dinero y lo registra en la orden, entonces el pago queda Confirmado y reduce el saldo, sin exigir referencia ni comprobante bancario o cuenta en el portal.
4. Dado que se intenta confirmar un reporte cuya referencia bancaria ya fue utilizada previamente en otro pago, cuando el sistema evalúa la duplicidad, entonces bloquea la operación para evitar doble contabilización.
5. Dado que un pago está confirmado, cuando César adjunta un recibo digital (PDF, JPG, PNG hasta 5 MiB), entonces se almacena en directorio privado y queda disponible para descarga del cliente.
6. Dado que César emitió una factura en su sistema externo, cuando la adjunta a la orden correspondiente, entonces sube obligatoriamente el XML de factura y la representación gráfica en PDF; la respuesta de Hacienda se adjunta cuando esté disponible.
7. Dado que se registra una factura electrónica en una orden, cuando se actualiza la vista financiera, entonces el documento fiscal no altera por sí mismo el saldo pendiente de cobro.
8. Dado que César entrega recibos, facturas o recomendaciones al cliente por WhatsApp, correo o presencialmente, cuando registra la fecha, destinatario y canal, entonces queda asentada la evidencia formal de entrega.

**Prioridad:** Alta.
**Estimación total:** 21 puntos, subtotal de H12.1–H12.4. Las subdivisiones se estiman individualmente y se suman una vez.
**Justificación de la estimación:** Agrupación compleja de cierre administrativo que integra control transaccional de cobros bancarios, prevención de duplicados, gestión de almacenamiento binario para recibos, validación de formatos tributarios XML/PDF y auditoría de entregas.
**Notas adicionales:** La página y todas sus subdivisiones se completan juntas en S2; solo los pagos confirmados modifican saldos; el sistema no realiza conciliación bancaria automática; las facturas se emiten externamente y se custodian en el sistema; descargar un archivo no acredita entrega sin confirmación explícita de César.

##### H12.1 — Confirmar, rechazar y corregir cobros

**Puntos:** 5. **Prioridad:** Alta. **Entrega prevista:** S2, junto con su historia principal.

**Historia:** Como César, quiero revisar reportes de pago y registrar cobros recibidos directamente, para actualizar los saldos solo con dinero comprobado.

**Tareas asociadas:** T068, T069, T070. **Dependencias clave:** T079, T081, T087.

**Criterios de aceptación:**

1. Dado que se reporta un pago, cuando César lo confirma tras verificarlo, entonces reduce la deuda una sola vez y bloquea referencias duplicadas.

2. Dado que registra efectivo, rechaza un reporte o corrige un movimiento, cuando guarda la operación, entonces conserva responsable y motivo sin acreditar pagos pendientes.

**Justificación de los puntos:** Control transaccional, prevención de duplicaciones y trazabilidad del dinero confirmado.

##### H12.2 — Guardar y versionar recibos de pagos confirmados

**Puntos:** 5. **Prioridad:** Alta. **Entrega prevista:** S2, junto con su historia principal.

**Historia:** Como César, quiero adjuntar recibos y conservar sus versiones vinculadas al pago, para entregar constancias verificables de los cobros.

**Tareas asociadas:** T071, T072, T073, T074. **Dependencias clave:** T068, T079, T081, T086, T101.

**Criterios de aceptación:**

1. Dado que un pago está confirmado, cuando César carga un recibo válido, entonces se guarda en privado y queda relacionado con la orden y el cliente.

2. Dado que sustituye el archivo de un recibo, cuando registra el motivo, entonces el archivo anterior se conserva como versión y no se modifica una factura fiscal.

**Justificación de los puntos:** Archivos privados, integridad de asociaciones y conservación de versiones.

##### H12.3 — Custodiar facturas electrónicas externas y correcciones

**Puntos:** 8. **Prioridad:** Alta. **Entrega prevista:** S2, junto con su historia principal.

**Historia:** Como César, quiero adjuntar facturas externas, respuestas y documentos correctivos a cada orden, para conservar los originales tributarios de forma segura.

**Tareas asociadas:** T075, T076. **Dependencias clave:** T079, T081, T101.

**Criterios de aceptación:**

1. Dado que se incorpora una factura externa, cuando César adjunta XML y PDF válidos, entonces el documento queda vinculado a la orden correcta y no altera por sí mismo el saldo.

2. Dado que existe una respuesta o nota correctiva, cuando se adjunta, entonces conserva el original, relaciona la corrección y evita mezclar órdenes de distintos clientes.

**Justificación de los puntos:** Validación documental XML/PDF, protección de archivos y correcciones tributarias.

##### H12.4 — Registrar la entrega de documentos y recomendaciones

**Puntos:** 3. **Prioridad:** Alta. **Entrega prevista:** S2, junto con su historia principal.

**Historia:** Como César, quiero registrar a quién, cuándo y por qué canal entregué documentos o recomendaciones, para conservar seguimiento de la atención al cliente.

**Tareas asociadas:** T077. **Dependencias clave:** T079, T081, T086, T101.

**Criterios de aceptación:**

1. Dado que una orden tiene documentos o recomendaciones disponibles, cuando César confirma una entrega real, entonces guarda destinatario, fecha, canal y elementos entregados.

2. Dado que solo abre o descarga un documento, cuando no confirma la entrega, entonces no se registra una entrega ficticia.

**Justificación de los puntos:** Acción de registro acotada que reutiliza los archivos y el seguimiento de órdenes.

#### Resumen de estimaciones y prioridades del Product Backlog

El catálogo reúne 12 historias principales y 16 subdivisiones dentro de cuatro de ellas. Los subtotales siguientes incluyen sus partes; el total de 124 puntos de historia se contabiliza una sola vez. Las tareas técnicas mantienen sus asignaciones en los cinco sprints:

| Código | Título de la historia de usuario | Prioridad | Estimación (pts) | Tareas técnicas propias y componentes | Entrega completa |
| --- | --- | --- | --- | --- | --- |
| **H01** | Conocer RYC y contactar desde la Landing Page | Alta | 5 | T001, T002; componentes de su ficha | S1 |
| **H02** | Iniciar sesión en la aplicación web | Alta | 5 | T003, T004; componentes de su ficha | S1 |
| **H03** | Crear una cuenta de cliente | Alta | 5 | T005, T006; componentes de su ficha | S1 |
| **H04** | Recuperar el acceso desde Olvidé mi contraseña | Alta | 5 | T007, T008; componentes de su ficha | S1 |
| **H05** | Consultar mi resumen y gestionar mis atenciones | Media | 18 (subtotal) | T010–T021; componentes de su ficha | S4 |
| **H06** | Consultar mis pagos y documentos | Media | 8 | T022–T025; componentes de su ficha | S5 |
| **H07** | Consultar pendientes y gestionar las atenciones | Alta | 20 (subtotal) | T027–T040; componentes de su ficha | S3 |
| **H08** | Consultar y administrar Mi cuenta | Alta | 3 | T041, T042; componentes de su ficha | S1 |
| **H09** | Gestionar clientes, ubicaciones y cuentas autorizadas | Alta | 21 (subtotal) | T043–T055; componentes de su ficha | S2 |
| **H10** | Programar visitas y administrar la disponibilidad | Alta | 8 | T056–T063; componentes de su ficha | S3 |
| **H11** | Administrar los catálogos de plagas y productos | Alta | 5 | T064–T067; componentes de su ficha | S1 |
| **H12** | Verificar cobros y gestionar documentos y entregas | Alta | 21 (subtotal) | T068–T077; componentes de su ficha | S2 |
| **Total** | **12 historias principales; 16 subdivisiones en 4 de ellas** | **10 principales Alta / 2 principales Media** | **124 pts** | **75 tareas propias + 30 comunes = 105** | **5 sprints** |

---

#### Consideraciones sobre la Definition of Done y entrega progresiva

Las 12 historias principales y sus 16 subdivisiones describen el comportamiento esperado. Una principal desglosada se acepta al validar todas sus partes; las historias sin subdividir se comprueban completas. Para que una historia se considere terminada dentro del marco del proyecto, debe cumplir sus criterios de aceptación y la [Definición de Terminado (DoD)](#criterios-de-terminación-y-aceptación), que reúne los criterios comunes de calidad y la evidencia requerida para la simulación.

**Reglas de negocio:** la aceptación conserva la gratuidad de consultoría en San Carlos y el cobro previo fuera del cantón; el anticipo del 50 % antes del tratamiento; la comprobación del dinero recibido según el medio de pago; las notas internas privadas de César y una sola moneda por orden, con CRC y USD separados en los resúmenes.

**Estimaciones y presupuesto:** las horas y los costos se controlan en [Estimación y asignación de las tareas](#estimación-y-asignación-de-las-tareas) y [Presupuesto del proyecto simulado](#presupuesto-del-proyecto-simulado). Sus revisiones justificadas se registran y recalculan según el control del expediente. La DoD evalúa la calidad del trabajo y sus comprobaciones.

**Entrega por página completa:** se conservan las 24 unidades de estimación y sus criterios. Las cuatro subdivisiones de H05, H07, H09 y H12 se construyen y aceptan juntas en el sprint de su principal, con todas sus funciones propias, componentes, pruebas e integración. Los enlaces a otras historias independientes se habilitan al entregar su destino según [Navegación](#enlaces-entre-páginas-de-distintos-sprints); esta regla no permite declarar terminados formularios, cálculos o permisos pendientes. [Criterios de la DoD](#criterios-de-terminación-y-aceptación).

---

#### Conclusión

Las 12 historias principales y las 16 subdivisiones de H05, H07, H09 y H12 se relacionan con las 105 tareas técnicas, la estimación de 124 puntos de historia y los cinco sprints del escenario.

---

## Semana 6 · Estimación y planificación de entregas

> **Fecha lectiva de referencia:** miércoles 21 de octubre de 2026, correspondiente a la Semana 6.
>
> **Objetivo:** Presentar la estimación vigente de 124 puntos de historia, su relación con las 105 tareas, la capacidad profesional, el presupuesto y las entregas del escenario de cinco sprints.

### Matriz de estimación en puntos de historia

El proyecto contiene **12 historias principales**. **H05, H07, H09 y H12 se desglosan en cuatro subdivisiones cada una: 16 en total**. La estimación vigente es de **124 puntos de historia**, calculados sobre las ocho historias sin subdividir y las dieciséis subdivisiones.

#### Formalización de los puntos de historia

**Línea base vigente del expediente: 124 puntos de historia.** Se adopta esta estimación documentada para planificar la simulación de diez semanas y cinco sprints. Su uso en el expediente no queda condicionado a una validación posterior.

**Método:** estimación relativa según alcance, complejidad e incertidumbre, con **H08 — Mi cuenta (3 puntos)** como referencia y la escala de Fibonacci de **1, 2, 3, 5 y 8**. Las justificaciones de las historias y subdivisiones sustentan los valores de la matriz.

**Cómputo:** las ocho historias sin subdividir suman **44 puntos** y las dieciséis subdivisiones, **80**: **44 + 80 = 124**. H05, H07, H09 y H12 muestran subtotales de sus partes, sin puntos independientes ni doble contabilización.

**Naturaleza y control:** es una estimación académica formalizada, no un resultado de programación ejecutada ni de una sesión real de Planning Poker. Los puntos no se convierten directamente en horas-persona. Cualquier revisión posterior exige una decisión explícita, su justificación y la actualización de la matriz, los subtotales, las historias y las entregas afectadas; las horas, capacidad y costos se revisan si el cambio también afecta el trabajo técnico.

| Historia o subdivisión | Funcionalidad | Puntos | Prioridad | Tareas técnicas | Dependencias de referencia | Entrega prevista |
| --- | --- | ---: | --- | --- | --- | --- |
| H01 | Contacto público y WhatsApp | 5 | Alta | T001, T002 | T080, T083 | S1 |
| H02 | Iniciar sesión | 5 | Alta | T003, T004 | T079, T081, T082, T092 | S1 |
| H03 | Crear cuenta | 5 | Alta | T005, T006 | T009, T079, T082 | S1 |
| H04 | Recuperar acceso | 5 | Alta | T007, T008 | T079, T081, T082, T101 | S1 |
| **H05** | **Consultar mi resumen y gestionar mis atenciones — historia principal** | **18 (subtotal)** | Media | Se detalla en H05.1–H05.4 | Ver subdivisiones | S4 |
| H05.1 | Solicitar consultorías con correo verificado | 5 | Media | T011, T012, T014 | T009, T083, T088, T089, T092 | S4 |
| H05.2 | Solicitar nuevas visitas y cambios de agenda | 5 | Media | T017, T018, T019 | T048, T051, T059, T060 | S4 |
| H05.3 | Consultar solicitudes y decidir propuestas | 5 | Media | T013, T015, T016 | T009, T012, T084, T086, T089 | S4 |
| H05.4 | Consultar resumen e historial de atenciones | 3 | Media | T010, T020, T021 | T009, T013, T018, T041, T079, T087, T089 | S4 |
| H06 | Pagos y documentos del cliente | 8 | Media | T022, T023, T024, T025 | T026, T068, T070, T086, T087, T089, T090, T091, T092, T093 | S5 |
| **H07** | **Consultar pendientes y gestionar las atenciones — historia principal** | **20 (subtotal)** | Alta | Se detalla en H07.1–H07.4 | Ver subdivisiones | S3 |
| H07.1 | Registrar contactos y valorar consultorías | 5 | Alta | T028, T029, T031 | T045, T048, T079, T089, T092 | S3 |
| H07.2 | Gestionar consultorías y comprobar el anticipo | 5 | Alta | T030, T033, T040 | T028, T029, T031, T068, T085, T086, T087 | S3 |
| H07.3 | Registrar el tratamiento y las recomendaciones reales | 5 | Alta | T034, T035, T036, T037 | T045, T048, T065, T067, T079, T080, T086 | S3 |
| H07.4 | Publicar y corregir atenciones desde el panel operativo | 5 | Alta | T027, T032, T038, T039 | T029, T033, T034, T035, T036, T037, T059, T068, T075, T077, T079, T084, T086 | S3 |
| H08 | Mi cuenta (referencia) | 3 | Alta | T041, T042 | T079, T092 | S1 |
| **H09** | **Gestionar clientes, ubicaciones y cuentas autorizadas — historia principal** | **21 (subtotal)** | Alta | Se detalla en H09.1–H09.4 | Ver subdivisiones | S2 |
| H09.1 | Registrar y mantener clientes particulares y empresas | 5 | Alta | T043, T044, T045, T046 | T079, T080, T081, T089, T092, T093 | S2 |
| H09.2 | Administrar ubicaciones y frecuencias de visita | 3 | Alta | T047, T048, T049 | T045, T079, T088, T092 | S2 |
| H09.3 | Asociar y revocar cuentas con permisos por sede | 8 | Alta | T050, T051, T052 | T006, T009, T079, T081, T089 | S2 |
| H09.4 | Incorporar antecedentes y clasificarlos por sede | 5 | Alta | T053, T054, T055 | T045, T048, T051, T073, T075, T079, T089 | S2 |
| H10 | Programación y calendario | 8 | Alta | T056, T057, T058, T059, T060, T061, T062, T063 | T045, T048, T049, T079, T086, T087, T091, T092, T093 | S3 |
| H11 | Catálogos de plagas y productos | 5 | Alta | T064, T065, T066, T067 | T079, T080, T092, T093 | S1 |
| **H12** | **Verificar cobros y gestionar documentos y entregas — historia principal** | **21 (subtotal)** | Alta | Se detalla en H12.1–H12.4 | Ver subdivisiones | S2 |
| H12.1 | Confirmar, rechazar y corregir cobros | 5 | Alta | T068, T069, T070 | T079, T081, T087 | S2 |
| H12.2 | Guardar y versionar recibos de pagos confirmados | 5 | Alta | T071, T072, T073, T074 | T068, T079, T081, T086, T101 | S2 |
| H12.3 | Custodiar facturas electrónicas externas y correcciones | 8 | Alta | T075, T076 | T079, T081, T101 | S2 |
| H12.4 | Registrar la entrega de documentos y recomendaciones | 3 | Alta | T077 | T079, T081, T086, T101 | S2 |
| **Total** | **12 historias principales; 16 subdivisiones dentro de 4 de ellas** | **124** | — | **105 tareas propias y comunes** | — | **5 sprints** |

**Lectura de la matriz:** las filas principales H05, H07, H09 y H12 muestran subtotales de sus partes. Para obtener 124 se suman las ocho historias sin subdividir y las dieciséis subdivisiones; los subtotales no se añaden otra vez. Cada principal concentra todas sus tareas y las cuatro subdivisiones que le correspondan en el sprint indicado. Se acepta la página completa con sus criterios y DoD; sus componentes deben estar terminados antes o dentro de ese sprint. Las tareas comunes se utilizan como dependencias y se construyen y estiman una vez. Las dependencias completas figuran en el [backlog técnico de Semana 5](#backlog-técnico-de-implementación); horas y ejecutores, en [Estimación y asignación de las tareas](#estimación-y-asignación-de-las-tareas).

### Desglose de puntos de las historias subdivididas

| Historia principal | Subdivisiones | Puntos de sus partes |
| --- | --- | ---: |
| H05 — Consultar mi resumen y gestionar mis atenciones | H05.1, H05.2, H05.3, H05.4 | 18 |
| H07 — Consultar pendientes y gestionar las atenciones | H07.1, H07.2, H07.3, H07.4 | 20 |
| H09 — Gestionar clientes, ubicaciones y cuentas autorizadas | H09.1, H09.2, H09.3, H09.4 | 21 |
| H12 — Verificar cobros y gestionar documentos y entregas | H12.1, H12.2, H12.3, H12.4 | 21 |
| **Total de las cuatro principales desglosadas** | **16 subdivisiones** | **80** |

Las ocho historias sin subdividir suman **44 puntos** y las dieciséis subdivisiones suman **80 puntos**: **124 puntos de historia en total**. Estos valores integran la línea base académica vigente; no se asignan puntos independientes a las cuatro principales que agrupan las subdivisiones.

### Estimación y asignación de las tareas

**Horas-persona:** O = favorable, Base = esfuerzo previsto y P = desfavorable. Incluyen implementación, validaciones, pruebas, revisión y documentación. Los puestos técnicos reservan un 20% de su bolsa bruta para coordinación e interrupciones; la facilitación de Brian (SM) tiene su propia bolsa y no se cuenta como capacidad técnica. Brian y Jeremy conservan su responsabilidad como autores; no se presume una contratación real.

- **O:** Base × 0,65, redondeada hacia abajo a pares, mínimo 2 h.
- **P:** Base × 1,5; × 1,8 en las tareas de mayor riesgo, redondeada hacia arriba a pares. T101, T102, T094, T098 y T103 conservan la suma de sus actividades, dentro de un solo sprint cada una.
- **Bloque reservado:** posición dentro de 64 h efectivas por sprint, dimensionada con P. Se conserva el inicio y se usa la duración O/Base/P correspondiente; un esfuerzo menor libera parte del bloque. No son horas del reloj.
- **Asignación:** cada código identifica a una persona con un puesto. Jeremy es Developer (D7), Brian es Scrum Master (SM), QA1 y QA2 realizan las pruebas independientes, y D4 es un desarrollador con experiencia en despliegue. Cada tarea técnica tiene un único ejecutor, sprint y bloque; los componentes se contabilizan una vez. SM no ejecuta tareas técnicas T.

| ID | Historia o común | Sprint | Profesional | O (h) | Base (h) | P (h) | Bloque reservado |
| --- | --- | --- | --- | --- | --- | --- | --- |
| T001 | H01 | S1 | D7 | 6 | 12 | 18 | S1: 18–36 |
| T002 | H01 | S1 | D5 | 4 | 8 | 12 | S1: 52–64 |
| T003 | H02 | S1 | D3 | 2 | 6 | 10 | S1: 30–40 |
| T004 | H02 | S1 | D3 | 4 | 8 | 12 | S1: 52–64 |
| T005 | H03 | S1 | D1 | 4 | 8 | 12 | S1: 30–42 |
| T006 | H03 | S1 | D2 | 4 | 8 | 12 | S1: 42–54 |
| T007 | H04 | S1 | D6 | 2 | 4 | 6 | S1: 52–58 |
| T008 | H04 | S1 | D6 | 2 | 4 | 6 | S1: 58–64 |
| T009 | Común | S1 | D2 | 2 | 6 | 10 | S1: 54–64 |
| T010 | H05.4 | S4 | D6 | 2 | 6 | 10 | S4: 38–48 |
| T011 | H05.1 | S4 | D1 | 6 | 10 | 16 | S4: 0–16 |
| T012 | H05.1 | S4 | D2 | 4 | 8 | 12 | S4: 16–28 |
| T013 | H05.3 | S4 | D7 | 2 | 6 | 10 | S4: 28–38 |
| T014 | H05.1 | S4 | D6 | 2 | 4 | 6 | S4: 28–34 |
| T015 | H05.3 | S4 | D2 | 4 | 8 | 12 | S4: 28–40 |
| T016 | H05.3 | S4 | D5 | 2 | 4 | 6 | S4: 28–34 |
| T017 | H05.2 | S4 | D5 | 4 | 8 | 12 | S4: 0–12 |
| T018 | H05.2 | S4 | D7 | 2 | 6 | 10 | S4: 0–10 |
| T019 | H05.2 | S4 | D7 | 2 | 6 | 10 | S4: 10–20 |
| T020 | H05.4 | S4 | D2 | 4 | 8 | 12 | S4: 0–12 |
| T021 | H05.4 | S4 | D6 | 2 | 6 | 10 | S4: 12–22 |
| T022 | H06 | S5 | D3 | 6 | 10 | 16 | S5: 0–16 |
| T023 | H06 | S5 | D6 | 2 | 6 | 10 | S5: 0–10 |
| T024 | H06 | S5 | D2 | 6 | 10 | 16 | S5: 0–16 |
| T025 | H06 | S5 | D1 | 4 | 8 | 12 | S5: 16–28 |
| T026 | Común | S2 | D6 | 6 | 12 | 18 | S2: 36–54 |
| T027 | H07.4 | S3 | D2 | 4 | 8 | 12 | S3: 52–64 |
| T028 | H07.1 | S3 | D7 | 6 | 10 | 16 | S3: 0–16 |
| T029 | H07.1 | S3 | D3 | 4 | 8 | 12 | S3: 16–28 |
| T030 | H07.2 | S3 | D3 | 6 | 12 | 22 | S3: 42–64 |
| T031 | H07.1 | S3 | D2 | 6 | 10 | 16 | S3: 16–32 |
| T032 | H07.4 | S3 | D5 | 2 | 6 | 10 | S3: 54–64 |
| T033 | H07.2 | S3 | D5 | 6 | 10 | 18 | S3: 16–34 |
| T034 | H07.3 | S3 | D5 | 6 | 10 | 16 | S3: 0–16 |
| T035 | H07.3 | S3 | D4 | 6 | 12 | 18 | S3: 0–18 |
| T036 | H07.3 | S3 | D6 | 2 | 6 | 10 | S3: 0–10 |
| T037 | H07.3 | S3 | D4 | 2 | 4 | 6 | S3: 18–24 |
| T038 | H07.4 | S3 | D7 | 6 | 10 | 18 | S3: 34–52 |
| T039 | H07.4 | S3 | D7 | 2 | 6 | 10 | S3: 54–64 |
| T040 | H07.2 | S3 | D4 | 6 | 12 | 18 | S3: 46–64 |
| T041 | H08 | S1 | D7 | 2 | 6 | 10 | S1: 42–52 |
| T042 | H08 | S1 | D1 | 2 | 4 | 6 | S1: 58–64 |
| T043 | H09.1 | S2 | D2 | 4 | 8 | 12 | S2: 0–12 |
| T044 | H09.1 | S2 | D1 | 4 | 8 | 12 | S2: 0–12 |
| T045 | H09.1 | S2 | D5 | 6 | 12 | 18 | S2: 12–30 |
| T046 | H09.1 | S2 | D4 | 4 | 8 | 12 | S2: 44–56 |
| T047 | H09.2 | S2 | D2 | 4 | 8 | 12 | S2: 12–24 |
| T048 | H09.2 | S2 | D7 | 4 | 8 | 12 | S2: 30–42 |
| T049 | H09.2 | S2 | D3 | 2 | 4 | 6 | S2: 56–62 |
| T050 | H09.3 | S2 | D1 | 2 | 6 | 10 | S2: 12–22 |
| T051 | H09.3 | S2 | D2 | 6 | 12 | 22 | S2: 30–52 |
| T052 | H09.3 | S2 | D4 | 2 | 4 | 6 | S2: 58–64 |
| T053 | H09.4 | S2 | D5 | 4 | 8 | 12 | S2: 30–42 |
| T054 | H09.4 | S2 | D7 | 2 | 6 | 10 | S2: 54–64 |
| T055 | H09.4 | S2 | D5 | 2 | 6 | 10 | S2: 42–52 |
| T056 | H10 | S3 | D6 | 2 | 6 | 10 | S3: 54–64 |
| T057 | H10 | S3 | D6 | 2 | 6 | 10 | S3: 42–52 |
| T058 | H10 | S3 | D2 | 4 | 8 | 12 | S3: 0–12 |
| T059 | H10 | S3 | D6 | 6 | 12 | 18 | S3: 12–30 |
| T060 | H10 | S3 | D3 | 4 | 8 | 12 | S3: 30–42 |
| T061 | H10 | S3 | D1 | 8 | 14 | 22 | S3: 30–52 |
| T062 | H10 | S3 | D3 | 2 | 4 | 6 | S3: 0–6 |
| T063 | H10 | S3 | D1 | 4 | 8 | 12 | S3: 52–64 |
| T064 | H11 | S1 | D1 | 2 | 6 | 10 | S1: 18–28 |
| T065 | H11 | S1 | D6 | 2 | 6 | 10 | S1: 42–52 |
| T066 | H11 | S1 | D3 | 2 | 6 | 10 | S1: 18–28 |
| T067 | H11 | S1 | D3 | 2 | 6 | 10 | S1: 42–52 |
| T068 | H12.1 | S2 | D4 | 6 | 12 | 22 | S2: 22–44 |
| T069 | H12.1 | S2 | D1 | 2 | 6 | 10 | S2: 54–64 |
| T070 | H12.1 | S2 | D5 | 4 | 8 | 12 | S2: 52–64 |
| T071 | H12.2 | S2 | D5 | 4 | 8 | 12 | S2: 0–12 |
| T072 | H12.2 | S2 | D1 | 6 | 10 | 18 | S2: 24–42 |
| T073 | H12.2 | S2 | D1 | 2 | 6 | 10 | S2: 44–54 |
| T074 | H12.2 | S2 | D6 | 2 | 6 | 10 | S2: 54–64 |
| T075 | H12.3 | S2 | D6 | 12 | 20 | 36 | S2: 0–36 |
| T076 | H12.3 | S2 | D3 | 4 | 8 | 12 | S2: 44–56 |
| T077 | H12.4 | S2 | D7 | 4 | 8 | 12 | S2: 42–54 |
| T078 | Común | S1 | D4 | 4 | 8 | 12 | S1: 0–12 |
| T079 | Común | S1 | D6 | 10 | 16 | 30 | S1: 12–42 |
| T080 | Común | S1 | UX | 6 | 12 | 18 | S1: 0–18 |
| T081 | Común | S1 | D5 | 2 | 4 | 8 | S1: 42–50 |
| T082 | Común | S1 | D2 | 4 | 8 | 12 | S1: 18–30 |
| T083 | Común | S1 | D7 | 2 | 4 | 6 | S1: 36–42 |
| T084 | Común | S3 | D1 | 6 | 10 | 16 | S3: 0–16 |
| T085 | Común | S3 | D4 | 2 | 6 | 10 | S3: 32–42 |
| T086 | Común | S2 | D3 | 8 | 14 | 26 | S2: 0–26 |
| T087 | Común | S2 | D4 | 6 | 12 | 22 | S2: 0–22 |
| T088 | Común | S1 | D4 | 6 | 10 | 16 | S1: 48–64 |
| T089 | Común | S2 | D7 | 10 | 16 | 30 | S2: 0–30 |
| T090 | Común | S2 | D2 | 4 | 8 | 12 | S2: 52–64 |
| T091 | Común | S2 | D3 | 6 | 10 | 18 | S2: 26–44 |
| T092 | Común | S1 | D5 | 10 | 16 | 24 | S1: 18–42 |
| T093 | Común | S1 | D1 | 6 | 10 | 16 | S1: 42–58 |
| T094 | Común | S4 | QA1 | 8 | 14 | 22 | S4: 28–50 |
| T095 | Común | S5 | QA2 | 10 | 16 | 24 | S5: 0–24 |
| T096 | Común | S5 | QA1 | 10 | 16 | 24 | S5: 18–42 |
| T097 | Común | S5 | QA2 | 6 | 12 | 18 | S5: 28–46 |
| T098 | Común | S4 | QA2 | 6 | 12 | 18 | S4: 34–52 |
| T099 | Común | S5 | QA1 | 6 | 12 | 18 | S5: 0–18 |
| T100 | Común | S1 | D7 | 4 | 8 | 12 | S1: 52–64 |
| T101 | Común | S1 | D4 | 10 | 22 | 34 | S1: 12–46 |
| T102 | Común | S4 | D4 | 12 | 24 | 38 | S4: 0–38 |
| T103 | Común | S5 | D7 | 6 | 10 | 16 | S5: 28–44 |
| T104 | Común | S5 | D7 | 4 | 8 | 12 | S5: 46–58 |
| T105 | Común | S5 | QA2 | 2 | 4 | 6 | S5: 58–64 |

**Totales O/Base/P: 466 / 926 / 1.482 h.** Cada una de las 105 tareas se estima y asigna una sola vez. T009 y T026 conservan sus horas al pasar a componentes comunes.

T101 — Railway: publicación 4/8/12, correo 2/6/10 y archivos privados 4/8/12; total **10/22/34 h**, completo en S1. Las páginas siguientes se despliegan al integrarse, dentro de sus tareas.

T102 — Respaldos: diario 4/8/12, externo cifrado 2/6/10 y restauración 6/10/16; total **12/24/38 h**, completo en S4. T101 y T102 conservan **46 h base**.

### Equipo profesional y capacidad

#### Puestos, experiencia y dedicación

**Once puestos remunerados en el escenario:** Jeremy (D7), Brian (SM), D1–D6, QA1, QA2 y UX. Con César (PO, aporte de RYC sin honorarios), son doce personas. Cada una ocupa un solo puesto: Jeremy es Developer; Brian, Scrum Master; QA1 y QA2 son profesionales de pruebas. Las **2.184 h brutas remuneradas equivalen a 5,46 personas a tiempo completo durante diez semanas**. Los perfiles de experiencia son supuestos del puesto representado, no acreditan experiencia real de los estudiantes.

| Código | Puesto y experiencia supuesta | Horas brutas reservadas |
| --- | --- | --- |
| D7 | **Jeremy Rodríguez Esquivel — Developer.** Perfil senior supuesto, ≥5 años: desarrollo, arquitectura, seguridad, revisión e integración. Prepara la guía T103 y la evidencia de entrega T104. | 272 |
| D1 | Full stack intermedio, 2–4 años: Laravel, Livewire, SQL y pruebas. | 248 |
| D2 | Full stack intermedio, 2–4 años: formularios, portal y archivos privados. | 240 |
| D3 | Full stack intermedio, 2–4 años: componentes, integración y validaciones. | 256 |
| D4 | Developer senior con experiencia en infraestructura: ≥5 años en desarrollo y ≥4 en despliegue, correo, persistencia y restauración. | 292 |
| D5 | Full stack intermedio, 2–4 años: administración, agenda y pruebas. | 232 |
| D6 | Full stack senior, ≥5 años: permisos, pagos, XML e integración; refuerzo parcial para completar páginas sin repartirlas entre sprints. | 272 |
| SM | **Brian Rodríguez Pérez — Scrum Master.** Perfil supuesto, ≥3 años en facilitación Scrum: ayuda a aplicar el marco, atiende impedimentos, facilita los eventos y da seguimiento a acuerdos. No ejecuta programación ni pruebas de QA. | 160 |
| QA1 | QA intermedio, ≥3 años: pruebas de recorridos, integración y reglas comerciales; ejecuta T094, T096 y T099. | 84 |
| QA2 | QA intermedio, ≥3 años: aislamiento, archivos y recorridos integrales. | 84 |
| UX | Diseño UX/UI intermedio, ≥2 años: formularios, accesibilidad y revisión de uso. | 44 |

**César Rodríguez Corrales — PO y dueño de RYC:** define y comunica el objetivo del producto, ordena el Product Backlog y responde por su valor y las decisiones de aceptación. Su tiempo es un **aporte de RYC sin honorarios**; no ocupa otra plaza remunerada de analista. Para el ejercicio se conserva una disponibilidad supuesta de **20 h por sprint, 100 h en total**, para decisiones, refinamiento y eventos, sujeta a confirmación en una ejecución real. Se registra aparte y no se suma a la capacidad técnica contratada ni se utiliza para asignarle tareas de programación o pruebas. Jeremy y los otros ejecutores técnicos preparan la evidencia; Brian facilita su revisión para que César decida.

D7, D4 y D6 aportan experiencia senior en arquitectura, permisos, dinero y XML. Los otros desarrolladores implementan y prueban sus funciones con revisión técnica; QA1 y QA2 realizan las comprobaciones independientes asignadas. Jeremy tiene un único rol, Developer; Brian, Scrum Master. La especialidad técnica de un desarrollador no añade otro puesto ni otra bolsa. [Responsabilidades de Scrum](https://scrumguides.org/scrum-guide.html).

#### Disponibilidad y carga por sprint

Máximo **80 h brutas por persona y sprint**. En los **puestos técnicos**, el 80% es planificable y el 20% cubre coordinación, ceremonias e interrupciones. Su bolsa mínima es el máximo entre continuidad y carga P ÷ 0,8, redondeado hacia arriba a bloques de 4 h. Continuidad: D7/D4/D6, 16 h por sprint; los otros desarrolladores, 8 h y 16 h en S5; UX, 24 h en S1, 4 h en S2–S4 y 8 h en S5. QA1 y QA2 se reservan cuando tienen tareas. **SM tiene 32 h brutas por sprint, 160 h en total, dedicadas íntegramente a facilitación y seguimiento; se excluyen de la capacidad técnica y no reciben otra reserva del 20%.**

La tabla de disponibilidad conserva estas bolsas superiores al mínimo tras redistribuir H06. La diferencia es disponibilidad adicional para apoyo, continuidad y cierre, ya contratada en el escenario:

| Profesional y sprint | Mínimo según fórmula (h brutas) | Bolsa reservada (h brutas) | Diferencia incluida (h brutas) |
| --- | --- | --- | --- |
| D1 — S5 | 16 | 32 | 16 |
| D3 — S4 | 8 | 16 | 8 |
| D3 — S5 | 20 | 36 | 16 |
| D6 — S5 | 16 | 28 | 12 |

Las **52 h brutas de diferencia ya forman parte de las 2.184 h brutas remuneradas y del presupuesto**; no se agregan otra vez. D1, D3 y D6 conservan la disponibilidad adicional de continuidad y cierre. En S5, D7 reserva 36 h brutas para T103/T104 y QA1, 56 h para T096/T099; en S4, QA1 reserva 28 h para T094. La bolsa de SM es independiente de esas pruebas.

Las bolsas parciales exigen disponibilidad en los bloques asignados y no permiten tareas simultáneas. QA1 ejecuta T094 en S4 (14 h base / 22 h P), y T096/T099 en S5 (28 h base / 42 h P). Jeremy (D7) prepara T103/T104 en S5 (18 h base / 28 h P); César (PO) decide la aceptación y Brian (SM) facilita la revisión. Se conservan los bloques y las dependencias. QA2 ya tiene 48 h P en S5; sumar las 42 h P de QA1 superaría las 64 h técnicas máximas de una persona por sprint. Por eso se reserva QA1 por separado. Las 160 h de Brian cubren su función de Scrum Master, sin programación ni QA.

| Persona | S1 (h) | S2 (h) | S3 (h) | S4 (h) | S5 (h) | Total (h) |
| --- | --- | --- | --- | --- | --- | --- |
| D7 | 60 | 80 | 56 | 40 | 36 | 272 |
| D1 | 56 | 76 | 64 | 20 | 32 | 248 |
| D2 | 44 | 76 | 52 | 48 | 20 | 240 |
| D3 | 56 | 80 | 68 | 16 | 36 | 256 |
| D4 | 80 | 80 | 68 | 48 | 16 | 292 |
| D5 | 56 | 80 | 56 | 24 | 16 | 232 |
| D6 | 68 | 80 | 60 | 36 | 28 | 272 |
| SM | 32 | 32 | 32 | 32 | 32 | 160 |
| QA1 | 0 | 0 | 0 | 28 | 56 | 84 |
| QA2 | 0 | 0 | 0 | 24 | 60 | 84 |
| UX | 24 | 4 | 4 | 4 | 8 | 44 |

| Sprint | Tareas únicas | Base (h) | P reservado (h) | Disponibilidad bruta total (h) | Capacidad técnica al 80%, sin SM (h) | Libre técnico tras P (h) |
| --- | --- | --- | --- | --- | --- | --- |
| S1 | 26 | 216 | 342 | 476 | 355,2 | 13,2 |
| S2 | 29 | 262 | 434 | 588 | 444,8 | 10,8 |
| S3 | 24 | 206 | 330 | 460 | 342,4 | 12,4 |
| S4 | 15 | 130 | 204 | 320 | 230,4 | 26,4 |
| S5 | 11 | 112 | 172 | 340 | 246,4 | 74,4 |

**2.184 h brutas remuneradas = 2.024 h de puestos técnicos + 160 h de Scrum Master**. Los puestos técnicos aportan **1.619,2 h planificables** para **1.482 h P**, dejando **137,2 h técnicas de apoyo/ajustes** y **404,8 h de coordinación e interrupciones**. Las 160 h de SM cubren exclusivamente facilitación. Todas están incluidas una sola vez en el costo. Las 100 h supuestas de César (PO) permanecen como aporte del negocio, fuera de la capacidad contratada.

#### Secuencia, capacidad y sensibilidad del plazo

La secuencia comprueba las 105 tareas, sus dependencias y una actividad por persona a la vez. Las 12 historias principales se entregan completas en un sprint, con sus subdivisiones y componentes; las 24 unidades conservan sus puntos sin duplicar los subtotales. El plazo sigue siendo **10 semanas y 5 sprints**, con jornada ordinaria de 40 h semanales y 32 h planificables.

La cadena técnica sin esperas suma **116 h base y 180 h desfavorables**. Con bloques, recursos y fechas del plan, **T105 termina en la hora efectiva 320 de 320** en P, **sin margen final (0 h efectivas)**, en **318 de 320** en Base (2 h de margen) y en **316 de 320** en O (4 h de margen). Los márgenes de otras especialidades no sustituyen una dependencia ni garantizan cubrir un esfuerzo superior al supuesto.

| Riesgo | Respuesta dentro de cinco sprints | Responsable |
| --- | --- | --- |
| Esfuerzo superior al desfavorable o espera no prevista | Usar apoyo disponible y revisar secuencia, alcance o recursos mediante decisión explícita; no declarar trabajo pendiente como terminado. | D7/PO |
| Especialista ausente o bloque parcial no disponible | Confirmar disponibilidades y sustitución con la misma competencia; recalcular secuencia y costo. | SM/D7 |
| Decisión pendiente de César (PO) | D7 prepara alternativas y SM coordina la consulta; conservar el pendiente sin inventar una aprobación. | SM/D7 |
| Tarifas o infraestructura mayores | Contrastar cotizaciones y consumo; utilizar contingencia solo contra el riesgo correspondiente. | D4/PO |
| Permisos, archivos o restauración fallan | Corregir y repetir los casos antes de T104; conservar los resultados simulados identificados. | D7/QA1/QA2/D4 |

### Presupuesto del proyecto simulado

#### Tarifas profesionales y costo del equipo

**CRC, antes de impuestos.** Son bloques y tarifas académicas de servicios profesionales. **Jeremy (D7, Developer) y Brian (SM, Scrum Master) están presupuestados por un único puesto cada uno.** No se afirma contratación ni pago real. César (PO) aporta su tiempo sin honorarios. La disponibilidad recomendada cubre P desde el inicio; una relación laboral real exigiría sus cargas y provisiones.

| Persona | Horas base comparativas | Horas reservadas para P | Rango supuesto/h | Tarifa de referencia/h | Costo reservado |
| --- | --- | --- | --- | --- | --- |
| D7 | 172 | 272 | ₡10.000–₡16.000 | ₡12.000 | ₡3.264.000 |
| D1 | 164 | 248 | ₡6.000–₡10.000 | ₡8.000 | ₡1.984.000 |
| D2 | 164 | 240 | ₡6.000–₡10.000 | ₡8.000 | ₡1.920.000 |
| D3 | 164 | 256 | ₡6.000–₡10.000 | ₡8.000 | ₡2.048.000 |
| D4 | 192 | 292 | ₡10.000–₡16.000 | ₡12.000 | ₡3.504.000 |
| D5 | 160 | 232 | ₡6.000–₡10.000 | ₡8.000 | ₡1.856.000 |
| D6 | 172 | 272 | ₡10.000–₡16.000 | ₡12.000 | ₡3.264.000 |
| SM | 160 | 160 | ₡6.000–₡10.000 | ₡8.000 | ₡1.280.000 |
| QA1 | 56 | 84 | ₡6.000–₡10.000 | ₡8.000 | ₡672.000 |
| QA2 | 56 | 84 | ₡6.000–₡10.000 | ₡8.000 | ₡672.000 |
| UX | 44 | 44 | ₡6.000–₡10.000 | ₡8.000 | ₡352.000 |

**Capacidad para el esfuerzo base: ₡14.176.000. Refuerzo para P: ₡6.640.000. Equipo reservado recomendado: ₡20.816.000. Jeremy (D7): 272 h × ₡12.000 = ₡3.264.000. Brian (SM): 160 h × ₡8.000 = ₡1.280.000.** QA1 y QA2 tienen 84 h y ₡672.000 cada uno, por trabajos distintos y sin solapamientos personales. La comparación base reserva 172 h de D7, 160 h de SM y 56 h de QA1; conserva las bolsas de los demás perfiles. El aumento frente a la propuesta de rol combinado es ₡576.000 de equipo: ₡384.000 al separar Scrum Master/QA y ₡192.000 para que D7 prepare T104. No se duplican horas ni pagos por títulos.

#### Infraestructura y operación prevista

Provisión de tres meses para diez semanas/cierre, sujeta a consumo/cotizaciones. Equipos/conexión incluidos en tarifa profesional; sin licencias pagadas en caso base.

| Concepto                           | Unidad prevista | Cantidad | Costo del escenario |
| ---------------------------------- | --------------- | -------- | ------------------- |
| Alojamiento de desarrollo y piloto | ₡15.000/mes     | 3        | ₡45.000             |
| Correo transaccional               | ₡5.000/mes      | 3        | ₡15.000             |
| Copia externa de respaldos         | ₡5.000/mes      | 3        | ₡15.000             |
| Dominio por un año                 | ₡10.000/año     | 1        | ₡10.000             |

**₡85.000** total. Los ₡15.000/mes de alojamiento son una provisión académica, no una cotización. Validarla contra [Railway Pro, consumo y almacenamiento](https://railway.com/pricing), con tipo de cambio e impuestos al contratar; el mínimo del plan no garantiza el costo total.

Después: **₡25.000/mes + ₡10.000/año = ₡310.000 por doce meses**, antes de impuestos, sin soporte/mantenimiento evolutivo. No duplicar los tres meses iniciales.

#### Presupuesto total y distribución

Se propone **un presupuesto a autorizar**, con el refuerzo de capacidad identificado. La columna base permite comparar el costo de contratar solo la dedicación esperada; la recomendada financia la disponibilidad necesaria para mantener cinco sprints también con las horas desfavorables. No son dos proyectos ni dos cobros acumulables.

| Componente | Referencia base | Refuerzo para cubrir P | Recomendado |
| --- | --- | --- | --- |
| Equipo profesional | ₡14.176.000 | ₡6.640.000 | **₡20.816.000** |
| Infraestructura | ₡85.000 | ₡0 | **₡85.000** |
| Subtotal | ₡14.261.000 | ₡6.640.000 | **₡20.901.000** |
| Contingencia financiera del 15% | ₡2.139.150 | ₡996.000 | **₡3.135.150** |
| Total antes de impuestos | ₡16.400.150 | ₡7.636.000 | **₡24.036.150** |

El 20% de los puestos técnicos ya está incluido en sus bolsas; SM tiene su propia dedicación íntegra de facilitación. El refuerzo cubre la diferencia de capacidad entre Base y P. La contingencia financiera del 15% atiende variaciones de tarifas, servicios u otros costos no incluidos; no vuelve a cobrar las mismas horas desfavorables ni el mismo 20%. No representa un nivel estadístico de confianza. [Criterio general de presupuesto base, incertidumbre y contingencia](https://www.gov.uk/government/publications/cost-estimating-guidance/cost-estimating-guidance).

El favorable reduce esfuerzo, pero no es la base recomendada para comprometer un plazo fijo. Con las bolsas reservadas se paga la disponibilidad acordada aunque se utilicen menos horas; reducirla o liberar dinero exige revisar el acuerdo y el riesgo del plazo. La inversión real de RYC queda por confirmar; el ejercicio no afirma que el negocio haya autorizado el desembolso.

**Sensibilidad a tarifas, con las mismas personas y bolsas reservadas:**

| Tarifa | Equipo | Infraestructura | Contingencia 15% | Total antes de impuestos |
| --- | --- | --- | --- | --- |
| Inferior | ₡16.448.000 | ₡85.000 | ₡2.479.950 | ₡19.012.950 |
| Referencia | ₡20.816.000 | ₡85.000 | ₡3.135.150 | ₡24.036.150 |
| Superior | ₡26.856.000 | ₡85.000 | ₡4.041.150 | ₡30.982.150 |

| Sprint | Equipo reservado | Infraestructura | Contingencia | Presupuesto recomendado |
| --- | --- | --- | --- | --- |
| S1 | ₡4.640.000 | ₡25.000 | ₡699.750 | ₡5.364.750 |
| S2 | ₡5.664.000 | ₡25.000 | ₡853.350 | ₡6.542.350 |
| S3 | ₡4.416.000 | ₡25.000 | ₡666.150 | ₡5.107.150 |
| S4 | ₡3.056.000 | ₡0 | ₡458.400 | ₡3.514.400 |
| S5 | ₡3.040.000 | ₡10.000 | ₡457.500 | ₡3.507.500 |

La distribución suma **₡24.036.150** antes de impuestos, incluidos **₡85.000** de infraestructura y 15% de contingencia. Son ₡662.400 más que la propuesta local de roles combinados (₡23.373.750), por separar la facilitación de QA y reasignar T104. Frente al plan publicado anterior (₡24.542.150), la diferencia es ₡506.000 menos. Se conservan las 105 tareas, las 926 h base, las 1.482 h P y las entregas en cinco sprints.

### Supuestos, dependencias y riesgos de la estimación

Las **12 historias principales** organizan la documentación; H05, H07, H09 y H12 contienen las **16 subdivisiones**. Se conservan las páginas, formularios y reglas del sistema. Las **105 tareas** conservan **926 horas base** y se asignan según la secuencia reservada para P; cada tarea se completa en un único sprint sin aumentar esfuerzo. Cada subdivisión aplica los criterios de su principal que correspondan a su alcance y sus criterios específicos. La validación de una principal desglosada comprende todas sus partes y las tareas comunes aplicables.

Los principales riesgos son la dependencia de permisos por sede (H09.3), la verificación de dinero (H12.1 y H07.2), la custodia de XML/PDF (H12.3), las aprobaciones de César y la integración necesaria para publicar servicios. Algunas historias pequeñas dependen de tareas que se completan antes, dentro de otras historias o como componentes comunes; eso no implica duplicar esfuerzo. Las dependencias del backlog técnico de Semana 5 y las asignaciones de esta semana conservan la secuencia técnica de referencia.

### Capacidad y cierre en cinco sprints

**Plazo fijo: 10 semanas y cinco sprints de dos semanas**, incluida la aceptación y el cierre. Los escenarios mantienen los inicios reservados y utilizan la duración O/Base/P de cada tarea. Los componentes previos se reutilizan; ninguna página se declara completa si todavía necesita tareas de otro sprint.

Los **124 puntos** expresan tamaño relativo; 124 ÷ 5 = **24,8 puntos por sprint como promedio**, no un límite de capacidad. Las páginas completas entregan **28 / 42 / 28 / 18 / 8 puntos**. S5 entrega H06 y agrega comprobación global y cierre sin repetir puntos. No existe velocidad observada de un equipo real: el caso es teórico.

| Escenario | Horas-persona | Cierre con inicios reservados | Resultado |
| --- | --- | --- | --- |
| Favorable | 466 | Hora efectiva 316 de 320, en S5 | Cabe en cinco sprints con las bolsas reservadas (4 h de margen). |
| Base | 926 | Hora efectiva 318 de 320, en S5 | Cabe en cinco sprints con las bolsas reservadas (2 h de margen). |
| Desfavorable | 1.482 | Hora efectiva 320 de 320, en S5 | Cabe al límite en cinco sprints con las bolsas reservadas (0 h de margen). |

**Plan recomendado:** once puestos remunerados, incluidos Jeremy (D7, Developer) y Brian (SM, Scrum Master), más César (PO) sin honorarios. **2.184 h brutas remuneradas; 1.619,2 h técnicas planificables y 160 h de facilitación SM**, con presupuesto de **₡24.036.150 antes de impuestos**. La referencia base de **₡16.400.150** permite comparar el refuerzo; no se añade al recomendado. El aporte supuesto de PO se registra aparte.

Las dependencias de construcción revisadas permiten trabajar en paralelo sobre modelos comunes, sin eliminar aceptación comercial, pagos previos, permisos ni validaciones. Cada página se acepta al terminar sus funciones y componentes. Los resúmenes esperan sus fuentes de datos. La factibilidad depende de las horas, competencias y disponibilidad declaradas; cualquier desviación que las exceda requiere una respuesta justificada dentro del plazo.

### Cronograma de entregas (Release Plan)

Los cinco sprints conservan sus fechas de referencia. Las cuatro partes de H05, H07, H09 y H12 se completan en el mismo sprint de su principal. La aceptación incluye todas sus tareas y componentes comunes; el trabajo común posterior de regresión no completa páginas pendientes ni duplica puntos.

| Sprint | Fechas previstas | Incremento principal | Historias completas | Puntos | Presupuesto recomendado |
| --- | --- | --- | --- | --- | --- |
| **S1** | 10–23 sep. 2026 | Base técnica, acceso completo, landing y catálogos | H01, H02, H03, H04, H08, H11 | **28** | ₡5.364.750 |
| **S2** | 24 sep.–7 oct. 2026 | Clientes, cobros y documentos completos | H09, H12 | **42** | ₡6.542.350 |
| **S3** | 8–21 oct. 2026 | Agenda y atención administrativa completas | H07, H10 | **28** | ₡5.107.150 |
| **S4** | 22 oct.–4 nov. 2026 | Panel del cliente completo y respaldos | H05 | **18** | ₡3.514.400 |
| **S5** | 5–18 nov. 2026 | Pagos y documentos, validación integral y cierre | H06 (más tareas comunes T095–T097, T099 y T103–T105) | **8** | ₡3.507.500 |
| **Total** | **10 semanas** | **105 tareas únicas, completas y contadas una vez** | **12 historias principales, 16 subdivisiones y 13 páginas** | **124** | **₡24.036.150** |

**Equilibrio de la distribución.** S1 entrega el acceso y los catálogos (28 puntos). S2 concentra H09 y H12 completas (21 puntos cada una) para habilitar permisos por sede, cobros y documentos antes de la atención de S3. Es el sprint de mayor carga técnica con 434 h desfavorables sobre 444,8 h técnicas planificables (10,8 h libres). S3 combina agenda y atención (28 puntos), fuentes de datos para el Panel del cliente de S4 (18). S5 entrega H06 (8) y dedica 118 de sus 172 h desfavorables a regresión, guía, aceptación y cierre, actividades comunes sin puntos propios. La capacidad depende de las bolsas por perfil y del orden de las tareas. Se conserva el reparto vigente mientras se evalúa cualquier cambio de esa secuencia.

#### Seguimiento de puntos aceptados

Al inicio, los **124 puntos** estaban pendientes. El [tablero de Semana 7](#vista-del-tablero) conserva la carga inicial de S1 con seis tarjetas Por hacer y cero puntos aceptados. La [Review de Semana 9](#acta-de-sprint-review-del-sprint-1) representa el cierre posterior de S1. Las cifras de la siguiente tabla corresponden al escenario documental.

| Sprint | Puntos planificados | Puntos aceptados en el escenario | Puntos pendientes | Estado de avance | Evidencia documental |
| --- | ---: | ---: | ---: | --- | --- |
| S1 | 28 | 28 | 0 | Hecho (simulado) | [Review de Semana 9 y comprobación supuesta de la DoD](#incremento-y-comprobación-de-la-dod) |
| S2 | 42 | 0 | 42 | Pendiente de aceptación | [Sprint Backlog 2 y Review planificada](#sprint-2-clientes-cobros-y-documentos-completos) |
| S3 | 28 | 0 | 28 | Pendiente de aceptación | [Sprint Backlog 3 y Review planificada](#sprint-3-agenda-y-atención-administrativa-completas) |
| S4 | 18 | 0 | 18 | Pendiente de aceptación | [Sprint Backlog 4 y Review planificada](#sprint-4-panel-del-cliente-completo-y-respaldos) |
| S5 | 8 | 0 | 8 | Pendiente de aceptación | [Sprint Backlog 5 y Review planificada](#sprint-5-pagos-y-documentos-validación-integral-y-cierre) |
| **Total** | **124** | **28** | **96** | **Después de S1** | **Aceptación simulada** |

El burndown del caso pasa de 124 a 96 puntos al descontar una sola vez las historias completas aceptadas en la Review representada. La fecha de una Review planificada no acredita aceptación. La evidencia disponible documenta el escenario académico.

**Seguimiento:** revisar páginas completas, componentes, tareas, carga, pruebas, presupuesto y riesgos. El burndown parte de 124 puntos y descuenta las unidades aceptadas una sola vez, cuando la página completa cumple criterios y DoD. Se registran cambios y evidencia en Git; los resultados hipotéticos se rotulan simulados. Los cambios nuevos de alcance, dependencias, personas o costo se consultan y se propagan a los apartados afectados.

---

## Semana 7 · Calidad, recursos humanos y comunicación

> **Fecha lectiva de referencia:** miércoles 28 de octubre de 2026. Registro en el expediente: 1 de noviembre de 2026.
>
> **Entregables:** Plan de Comunicaciones y Tablero de Trabajo del Sprint Backlog 1.

Esta sección aplica la guía de Semana 7 —diapositivas 16 y 17 del archivo, numeradas 15 y 16 en el pie—. El plan define qué información necesita cada interesado y el tablero hace visible el trabajo seleccionado. Ambos forman parte del expediente en Git.

### Plan de Comunicaciones

Brian y Jeremy elaboran y revisan el expediente real y representan SM y D7 dentro del equipo remunerado. César es PO sin honorarios; junto con los once puestos de [Semana 6](#puestos-experiencia-y-dedicación), integra el equipo del escenario. Las reuniones y avances supuestos no se presentan como hechos observados. Las consultas académicas reales se coordinan según disponibilidad; no acreditan las 100 h de participación del PO previstas para una ejecución profesional.

#### Interesados y comunicaciones académicas

Se reutiliza el poder/interés del [registro de Semana 2](#registro-de-interesados). Yesenia se incorpora como interesada académica con valoración propuesta **5/5**, por su función de evaluación y retroalimentación; no es una valoración medida ni un acuerdo de la docente.

| Interesado — poder/interés | Información y momento | Canal | Responsable de comunicar | Evidencia |
| --- | --- | --- | --- | --- |
| Brian y Jeremy — 4/5 | Avance del expediente, revisión y dudas en cada jornada coordinada; sincronización de 10–15 min. | Reunión breve y GitHub para decisiones. | El autor de cada cambio; el otro integrante revisa. | Commit, diferencia y observaciones resueltas. |
| César — 5/5 | Información para el expediente: consulta semanal propuesta de 20 min y revisión de supuestos al cierre del sprint, unos 30 min, según disponibilidad. Estos contactos académicos no representan toda la dedicación de PO del escenario. | WhatsApp o conversación acordada; resumen en Git. | Brian coordina; Jeremy registra conclusiones y pendientes. | Fecha, asunto, respuesta y efecto en historias o tareas. |
| Yesenia Calvo Araya — 5/5, propuesta | Entregables y dudas sobre instrucciones durante la clase y en las fechas que indique. | Clase y enlace al expediente en GitHub; otro canal solo cuando lo indique. | Brian y Jeremy. | Entrega versionada y retroalimentación registrada. |

#### Comunicación del escenario profesional

**PO es César Rodríguez Corrales**, sin honorarios; **D7 es Jeremy Rodríguez Esquivel**, Developer; **SM es Brian Rodríguez Pérez**, único Scrum Master. D1–D6 son otros desarrolladores; QA1 y QA2 son profesionales de pruebas y UX se ocupa del diseño de uso. Cada persona tiene un puesto y una sola bolsa. Brian y Jeremy también son los autores reales del expediente.

| Interesado — poder/interés | Información y momento | Canal del escenario | Responsable previsto |
| --- | --- | --- | --- |
| Equipo profesional — 4/5 | Tareas, dependencias, bloques y bloqueos: Daily de hasta 15 min cuando haya trabajo activo; Planning, Review y Retrospective por sprint. | Tablero, repositorio y reunión del escenario. | SM facilita; cada ejecutor actualiza su trabajo; PO prioriza. |
| Clientes particulares — 2/4 | Condiciones y recorridos del portal cuando se validen necesidades; comunicación comercial según Semana 3. | Consulta coordinada por César; WhatsApp y portal opcional en el caso. | César (PO), con apoyo de D7. |
| Empresas clientes — 3/5 | Consulta por empresa, sedes, documentos y permisos cuando se valide el alcance. | Consulta con representante; resumen de requisitos en el expediente. | César (PO), con apoyo de D7. |
| Contactos de empresas — 3/5 | Coordinación de visitas y acceso por sede al revisar esos recorridos. | Conversación acordada; WhatsApp en la operación representada. | César (PO), con apoyo de D7. |
| Proveedores de productos — 2/2 | Identificación de productos cuando falten datos para el catálogo. | Documentación del proveedor o consulta puntual. | César (PO) confirma datos y registra la necesidad con apoyo de D7. |
| Alojamiento/infraestructura — 2/2 | Condiciones técnicas, consumo, incidencias y restauración al preparar el entorno o detectar un problema. | Documentación, consola y soporte del servicio. | D4; PO comunica cualquier efecto en costo o plazo. |
| Entidades reguladoras aplicables — 5/2 | Requisitos que afecten datos o documentos, antes de decidir sobre ellos. | Fuentes oficiales y consulta por el canal que corresponda. | César (PO) identifica lo aplicable con apoyo del equipo; se conserva la referencia. |

#### Canales, respuestas y registro de decisiones

- **Registro común:** este README reúne requisitos, acuerdos y tablero; Git conserva sus versiones. Una conversación relevante se resume aquí con fecha, autor, asunto, decisión y referencias H/T afectadas.
- **Respuesta interna propuesta:** revisar mensajes o comentarios en la siguiente jornada de trabajo, con objetivo de un día hábil del escenario. Un bloqueo que amenace la DoD, el presupuesto o S5 se registra y comunica en la misma jornada.
- **Disponibilidad y consultas:** en el escenario, César asume la disponibilidad de PO indicada en Semana 6; una ejecución real requiere confirmarla. Para consultas académicas al negocio, la docente o proveedores no se presume un plazo de respuesta. D7 prepara las dudas técnicas y SM coordina su seguimiento con César; mientras falte una decisión necesaria, la dependencia sigue pendiente. El silencio no significa aprobación.
- **Cambios:** antes de aplicar un ajuste, registrar su efecto en alcance, dependencias, personas, costo y cinco sprints. No cambiar reglas comerciales por un mensaje sin confirmación ni registrar una aceptación inexistente.
- **Reuniones y tiempo:** los puestos técnicos cubren coordinación y ceremonias con el 20% ya reservado. Brian (SM) dedica su bolsa de 160 h a facilitar y atender impedimentos; no se suma otro 20% sobre ella. César utiliza su aporte supuesto de PO, registrado aparte. Los especialistas parciales intervienen cuando tienen trabajo activo o se requiere su criterio.
- **Información compartida:** el expediente público utiliza datos ficticios; las consultas del negocio se resumen sin publicar datos personales, comprobantes ni credenciales.

#### Escalamiento de impedimentos y conflictos

1. El responsable registra el bloqueo en la tarjeta: fecha, causa, H/T afectadas, impacto y siguiente acción. La tarjeta permanece en su columna y cuenta para el WIP.
2. SM coordinaría la resolución del impedimento; D7 revisaría lo técnico y PO, prioridades o requisitos. Brian y Jeremy documentan esa representación.
3. Una regla de negocio se consulta con César; una instrucción académica, con Yesenia. Se conservan las alternativas y la respuesta sin inventar autorizaciones.
4. Tras la decisión se actualizan tarjeta, requisitos y cálculos afectados. En la retrospectiva se registra al menos una mejora concreta para el siguiente sprint.

### Tablero de Trabajo del Sprint 1

El tablero y sus tarjetas permanecen en este README. Al representar un cambio se actualizan la tabla y su tarjeta, con evidencia identificada como simulada cuando corresponda.

**Carga inicial:** 1 de noviembre de 2026. **Periodo representado:** S1, del 10 al 23 de septiembre de 2026. Son fechas del caso, no programación ejecutada.

Se cargan las **seis páginas/historias completas** de [Sprint Backlog 1](#sprint-1-base-técnica-acceso-completo-landing-y-catálogos): **H01, H02, H03, H04, H08, H11**, con **28 puntos**. H04 reúne los dos pasos de recuperación. El sprint contiene **26 tareas únicas, 216 h base y 342 h desfavorables**; los componentes comunes se cuentan una vez. Clientes H09 se entrega completa en S2, no mediante una tarjeta parcial H09.1.

**D7 es Jeremy**, Developer; **SM es Brian**, único Scrum Master; **PO es César**, sin honorarios. D1–D6, QA1, QA2 y UX completan el escenario. Las bolsas remuneradas figuran en [Equipo y capacidad](#puestos-experiencia-y-dedicación). Los responsables documentales de las tarjetas identifican quién prepara el expediente, no al ejecutor de todas las tareas de la historia.

#### Columnas, límites y responsabilidades

| Columna | Significado | Límite del escenario |
| --- | --- | --- |
| Por hacer | Página seleccionada todavía no iniciada. | Las seis tarjetas cargadas; no es trabajo en curso. |
| En progreso | Sus tareas se ejecutan con dependencias y profesionales comprobados. | Máximo 5 tarjetas para siete desarrolladores; obliga a terminar trabajo antes de iniciar la sexta y no amplía su capacidad. |
| En revisión | Página completa pendiente de criterios, integración y DoD. | Máximo 2 tarjetas, con revisor identificado. |
| Hecho | Página completa con tareas propias y comunes, criterios y DoD. | Sin límite WIP; se cuenta una sola vez. |

WIP significa trabajo en curso. El límite se aplica a tarjetas; la [asignación técnica](#estimación-y-asignación-de-las-tareas) conserva una actividad por profesional a la vez. Una tarjeta puede utilizar varias personas y componentes construidos una vez. Para cambiar el WIP se registra motivo y se comprueban capacidad y calidad.

#### Vista del tablero

| Por hacer | En progreso — WIP 5 | En revisión — WIP 2 | Hecho — cumple DoD |
| --- | --- | --- | --- |
| [H01 — Landing Page](#tarjeta-h01-landing-page) · Jeremy Rodríguez Esquivel | — | — | — |
| [H02 — Inicio de sesión](#tarjeta-h02-inicio-de-sesión) · Jeremy Rodríguez Esquivel | — | — | — |
| [H03 — Registro de cliente](#tarjeta-h03-registro-de-cliente) · Jeremy Rodríguez Esquivel | — | — | — |
| [H04 — Recuperación de acceso](#tarjeta-h04-recuperación-de-acceso) · Jeremy Rodríguez Esquivel | — | — | — |
| [H08 — Mi cuenta](#tarjeta-h08-mi-cuenta) · Jeremy Rodríguez Esquivel | — | — | — |
| [H11 — Catálogos](#tarjeta-h11-catálogos) · Brian Rodríguez Pérez | — | — | — |

**Conteo inicial:** 6 Por hacer; 0 En progreso; 0 En revisión; 0 Hecho. **Puntos:** 28 planificados y 0 terminados. Preparar el expediente no equivale a programar estas funciones. La [Review de Semana 9](#acta-de-sprint-review-del-sprint-1) representa un cierre posterior hipotético de S1; no cambia esta carga inicial ni acredita desarrollo real.

#### Carga inicial y condición de terminado

Todas las tarjetas comienzan Por hacer. Para pasar a Hecho se comprueban todas las tareas propias, componentes y criterios de la página, los seis criterios de [DoD](#criterios-de-terminación-y-aceptación) y la revisión. H04 exige las dos páginas de recuperación completas. Se registra evidencia y su carácter simulado; una revisión documental no se presenta como una prueba real del software.

#### Reglas de movimiento y bloqueos

1. **Por hacer → En progreso:** identificar tareas, profesional, dependencias, disponibilidad y WIP.
2. **En progreso → En revisión:** comprobar la página completa y sus componentes; adjuntar casos y evidencia y asignar revisor.
3. **En revisión → Hecho:** revisar criterios y DoD; registrar fecha, revisor y resultados simulados cuando corresponda. Una tarea pendiente impide aceptar la página.
4. Una observación devuelve la tarjeta a En progreso con motivo. Un bloqueo conserva la columna y cuenta para el WIP; se anotan causa, efecto y siguiente acción.
5. Actualizar fila, conteos y tarjeta; guardar mediante commit cuando se autorice. No duplicar tarjeta, tarea común ni puntos.

#### Tarjetas del Sprint 1

##### Tarjeta H01: Landing Page

**Estado:** Por hacer. **Puntos:** 5.

**Responsable documental:** Jeremy Rodríguez Esquivel. **Revisor documental:** Brian Rodríguez Pérez.

Presentar RYC y preparar contacto por WhatsApp sin cuenta; el formulario público prepara el mensaje sin guardar una solicitud.

**Tareas propias:** T001, T002. **Profesionales previstos:** D5, D7. **Esfuerzo propio:** 20 h base / 30 h desfavorables.

**Componentes comunes:** T083 — WhatsApp. **Criterios:** [Conocer RYC y contactar desde la Landing Page](#historia-h01-conocer-ryc-y-contactar-desde-la-landing-page), más DoD.

**Bloqueos:** ninguno registrado en la carga inicial; comprobar dependencias antes de iniciar. **Evidencia de ejecución:** no registrada.

##### Tarjeta H02: Inicio de sesión

**Estado:** Por hacer. **Puntos:** 5.

**Responsable documental:** Jeremy Rodríguez Esquivel. **Revisor documental:** Brian Rodríguez Pérez.

Ingresar con correo y contraseña, controlar intentos y sesión y ofrecer enlaces de registro y recuperación operativos; solo se muestran páginas entregadas.

**Tareas propias:** T003, T004. **Profesionales previstos:** D3. **Esfuerzo propio:** 14 h base / 22 h desfavorables.

**Componentes comunes:** T082 — Diseño de las páginas de acceso; T092 — Menús. **Criterios:** [Iniciar sesión en la aplicación web](#historia-h02-iniciar-sesión-en-la-aplicación-web), más DoD.

**Bloqueos:** ninguno registrado en la carga inicial; comprobar dependencias antes de iniciar. **Evidencia de ejecución:** no registrada.

##### Tarjeta H03: Registro de cliente

**Estado:** Por hacer. **Puntos:** 5.

**Responsable documental:** Jeremy Rodríguez Esquivel. **Revisor documental:** Brian Rodríguez Pérez.

Guardar cuenta de cliente con correo único, UUID y Argon2id; reutilizar la verificación de correo sin otorgar acceso a un historial ajeno.

**Tareas propias:** T005, T006. **Profesionales previstos:** D1, D2. **Esfuerzo propio:** 16 h base / 24 h desfavorables.

**Componentes comunes:** T009 — Verificación de correo; T082 — Diseño de las páginas de acceso. **Criterios:** [Crear una cuenta de cliente](#historia-h03-crear-una-cuenta-de-cliente), más DoD.

**Bloqueos:** ninguno registrado en la carga inicial; comprobar dependencias antes de iniciar. **Evidencia de ejecución:** no registrada.

##### Tarjeta H04: Recuperación de acceso

**Estado:** Por hacer. **Puntos:** 5.

**Responsable documental:** Jeremy Rodríguez Esquivel. **Revisor documental:** Brian Rodríguez Pérez.

Solicitar el enlace por correo y guardar la nueva contraseña; ambas páginas, vencimiento, uso único e invalidación de sesiones completos.

**Tareas propias:** T007, T008. **Profesionales previstos:** D6. **Esfuerzo propio:** 8 h base / 12 h desfavorables.

**Componentes comunes:** T082 — Diseño de las páginas de acceso; T101 — Railway, HTTPS y correo. **Criterios:** [Recuperar el acceso desde Olvidé mi contraseña](#historia-h04-recuperar-el-acceso-desde-olvidé-mi-contraseña), más DoD.

**Bloqueos:** ninguno registrado en la carga inicial; comprobar dependencias antes de iniciar. **Evidencia de ejecución:** no registrada.

##### Tarjeta H08: Mi cuenta

**Estado:** Por hacer. **Puntos:** 3.

**Responsable documental:** Jeremy Rodríguez Esquivel. **Revisor documental:** Brian Rodríguez Pérez.

Mostrar/copiar UUID y editar nombre/teléfono; conservar correo e ID de solo lectura y la sesión protegida.

**Tareas propias:** T041, T042. **Profesionales previstos:** D1, D7. **Esfuerzo propio:** 10 h base / 16 h desfavorables.

**Componentes comunes:** T009 — Verificación de correo; T092 — Menús. **Criterios:** [Consultar y administrar Mi cuenta](#historia-h08-consultar-y-administrar-mi-cuenta), más DoD.

**Bloqueos:** ninguno registrado en la carga inicial; comprobar dependencias antes de iniciar. **Evidencia de ejecución:** no registrada.

##### Tarjeta H11: Catálogos

**Estado:** Por hacer. **Puntos:** 5.

**Responsable documental:** Brian Rodríguez Pérez. **Revisor documental:** Jeremy Rodríguez Esquivel.

Mantener plagas y productos activos/inactivos, con listados en celular/computadora y referencias históricas conservadas.

**Tareas propias:** T064, T065, T066, T067. **Profesionales previstos:** D1, D3, D6. **Esfuerzo propio:** 24 h base / 40 h desfavorables.

**Componentes comunes:** T092 — Menús; T093 — Listados por rol. **Criterios:** [Administrar los catálogos de plagas y productos](#historia-h11-administrar-los-catálogos-de-plagas-y-productos), más DoD.

**Bloqueos:** ninguno registrado en la carga inicial; comprobar dependencias antes de iniciar. **Evidencia de ejecución:** no registrada.

#### Componentes comunes y seguimiento

S1 contiene **12 tareas comunes: T009, T078–T083, T088, T092, T093, T100, T101**. Sus descripciones y profesionales figuran en [Componentes y tareas comunes](#componentes-y-tareas-comunes) y [Estimación y asignación](#estimación-y-asignación-de-las-tareas). Las seis tarjetas reúnen **14 tareas propias**; sumadas a las comunes son **26 tareas únicas**. Una tarjeta puede reutilizar un componente ya terminado sin volver a construirlo ni sumar horas.

Cada cambio representado conserva fecha, tarjeta, columna anterior/nueva, responsable, motivo y evidencia. Las decisiones de negocio se consultan con César y las académicas con Yesenia según el Plan de Comunicaciones.

### Relación con calidad y recursos

La DoD y los criterios de cada historia son la referencia de calidad. Las pruebas y la revisión acompañan cada incremento; S5 completa H06 y agrega regresión integral, restauración verificada y aceptación conjunta. Las observaciones del tablero y de la retrospectiva retroalimentan el Sprint Backlog. Se conservan las once personas, 105 tareas, 124 puntos y el presupuesto actualizado de Semana 6. Las páginas se completan entre S1 y S5 (con H06 en S5 junto con las comprobaciones globales y el cierre).

---

## Semana 8 · Riesgos y adquisiciones

> **Fecha lectiva y registro documental:** miércoles 4 de noviembre de 2026.
>
> **Entregables:** Matriz de Riesgos y Plan de Mitigación, integrados al expediente y vinculados a los Sprint Backlogs

### Criterios de valoración de riesgos

Se adopta la escala de 1 a 3 de la presentación. La prioridad es **probabilidad × impacto**; no representa una probabilidad porcentual ni una pérdida monetaria esperada.

| Valor | Probabilidad propuesta | Impacto propuesto sobre los objetivos |
| --- | --- | --- |
| 1 — Bajo | Evento posible, con exposición limitada en las condiciones del plan. | Efecto localizado, absorbible dentro de la tarea y de la disponibilidad del perfil correspondiente, sin comprometer aceptación ni entrega. |
| 2 — Medio | Evento plausible por una dependencia o validación todavía pendiente. | Obliga a coordinar o rehacer trabajo relevante; puede afectar una historia o la provisión de un servicio. |
| 3 — Alto | Exposición importante por una dependencia concentrada o un margen especialmente reducido. | Puede impedir aceptar una página o cerrar S5, comprometer datos privados, saldos o documentos, o superar el presupuesto autorizado del escenario. |

Se toma el mayor impacto relevante en alcance, plazo, calidad, seguridad o costo. En una oportunidad, el impacto mide el beneficio posible sobre esos objetivos.

- **Verde — 1–2:** aceptar y vigilar, conservando responsable.
- **Amarillo — 3–4:** vigilar y preparar respuesta.
- **Rojo — 6–9:** atender primero. Para una oportunidad significa priorizar su aprovechamiento.

Los colores reproducen la matriz de la presentación. Ante igual puntuación se consideran la proximidad de la dependencia, la posibilidad de detectar el fallo antes de aceptar y el efecto sobre el cierre. La calificación inicial considera lo previsto en Semanas 3–7; las respuestas de esta sección hacen explícitos sus controles y contingencias.

### Matriz de Riesgos

| ID | Riesgo: si ocurre X, entonces Y | Categoría | Tipo | P | I | P × I / zona | Dueño propuesto | Fundamento en el expediente |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R01 | Si una decisión necesaria de César no se obtiene antes de la actividad que depende de ella, se bloquearían validaciones o habría retrabajo en reglas comerciales y aceptación. | Negocio | Amenaza | 3 | 3 | **9 — Rojo** | SM | [Restricciones](#contexto-y-restricciones-del-proyecto): César concentra conocimiento y validación; no hay plazo externo de respuesta acordado. |
| R02 | Si una espera o esfuerzo adicional retrasa la secuencia de cierre, T104–T105 terminarían después de los cinco sprints. | Equipo / planificación | Amenaza | 3 | 3 | **9 — Rojo** | D7 | [Secuencia y sensibilidad](#secuencia-capacidad-y-sensibilidad-del-plazo): el caso desfavorable termina en la hora efectiva 320 de 320, sin margen final (0 h). |
| R03 | Si se implementa o aplica incorrectamente la asociación de cuentas y permisos por sede, una cuenta podría consultar o descargar información ajena. | Técnico | Amenaza | 2 | 3 | **6 — Rojo** | D7 | H09.3, T051–T052, T089 y T095; la información empresarial sin sede tiene acceso restringido. |
| R04 | Si un pago se confirma dos veces o se descuenta antes de comprobar el dinero, el saldo y la condición de anticipo quedarían incorrectos. | Técnico / negocio | Amenaza | 2 | 3 | **6 — Rojo** | D4 | H12.1, H07.2, T068–T070 y T087; solo dinero confirmado modifica el saldo. |
| R05 | Si un archivo se pierde, queda relacionado con otra orden o se sustituye sin conservar su original, faltaría documentación verificable de la atención. | Técnico | Amenaza | 2 | 3 | **6 — Rojo** | D6 | H12.2–H12.3, T071–T076 y T101: recibos y XML/PDF privados, vinculados y persistentes. |
| R06 | Si el alojamiento no está disponible o la configuración contratada impide enviar correo, podrían fallar el acceso, la verificación y la recuperación de cuentas. | Tercero / adquisiciones | Amenaza | 2 | 3 | **6 — Rojo** | D4 | T009 y T101; Railway y SMTP son dependencias, pero no hay contratación ni proveedor SMTP acreditados. |
| R07 | Si las copias no incluyen datos y archivos coherentes, no conservan las claves necesarias o no pueden restaurarse, una incidencia podría dejar información irrecuperable. | Técnico / tercero | Amenaza | 2 | 3 | **6 — Rojo** | D4 | T102 y [Respaldo y entrega](#respaldo-y-entrega): copia externa cifrada y restauración comprobable antes de entregar. |
| R08 | Si un especialista parcial no está disponible en su bloque reservado, se retrasarían tareas dependientes aunque otros perfiles tengan horas libres. | Equipo | Amenaza | 2 | 3 | **6 — Rojo** | SM | [Disponibilidad y carga](#disponibilidad-y-carga-por-sprint): una actividad por persona; D4 desarrolla y prepara el despliegue dentro de su único puesto de Developer. |
| R09 | Si las cotizaciones, el consumo o las condiciones de los servicios superan las provisiones, el costo de infraestructura podría exceder lo previsto. | Tercero / adquisiciones | Amenaza | 2 | 2 | **4 — Amarillo** | PO | [Infraestructura prevista](#infraestructura-y-operación-prevista): ₡85.000 son provisiones académicas, no cotizaciones. |
| R10 | Si WhatsApp deja de estar disponible o un contacto recibido no se registra, podría perderse el seguimiento comercial de una atención sin cuenta. | Tercero / negocio | Amenaza | 2 | 2 | **4 — Amarillo** | PO | H01, T083 y T028: el formulario público prepara el mensaje; solo el registro de César o el portal guarda la solicitud. |
| R11 | Si se incorpora información histórica incompleta como si estuviera confirmada o se asigna a una sede incorrecta, el historial sería poco confiable o visible para la cuenta equivocada. | Alcance / datos | Amenaza | 3 | 2 | **6 — Rojo** | PO | [Información histórica](#información-histórica), H09.4 y T053–T055: fuentes dispersas, datos desconocidos explícitos y clasificación por sede. |
| R12 | Si las revisiones de uso con César detectan simplificaciones válidas antes de aceptar cada página, podrían reducirse correcciones posteriores y mejorar la adopción sin reducir el alcance. | Negocio / calidad | Oportunidad | 2 | 2 | **4 — Amarillo** | UX | [Experiencia de uso](#experiencia-de-uso-de-césar), DoD y T097: el flujo debe funcionar en celular y computadora; la disponibilidad de César condiciona la validación. |

#### Mapa de calor de riesgos

| Probabilidad / impacto | Bajo — 1 | Medio — 2 | Alto — 3 |
| --- | --- | --- | --- |
| **Alta — 3** | 🟨 3 · — | 🟥 6 · **R11** | 🟥 9 · **R01, R02** |
| **Media — 2** | 🟩 2 · — | 🟨 4 · **R09, R10, R12 (oportunidad)** | 🟥 6 · **R03, R04, R05, R06, R07, R08** |
| **Baja — 1** | 🟩 1 · — | 🟩 2 · — | 🟨 3 · — |

Se ubican **12 riesgos: 11 amenazas y 1 oportunidad**. Hay nueve amenazas en rojo y tres registros en amarillo. Cada ID aparece una sola vez.

**Orden de atención:** R02 y R01 empatan con 9. Se atiende primero R02 porque el cierre desfavorable termina en la hora efectiva 320 de 320 sin margen final (0 h), y R01 inmediatamente después, porque una aprobación pendiente atrasaría la cadena crítica. R03–R08 están en rojo por el impacto alto de un fallo plausible; R11, por la alta exposición a datos históricos incompletos y su posible retrabajo. Se conservan los controles de confidencialidad aunque R11 tenga impacto global medio: una exposición efectiva también activa R03. R12 se gestiona para aumentar el beneficio, sin presentarla como una amenaza.

### Plan de Mitigación

Las acciones AR01–AR12 identifican el seguimiento de riesgos dentro del backlog; **no son nuevas tareas T ni nuevos puntos de historia**. Detallan controles, revisiones o contingencias vinculados a trabajo ya previsto. La coordinación de los puestos técnicos utiliza su 20% reservado; SM dispone de su propia bolsa de facilitación. La ejecución técnica se contrasta con el perfil y la tarea correspondiente. Si una respuesta requiere esfuerzo, recursos o costo adicionales, D7 y PO deben documentar y tramitar ese cambio antes de incorporarlo a la línea de planificación.

#### Respuesta prioritaria R02: margen de cierre

- **Estrategia:** mitigar. **Dueño propuesto:** D7. SM facilita el tratamiento del bloqueo y PO evalúa el efecto sobre compromisos.
- **AR02 — Acción:** en cada Planning contrastar dependencias, disponibilidad por perfil y proyección de T104–T105 con los bloques de [Semana 6](#estimación-y-asignación-de-las-tareas). Registrar la espera o desviación en la tarjeta afectada; recalcular la secuencia después de cada bloqueo relevante y comprobar el impacto en el cierre. Utilizar apoyo competente solo cuando su bloque esté disponible y se conserve una actividad por persona.
- **Disparador:** proyección de T105 posterior a la hora efectiva 320, o cualquier espera o desviación en la cadena crítica de cierre (que en P termina en la hora 320 de 320, sin margen libre) sin recuperación demostrada. Las horas libres de otro perfil no bastan para declarar resuelto el riesgo.
- **Contingencia:** D7 propone reasignación entre perfiles con competencia y disponibilidad comprobadas; SM coordina desbloqueos y PO registra el efecto en costo, dependencias y entrega. Se vuelve a calcular antes de aceptar la solución.
- **Respaldo:** si no cabe en las bolsas existentes, presentar una decisión explícita sobre recursos o compromiso de entrega a quienes corresponda. El plazo de cinco sprints sigue siendo el objetivo; una solución que lo exceda se registra como desviación pendiente de decisión y no como cumplimiento.
- **Vínculo al backlog:** seguimiento de las 105 tareas, especialmente T078, T079, T101, H06 (T022–T025) y T097/T103–T105, en sus sprints asignados. No se trasladan partes pendientes de páginas entre sprints.
- **Revisión de referencia:** 23/09, 07/10, 21/10, 04/11 y 18/11 de 2026; adicionalmente, al aparecer un bloqueo. **Residual proyectado:** P2 × I3 = **6, rojo**; solo puede revisarse a la baja con una nueva secuencia comprobada.

#### Respuesta prioritaria R01: decisiones del negocio

- **Estrategia:** mitigar. **Dueño propuesto:** Brian (SM). Jeremy (D7) prepara las consultas y alternativas; Brian da seguimiento con César (PO) y registra respuestas, según el [Plan de Comunicaciones](#plan-de-comunicaciones).
- **AR01 — Acción:** preparar preguntas concretas antes de comenzar la tarea dependiente, indicando H/T, regla por confirmar, alternativas y fecha del bloque afectado. Mantener un registro de decisiones con consulta, respuesta, fecha y efecto. Proponer consultas y revisiones con César según su disponibilidad; las decisiones que falten continúan pendientes.
- **Disparador:** una tarea llega al inicio de su bloque y necesita una decisión todavía no confirmada, o una respuesta modifica criterios que ya estaban planificados.
- **Contingencia:** aclarar la consulta y coordinar otro contacto; avanzar únicamente en trabajo independiente ya autorizado y con capacidad disponible. Recalcular el efecto sobre la secuencia y activar R02 si se amenaza el cierre.
- **Respaldo:** SM comunica a César (PO) la decisión pendiente y su efecto; si afecta la entrega académica, Brian y Jeremy registran la limitación y consultan la instrucción con la docente. El silencio no equivale a aprobación y una validación ficticia no sustituye la real.
- **Vínculo al backlog:** H01 y datos iniciales en S1; H09/H12 en S2; H07/H10 en S3; H05 en S4; H06, guía y aceptación T103–T105 en S5.
- **Revisión de referencia:** las cinco fechas de cierre del plan y antes de cada tarea bloqueada. **Residual proyectado:** P2 × I3 = **6, rojo**; el plan no garantiza la disponibilidad de César.

#### Respuestas para los demás riesgos

| ID / acción | Estrategia y acción concreta vinculada al backlog | Disparador propuesto | Contingencia y respaldo |
| --- | --- | --- | --- |
| **R03 / AR03** | **Mitigar.** D7 coordina con los ejecutores de T051–T052 y T089 casos de cuenta sin asociación, sede propia/ajena y asociación revocada. Comprobar consultas, acciones y descargas al aceptar H09/H12 en S2, H05 en S4 y H06 en S5; en S5, T095 (`0–24`) ejecuta la regresión de aislamiento sobre lo entregado en S1–S4 y T097 (`28–46`) comprueba también el aislamiento y permisos de H06 tras T025. | Una consulta, acción o descarga permite datos fuera del alcance autorizado. | Restringir la función afectada, corregir y repetir los casos antes de aceptar. Si persiste, mantener bloqueada su aceptación; no desactivar controles para entregar. |
| **R04 / AR04** | **Mitigar.** D4 revisa T068–T070/T087 con pagos pendientes, rechazados, confirmados, referencias repetidas y correcciones. Comprobar que solo la confirmación real descuenta una vez y que el anticipo controla el inicio; T094/T096 verifican integración. | El mismo dinero reduce dos veces el saldo, un reporte pendiente lo modifica o se inicia trabajo sin el anticipo exigido. | Detener la confirmación afectada, contrastar con registros comprobados por César y corregir con motivo y trazabilidad. Si no se puede conciliar, conservar pendiente y bloquear aceptación de ese recorrido. |
| **R05 / AR05** | **Mitigar.** D6 coordina T071–T076: archivo permitido, relación con orden/cliente, versión original y descarga autorizada. D4 comprueba persistencia tras reinicio/actualización en T101; T094 revisa integración. | Falta un original, la relación es incorrecta o el archivo no permanece o no puede descargarse con autorización. | Recuperar desde copia válida o fuente comprobable y verificar relaciones. Si no existe original recuperable, registrar la falta y solicitarlo; no inventar XML, PDF ni respuesta fiscal. |
| **R06 / AR06** | **Mitigar.** D4 comprueba en T101 HTTPS, persistencia y envío real de prueba para T009/H04 desde el entorno de entrega. Revisar condiciones de Railway y del SMTP elegido antes de contratar; documentar configuración reproducible sin publicar secretos. | No se puede acceder al entorno, enviar verificación o completar recuperación en la comprobación. | Revisar configuración y soporte. Si no se recupera, evaluar otro alojamiento o SMTP compatible, exportando datos/archivos y repitiendo la aceptación; requiere decisión sobre costo. El correo de prueba local sirve para diagnóstico, no acredita entrega pública. |
| **R07 / AR07** | **Mitigar.** D4 ejecutaría T102 con datos y archivos relacionados, copia externa cifrada y claves disponibles para el autorizado. Comprobar siete copias diarias/cuatro semanales y restaurar en entorno de prueba; verificar consultas y archivos antes de T104. | Falta una copia prevista, no se puede descifrar/restaurar o los registros y archivos recuperados no coinciden. | Usar la última copia íntegra, identificar el intervalo no recuperable y reconstruir solo con fuentes verificables. Si no hay copia válida, detener el uso de datos reales y la aceptación hasta resolver; el repositorio de código no sustituye el respaldo. |
| **R08 / AR08** | **Mitigar.** SM confirma los bloques con D7 y cada perfil al preparar el sprint; mantener instrucciones y revisión cruzada en las tareas críticas. Contrastar especialmente D4/D6/D7 y no duplicar la disponibilidad de D4 para despliegue. | Un perfil no confirma su bloque o una ausencia impide iniciar una tarea dependiente. | Reasignar solo a una persona competente con horas libres comprobadas y recalcular. Si no existe sustitución factible, PO tramita el cambio de recursos/costo y se activa R02. |
| **R09 / AR09** | **Mitigar.** PO y D4 contrastan plan, consumo, almacenamiento, SMTP, copia externa y dominio con las provisiones antes de contratar; registrar cotización, moneda, impuestos y límites. Revisar consumo al cerrar cada sprint. | Una oferta o proyección de consumo supera la provisión de su concepto o introduce un cargo no previsto. | Ajustar configuración sin perder requisitos y evaluar una oferta compatible. Si persiste, proponer uso justificado de contingencia o cambio presupuestario; no contratar ni presentar el gasto como autorizado. |
| **R10 / AR10** | **Mitigar.** PO coordina la confirmación del número/textos; D7 comprueba T083 en ambos dispositivos. T028 conserva los contactos recibidos; T098 comprueba el recorrido sin cuenta y la asociación posterior sin duplicar registros. | El enlace no abre el contacto correcto, el canal no está disponible o se detecta una atención recibida sin registro. | César coordinaría otro canal disponible y acordado; registrar el contacto al recuperar acceso. Si sigue bloqueado, mantener identificadas las atenciones pendientes de confirmar; no afirmar que el formulario público guardó una solicitud. |
| **R11 / AR11** | **Mitigar.** César (PO) decide qué antecedentes incorporar, con apoyo de D7 para revisar su clasificación. T053–T055 conservan fuente, datos desconocidos y clasificación; comprobar con T089 que una historia sin sede solo queda para César/cuenta principal hasta clasificarla. | Un dato sin fuente aparece confirmado, una sede no está comprobada o se duplica un antecedente. | Corregir con trazabilidad y volver a validar. Mientras no haya confirmación, conservar «No registrado»/«Fecha no registrada» y el acceso restringido; si no se resuelve, dejar el pendiente explícito sin fabricar información. |
| **R12 / AR12** | **Mejorar la oportunidad.** UX prepara recorridos concretos de las páginas que se aceptan en cada sprint; UX coordina con César (PO) la revisión de uso dentro de su disponibilidad prevista. Documentar dificultades y mejoras dentro de los criterios existentes; T097 consolida la validación de uso. | César participa en una revisión y se identifica una mejora verificable que conserva funciones y reglas. | Incorporar la mejora solo si cabe en la tarea y se comprueba la DoD. Si no hay revisión o no se observa beneficio, mantener el diseño documentado y registrar la oportunidad pendiente; una función nueva requiere control de cambios. |

#### Fechas de revisión y riesgo residual

El residual es una **proyección posterior a aplicar y verificar la respuesta**, no el estado actual del riesgo. Hasta contar con evidencia se conserva la puntuación inicial. Los residuales rojos requieren seguimiento prioritario; la aceptación de una exposición con datos reales o de un cambio económico no se presume.

| ID | Fechas de revisión de referencia, 2026 | P/I posteriores propuestos | Resultado residual o beneficio esperado | Evidencia mínima para actualizar |
| --- | --- | --- | --- | --- |
| R01 | 23/09, 07/10, 21/10, 04/11 y 18/11; antes de cada decisión necesaria. | 2 / 3 | **6 — Rojo.** Persiste dependencia de la disponibilidad externa. | Registro de decisiones y tareas pendientes/desbloqueadas. |
| R02 | 23/09, 07/10, 21/10, 04/11 y 18/11; ante bloqueos. | 2 / 3 | **6 — Rojo.** El cierre desfavorable queda sin margen libre (0 h) hasta comprobar el avance real. | Secuencia actualizada con carga por perfil y cierre proyectado. |
| R03 | 07/10, 04/11 y 18/11. | 1 / 3 | **3 — Amarillo.** El impacto de una exposición sigue siendo alto. | Casos de aislamiento y revocación con resultado y revisor. |
| R04 | 07/10, 21/10, 04/11 y 18/11. | 1 / 3 | **3 — Amarillo.** Un error de dinero mantiene impacto alto. | Casos de confirmación única, anticipo y corrección trazable. |
| R05 | 07/10, 04/11 y 18/11. | 1 / 3 | **3 — Amarillo.** La pérdida de un original conserva impacto alto. | Carga, relación, versiones, persistencia y descarga comprobadas. |
| R06 | 23/09 y cada cierre posterior. | 1 / 3 | **3 — Amarillo.** Permanece la dependencia del servicio. | Acceso HTTPS, correo recibido y recuperación comprobados. |
| R07 | 04/11 y 18/11; ante fallo de copia. | 1 / 3 | **3 — Amarillo.** Subsiste el intervalo entre copias válidas. | Inventario de copias, retención y restauración verificable. |
| R08 | Cada Planning y las cinco fechas de cierre. | 2 / 3 | **6 — Rojo.** Una sustitución todavía no acordada no reduce la exposición. | Disponibilidad confirmada y reasignación factible, si procede. |
| R09 | Antes de contratar y en cada cierre del plan. | 2 / 2 | **4 — Amarillo.** Sin cotizaciones ni consumo comprobado no se justifica reducirlo. | Comparación de ofertas/proyección con provisiones y decisión. |
| R10 | 23/09, 21/10 y 04/11; ante fallo del canal. | 1 / 2 | **2 — Verde.** Se mantiene vigilancia del contacto y registro. | Enlace comprobado y contactos guardados por el canal correcto. |
| R11 | 07/10, 04/11 y 18/11. | 2 / 2 | **4 — Amarillo.** Puede persistir información no disponible. | Fuente, clasificación y permisos del antecedente revisados. |
| R12 | Cada cierre de página y consolidación 18/11. | 3 / 2 | **6 — Prioridad para aprovechar.** Beneficio objetivo, no exposición negativa residual. | Observaciones de uso y mejora aceptada sin ampliar alcance. |

### Acciones de riesgo en los Sprint Backlogs

Las referencias siguientes quedan incorporadas también en los cinco [Sprint Backlogs](#sprints-y-sprint-backlogs). Todas conservan estado **Por hacer** y remiten a las respuestas AR anteriores. El dueño coordina la respuesta; los ejecutores de las tareas siguen siendo los asignados en Semana 6.

| Sprint / revisión de referencia | Acciones de seguimiento | Tareas e historias del backlog vinculadas | Evidencia prevista |
| --- | --- | --- | --- |
| **S1 — 23/09/2026** | AR01, AR02, AR06, AR08, AR09, AR10 y AR12. | H01–H04, H08, H11; T009, T078–T083, T100 y T101. La comprobación de contacto en S1 es T083; T028 conserva su asignación a S3. | Decisiones y capacidad; acceso/correo; enlace WhatsApp; criterios de uso y ofertas pendientes. |
| **S2 — 07/10/2026** | AR01–AR06, AR08, AR09, AR11 y AR12. | H09/H12; T026, T043–T055, T068–T077, T086–T091. | Aislamiento por sede, dinero confirmado, originales/descargas y antecedentes con fuente. |
| **S3 — 21/10/2026** | AR01, AR02, AR04, AR06, AR08–AR10 y AR12. | H07/H10; T027–T040 y T056–T063; T084–T085. | Decisiones, registros de contactos, propuesta/anticipo y uso de los recorridos administrativos. |
| **S4 — 04/11/2026** | AR01–AR12, según las dependencias de H05 y las tareas comunes del sprint. | H05; T010–T021, T094, T098 y T102. | Continuidad sin cuenta, panel del cliente y restauración del respaldo. |
| **S5 — 18/11/2026** | Ejecución de controles en H06 y revisión final de AR01–AR12 y residuales; las verificaciones técnicas corresponden a las tareas del sprint. | H06; T022–T025, T095–T097, T099 y T103–T105. Se reutiliza evidencia de T094/T098/T102 sin volver a contar su construcción. | Pagos/documentos del portal, regresión, guía, decisión de aceptación y riesgos pendientes en el cierre. |

Cada entrada de evidencia indicará fecha, responsable, H/T, resultado y revisor; si el resultado es hipotético se rotula **simulado**. Una previsión de prueba no equivale a una prueba ejecutada.

### Adquisiciones críticas y plan de salida

La decisión de hacer/comprar conserva las tecnologías y el alcance de Semana 3: desarrollar la lógica de negocio de RYC; utilizar los componentes ya elegidos e integrar alojamiento, correo y respaldo.

Los tipos de acuerdo de esta tabla son **clasificaciones propuestas para el ejercicio**. Una suscripción de consumo se trata como servicio con costo variable; no se afirma que jurídicamente sea un contrato T&M negociado. No hay proveedores nuevos seleccionados ni contrataciones efectuadas. Los acuerdos de desarrollo profesional también son hipotéticos; sus tarifas y bolsas están en Semana 6.

| Dependencia / riesgo | Proveedor o estado | Tipo de acuerdo previsto | Criterios antes de contratar y control | Plan de salida propuesto |
| --- | --- | --- | --- | --- |
| **Alojamiento, MySQL y archivos — R05/R06/R09** | **Railway**, plataforma elegida en el plan; contratación no acreditada. | Suscripción por plan y recursos consumidos; presupuesto sujeto a revisión. | D4 comprueba Laravel/MySQL, HTTPS, volúmenes privados/persistentes, SMTP permitido y recuperación; PO contrasta la provisión de ₡15.000/mes con costo total. El SMTP saliente exige Pro o superior según [Railway](https://docs.railway.com/networking/outbound-networking); la [tarifa publicada](https://railway.com/pricing) depende del plan y consumo. No se presume un SLA contractual. | Conservar código e instrucciones, exportar MySQL y archivos privados y probar restauración en otro alojamiento compatible; proveedor alternativo por evaluar. Confirmar integridad antes de cambiar acceso o cerrar el servicio. |
| **Correo — R06/R09** | **Proveedor SMTP por seleccionar.** | Suscripción o consumo; condiciones y límites pendientes. | D4 comprueba envío/recepción de verificación y recuperación, remitente/dominio, límites, registros de fallos y soporte. PO contrasta la provisión de ₡5.000/mes; no se asigna marca ni cuota no documentada. | Documentar configuración y cambiar a otro SMTP compatible tras decisión de costo; repetir verificación/recuperación. Un cambio a API HTTPS requeriría revisar la solución documentada. |
| **Copia externa — R07/R09** | **Proveedor o medio externo por definir**, bajo control de RYC. | Servicio de almacenamiento por suscripción/consumo, si se contrata; acuerdo pendiente. | D4 comprueba cifrado, acceso a claves, independencia del alojamiento, exportación y retención de siete copias diarias/cuatro semanales. Contrastar ₡5.000/mes. Los respaldos nativos no sustituyen la copia externa prevista; revisar su [retención oficial](https://docs.railway.com/enterprise/security). | Descargar/verificar copias y claves en otro medio autorizado, restaurar datos y archivos y comprobar retención antes de cancelar el anterior. |
| **Dominio — R06/R09** | **Registrador y nombre por seleccionar.** | Registro/renovación anual; condiciones pendientes. | D4 comprueba control de DNS, acceso de RYC y renovación; PO contrasta ₡10.000/año. Verificar que el dominio pueda usarse con el alojamiento elegido. | Conservar acceso y configuración DNS; cambiar apuntamientos o tramitar transferencia cuando proceda según las condiciones del registrador. |
| **Calendario — R02/R09** | **FullCalendar Standard**, elegido en Semana 3. | Licencia de software de terceros; Standard utiliza MIT. | D7 verifica que las vistas Mes/Semana/Lista se implementen con los componentes Standard, versiones fijadas y avisos de licencia conservados. La [licencia oficial](https://fullcalendar.io/license) distingue Standard de Premium; no hay licencia Premium presupuestada. | Mantener reglas y datos de visitas en la aplicación y MySQL; sustituir el componente visual si fuera necesario mediante cambio estimado y nueva comprobación de H10. |
| **Canal comercial — R10** | **WhatsApp**, canal ya previsto; número sujeto a confirmación de César. | Uso del servicio bajo sus condiciones; no se prevé contratación de API. | PO confirma número y contenido; D7 comprueba enlace/mensaje en ambos dispositivos. César registra contactos recibidos; el enlace no ofrece garantía de entrega ni guarda una solicitud. | Acordar otro canal con César y mantener contactos, órdenes e historial en el sistema. No depender de la conversación para reconstruir el registro de atención. |

### Monitoreo y actualización de riesgos

1. En cada Planning revisar riesgos abiertos, próximos disparadores, disponibilidad, adquisiciones y acciones del sprint; el dueño propone ajustes sustentados. En la Retrospective revisar eficacia y riesgos nuevos/residuales.
2. Ante un disparador, registrar fecha, hecho observado, H/T, efecto y respuesta. Si el evento ocurre, se registra como problema y se gestiona la contingencia; el riesgo residual se vuelve a valorar por separado.
3. Mantener el seguimiento en las tarjetas y esta sección, con estado, dueño, evidencia, revisión siguiente y motivo del cambio. Registrar una acción completada solo al contar con evidencia; revisar una oportunidad por el beneficio observado.
4. Escalar bloqueos según el Plan de Comunicaciones. R01/R02/R08 conservan prioridad alta después de la respuesta proyectada; no se cierran por redactar el plan.
5. En T104–T105 informar controles comprobados, pendientes, riesgo residual y decisiones de aceptación. Brian y Jeremy mantienen la revisión documental y el historial en Git; los profesionales y resultados del caso se identifican como simulados cuando corresponda.

---

## Semana 9 · Funciones, responsabilidades y equipo del proyecto

> **Fecha lectiva de referencia:** miércoles 11 de noviembre de 2026. Preparación documental: 14 de noviembre de 2026.
>
> **Entregables:** Acta de Sprint Review y Acta de Sprint Retrospective del Sprint 1, con acciones incorporadas al Sprint Backlog 2.

Se aplica la guía de Semana 9, diapositivas 14 y 15 del archivo, numeradas 13 y 14 en el pie. Se representa el cierre del [Sprint 1](#sprint-1-base-técnica-acceso-completo-landing-y-catálogos), del 10 al 23 de septiembre de 2026. Esta fecha pertenece al escenario de desarrollo; no sitúa la clase de Semana 9 en septiembre.

**Alcance de las actas:** son una simulación documental preparada para el ejercicio. Los asistentes, resultados, comentarios y acuerdos siguientes son representados; no acreditan reuniones, respuestas de César, ejecución de software ni revisión humana realizadas. La evidencia real disponible es el expediente y sus cálculos. Los casos de prueba y la aceptación del incremento se suponen para practicar ambos eventos.

### Roles de la simulación

| Persona o código | Función en las actas |
| --- | --- |
| César Rodríguez Corrales — PO | Único Product Owner y dueño de RYC. Expone el objetivo, ordena el backlog y representa las decisiones de producto y aceptación. Participa en Review y Retrospective como miembro del Scrum Team; aporta el rol sin honorarios. |
| Jeremy Rodríguez Esquivel — D7 | Developer. Explica la solución, implementa y revisa componentes y prepara la guía T103 y la evidencia para T104. También es autor académico; no ocupa otro puesto de liderazgo. |
| Brian Rodríguez Pérez — SM | Único Scrum Master. Facilita eventos, ayuda a resolver impedimentos y registra acuerdos y mejoras. No programa ni ejecuta pruebas de QA; la evidencia técnica corresponde a sus ejecutores. También es autor académico. |
| D1–D6 y UX — Developers del caso S1 | Muestran las páginas, componentes y comprobaciones con Jeremy; D4 se ocupa también del despliegue dentro de su trabajo de desarrollo. QA1 y QA2 participan cuando tienen trabajo asignado. |

Los [puestos y dedicaciones](#puestos-experiencia-y-dedicación) identifican a las mismas personas en tareas, reuniones y presupuesto. Brian y Jeremy están dentro del equipo profesional representado, en SM y D7, y no se contabilizan otra vez como asistentes externos. QA1 y QA2 no tienen trabajo asignado en S1 y no se añaden como asistentes de este caso. Preparar estas actas no acredita reuniones ni revisión cruzada realizadas.

### Acta de Sprint Review del Sprint 1

**Fecha representada:** 23/09/2026, al finalizar S1. **Duración supuesta:** 60 minutos, dentro del máximo planificado de 2 h. **Asistentes representados:** César (PO), Brian (SM), Jeremy (D7), D1–D6 y UX. César participa como Product Owner durante el evento y registra las decisiones de producto; Jeremy y los demás Developers explican el incremento. Brian facilita y documenta resultados, acuerdos y su relación con el Product Backlog. Los roles no se contabilizan como personas adicionales.

**Sprint Goal:** Habilitar la Landing, el acceso completo, Mi cuenta y los catálogos de César, con correo y entorno disponibles.

#### Incremento y comprobación de la DoD

Para este caso se supone que las seis historias siguientes se han integrado y cumplen todos sus criterios y la [DoD](#criterios-de-terminación-y-aceptación). Cada fila resume qué se mostraría y qué evidencia sustentaría esa conclusión; no sustituye los criterios completos de Semana 5.

| Historia y puntos | Demostración y evidencia previstas |
| --- | --- |
| H01 — Landing Page · 5 | Contenido y condiciones aprobados en el caso; formulario que prepara WhatsApp sin guardar solicitud, contacto directo y alternativa de copia; uso en celular y computadora. |
| H02 — Inicio de sesión · 5 | Entrada de cliente y César, errores neutros, límite de intentos, cierre y vencimiento por inactividad; solo se ofrecen páginas disponibles en S1. |
| H03 — Crear cuenta · 5 | Campos y duplicados validados, contraseña protegida con Argon2id, UUID y verificación de correo; el registro público crea solo cuentas de cliente. |
| H04 — Recuperar acceso · 5 | Solicitud y cambio de contraseña completos; correo recibido en el entorno supuesto, enlace de un uso y 30 minutos, rechazo de enlaces usados o vencidos. |
| H08 — Mi cuenta · 3 | Copiar ID y editar nombre/teléfono con validaciones; correo e ID de solo lectura, recuperación y cierre de sesión. |
| H11 — Catálogos de César · 5 | Alta, edición y desactivación de plagas/productos sin perder referencias; tarjetas en celular y tablas en computadora mediante T093 — Listados por rol, disponible en S1. |

**Evidencia común esperada:** las 26 tareas de S1 completas, incluidos sus componentes; casos unitarios, de integración y manuales, validaciones, permisos, teclado y adaptación; revisión técnica de otro profesional y documentación de resultados. T101 — Publicación proporciona HTTPS, correo y archivos privados; T100 — Datos de demostración permite recorrer las páginas con información ficticia. Ninguna tarea o evidencia se declara ejecutada realmente en estas actas.

**Resultado representado:** objetivo cumplido y seis historias aceptadas por PO en el caso simulado, con **28 puntos** contados una vez. En S1, César inicia en Catálogos y el cliente en Mi cuenta. Los paneles y páginas de sprints posteriores no se presentan como construidos.

#### Retroalimentación y decisiones sobre el backlog

Los comentarios siguientes representan el punto de vista del rol de César a partir de reglas ya aprobadas; no son respuestas obtenidas de él.

| Observación del caso | Decisión representada de PO |
| --- | --- |
| Contactar a RYC debe seguir siendo posible sin cuenta y abrir WhatsApp no debe guardar una solicitud. | Mantener H01 y sus criterios; no añadir chat ni integración automática de conversaciones. |
| Antes de operar, César necesita clientes, sedes, permisos, cobros y documentos. | Mantener H09 y H12 completas como prioridad de S2, con sus ocho subdivisiones y componentes. |
| Los formularios y documentos deben respetar los permisos de cada cliente y sede. | Conservar los controles previstos; revisar su trazabilidad y preparación mediante las acciones AM01–AM03 de la Retrospective. |

**Cambio al Product Backlog:** no se añaden ni retiran funciones, historias o tareas técnicas. Se mantiene la prioridad de S2 y se incorporan sus tres controles de mejora al Sprint Backlog siguiente. Siguen vigentes **12 historias principales, 16 subdivisiones, 105 tareas y 124 puntos**; tampoco cambian fechas, estimaciones ni presupuesto.

**Avance frente al [Release Plan](#cronograma-de-entregas-release-plan):** el cierre representado coincide con las seis historias y 28 puntos previstos para S1. Quedan **96 puntos por entregar en el escenario**: S2, 42; S3, 28; S4, 18; S5, 8. Estos 96 son trabajo pendiente después del S1 simulado. El [tablero de Semana 7](#vista-del-tablero) conserva su carga inicial de seis tarjetas Por hacer y cero puntos terminados; esta acta describe otro momento del caso y no registra desarrollo real.

### Acta de Sprint Retrospective del Sprint 1

**Fecha representada:** 23/09/2026, después de la Review. **Duración supuesta:** 45 minutos. **Asistentes representados del Scrum Team:** César (PO), Brian (SM), Jeremy (D7), D1–D6 y UX. Brian facilita y documenta las mejoras; Jeremy comprueba su trazabilidad y su incorporación al Sprint Backlog 2 con el equipo. César participa también como PO. **Formato:** Empezar, dejar de hacer y continuar (Start/Stop/Continue). Se examina el proceso sin atribuir culpas personales.

#### Observaciones y seguimiento anterior

Las observaciones se basan en la planificación documentada y en el caso supuesto de la Review; no describen incidencias de programación observadas.

| Enfoque | Observación y evidencia del expediente |
| --- | --- |
| Continuar — qué funciona | La lista de S1 vincula seis historias completas con 26 tareas y componentes disponibles. La DoD exige integración, revisión, permisos y uso en ambos dispositivos antes de aceptar páginas. |
| Dejar de hacer — qué debe evitarse | Una explicación o previsión de prueba no acredita ejecución. El tablero inicial conserva cero terminados; al informar avances hay que indicar fecha, evidencia y si el resultado es supuesto. |
| Empezar — qué falta reforzar | Antes de cada Review debe comprobarse en una sola revisión que tareas, componentes, decisiones y evidencia corresponden al sprint. Las estimaciones y el registro de decisiones ofrecen la base para ese control. |

**Acciones del sprint anterior:** no aplica; este es el primer ciclo representado. No se inventan acuerdos ni resultados previos.

#### Acciones de mejora para el Sprint 2

Las fechas son compromisos del **escenario S2, del 24/09 al 07/10/2026**. Las tres acciones quedan **Por hacer** y se incorporan expresamente al [Sprint Backlog 2](#sprint-2-clientes-cobros-y-documentos-completos); no son tareas técnicas T nuevas ni historias adicionales.

| Acción | Responsable | Fecha límite del escenario | Comprobación de cumplimiento |
| --- | --- | --- | --- |
| AM01 — Revisar la disponibilidad de componentes antes de iniciar H09 y H12. Contrastar tareas previas, bloques y reutilización. | Jeremy (D7) | 24/09/2026, en Planning de S2. | Lista de ambas historias con todos sus componentes, sprint y dependencias; ningún componente necesario queda previsto después de la aceptación. Registrar cualquier bloqueo. |
| AM02 — Registrar las decisiones de negocio de S2 y sus dudas con referencias H/T. Distinguir regla aprobada, supuesto y consulta pendiente. | César (PO) | 25/09/2026 para el registro inicial; mantenerlo durante S2. | Cada decisión identifica origen, fecha, estado y efecto; los permisos por sede y el dinero confirmado conservan sus reglas. Una consulta sin respuesta sigue pendiente. |
| AM03 — Revisar la evidencia y el estado de cada historia antes de la Review de S2. Separar resultados simulados, comprobaciones reales y pendientes. | Brian (SM), con evidencia de los ejecutores técnicos | 07/10/2026, antes de la Review de S2. | H09 y H12 tienen estado, criterios, componentes y evidencia identificada; PO puede justificar aceptación o rechazo sin declarar pruebas ni aprobaciones inexistentes. |

**Seguimiento:** SM comprueba estas tres acciones al preparar la Retrospective de S2. Una acción solo se cierra con su evidencia; si sigue pendiente, se explica el impedimento y se conserva su responsable. Son controles de planificación, calidad y coordinación dentro de las tareas y bolsas existentes; no se suman otra vez horas, puntos ni costos. La Review inspecciona el producto; la Retrospective mejora cómo se planifica y revisa el trabajo.

---

## Semana 10 · Liderazgo, toma de decisiones y manejo de conflictos

> **Fecha lectiva de referencia:** miércoles 18 de noviembre de 2026.
>
> **Entregables de la Fase 3:** Registro de Solicitudes de Cambio y Working Agreements de RYC.

La Fase 3 aplica la guía de las diapositivas 15 y 16 del archivo de Semana 10, numeradas 14 y 15 al pie. El registro permite decidir sobre cambios de producto con su impacto a la vista. Los acuerdos definen cómo el equipo del escenario comunica decisiones, resuelve desacuerdos y comprueba la calidad. Los dos casos y la evaluación de los acuerdos se desarrollan a partir del Word corregido de la actividad.

### Registro de Solicitudes de Cambio

#### Flujo de gestión de cambios

1. **Solicitud.** Clientes, otras personas interesadas o integrantes del equipo pueden plantear una necesidad ante César (PO), quien también puede proponer cambios del negocio. SM facilita su registro. Brian documenta ID, fecha, solicitante, descripción, justificación y referencias H/T. Jeremy comprueba su trazabilidad con el alcance y los compromisos.
2. **Evaluación.** Los Developers identifican las historias, tareas, dependencias y controles de calidad afectados y estiman el esfuerzo. César (PO) evalúa valor, alcance, efecto en el [Release Plan](#cronograma-de-entregas-release-plan) y costo con apoyo técnico, y aporta las reglas del negocio. SM facilita la revisión y coordina impedimentos. Se revisan seguridad y [riesgos de Semana 8](#matriz-de-riesgos). Cualquier cifra aún sin sustento queda pendiente de estimación.
3. **Decisión.** PO decide aprobar, diferir o rechazar y registra la justificación con el responsable y, cuando corresponda, el sprint previsto. PO incorpora y ordena los cambios aprobados en el [Product Backlog](#product-backlog-priorizado) con criterios de aceptación y referencias. PO y Developers revisan dependencias, capacidad, presupuesto y DoD antes de seleccionarlos para un Sprint Backlog.
4. **Protección del Sprint Goal.** Las peticiones durante un sprint se registran y se evalúan para refinamiento. Si la necesidad es urgente, PO y Developers solo acuerdan un ajuste cuando el Sprint Goal y la DoD se pueden preservar, indicando qué trabajo se sustituiría y verificando capacidad e impacto. Si eso no es posible, la solicitud queda para una decisión posterior con su estado documentado.
5. **Comunicación y seguimiento.** PO comunica la decisión y su efecto a los interesados según el [Plan de Comunicaciones](#plan-de-comunicaciones) y la lleva a la Sprint Review cuando corresponda. Brian registra fecha, fundamento, estado y referencias en el expediente. Jeremy comprueba que las decisiones aprobadas se reflejen en los apartados afectados. Una consulta pendiente de César conserva ese estado hasta recibir respuesta.

#### Solicitudes registradas

Los solicitantes y las decisiones corresponden a casos simulados con fecha de referencia de la actividad.

| Campo | CR-01 · Exportación administrativa del historial de servicios a Excel para César | CR-02 · Recordatorios automáticos de fumigaciones mediante WhatsApp |
| --- | --- | --- |
| Fecha y solicitante simulado | 18/11/2026 · Propietario de RYC. | 18/11/2026 · Un cliente particular de RYC. |
| Descripción y justificación | Permitir que César exporte a Excel el historial de servicios, visitas y tratamientos desde el área administrativa de RYC, con filtros por cliente y fecha para consulta operativa. | Enviar avisos automáticos de próximas visitas para facilitar su coordinación. |
| Alcance | Añade una exportación tabular en la [Administración de César](#administración-de-césar). El [historial del cliente](#historial-de-servicios-del-cliente) es una vista de consulta de las atenciones autorizadas en el portal. Las [descargas vigentes](#documentos-y-descargas-del-cliente) entregan comprobantes y documentos individuales de la atención. | Añade reglas de envío programado e integración de mensajería. La [Landing](#landing-page-y-contacto-por-whatsapp) prepara mensajes y el contacto previsto se gestiona manualmente. |
| Tiempo y costo | Requiere diseño de columnas y filtros, implementación y pruebas de integridad y permisos. Esfuerzo y costo pendientes de estimación. | Requiere diseño de reglas, integración, pruebas de entrega y operación continua. Deben evaluarse tarifas externas, consumo, soporte y mantenimiento. Esfuerzo y costo pendientes de estimación. |
| Seguridad, calidad y riesgos | Una exportación puede exponer información de otros clientes o sedes, especialmente si se comparte fuera de la aplicación. Habría que comprobar permisos por sede, minimización de datos, exactitud de filtros y custodia de archivos, conforme al control de aislamiento R03. | Habría que verificar consentimiento y revocación, minimizar datos personales y proteger credenciales. Una reprogramación, un número incorrecto o un reintento pueden producir avisos erróneos o duplicados. Hay riesgo de fallos de entrega y dependencia del proveedor. |
| Responsable y decisión simulada | PO, con evaluación de Developers. **Diferida para una versión futura** porque el cierre de las funciones comprometidas no depende de la exportación. | PO, con evaluación de Developers. **Rechazada para el alcance actual** por la integración, el mantenimiento y los riesgos adicionales de privacidad y entrega. |
| Sprint de incorporación | Ninguno de S1–S5. Queda en el registro para una evaluación futura fuera del Product Backlog vigente. | Ninguno de S1–S5. Queda en el registro como solicitud rechazada para el alcance vigente. |

### Working Agreements

Los acuerdos se documentan en la Semana 10 del curso. En el escenario profesional se aplican desde S1 y se revisan al cierre de cada uno de los cinco sprints, según la [DoD y los criterios de aceptación](#criterios-de-terminación-y-aceptación), los [Sprint Backlogs](#sprints-y-sprint-backlogs) y los canales de Semana 7. Brian y Jeremy dan seguimiento documental como autores y desde sus [roles SM y D7](#roles-de-la-simulación).

| ID | Tema | Acuerdo verificable |
| --- | --- | --- |
| WA-01 | Comunicación y decisiones | Registrar el mismo día las decisiones, los cambios y los bloqueos en el expediente o la tarjeta que corresponda, con fecha, responsable y referencias H/T. Resumir en el expediente las conversaciones que cambien requisitos o compromisos. |
| WA-02 | Daily y ausencias | Participar en el Daily de hasta 15 minutos cuando haya trabajo activo. Si un integrante no puede asistir, avisa al equipo y deja en el tablero su avance, siguiente paso y bloqueos en la misma jornada. SM consulta en privado ante ausencias repetidas. |
| WA-03 | Impedimentos | Registrar el bloqueo en la tarjeta el mismo día, con causa, impacto y siguiente acción. Avisar a SM y escalar si sigue abierto tras un día hábil, según el Plan de Comunicaciones. Comunicar en la misma jornada cualquier amenaza a la DoD, el presupuesto o el cierre. |
| WA-04 | Definition of Done | Antes de mover una historia a Hecho, comprobar criterios de aceptación, integración, pruebas, permisos y demás requisitos de la DoD. Adjuntar a la tarjeta la evidencia y el resultado de la revisión. |
| WA-05 | Revisión técnica | Otro Developer revisa cada cambio de código antes de integrarlo. Registrar el revisor y su visto bueno tras resolver las observaciones que impiden integrar, según la DoD. |
| WA-06 | Responsabilidades Scrum | Registrar quién resolvió cada decisión. PO responde por valor y prioridad, los Developers deciden la solución técnica y responden por la calidad, y SM facilita el proceso y da seguimiento a impedimentos. |
| WA-07 | Resolución colaborativa | Exponer el desacuerdo con hechos observables, criterios verificables y su efecto en el Sprint Goal. Escuchar las alternativas y registrar la opción acordada. SM facilita el diálogo en un día hábil del escenario cuando haga falta. |
| WA-08 | Escalamiento | Si el diálogo no resuelve el desacuerdo, SM canaliza los temas técnicos a Developers con apoyo de D7 y los de alcance o prioridad a PO. Registrar alternativas y responsable. Si falta una decisión de César (PO), conservar la decisión pendiente y avanzar solo en trabajo independiente autorizado. |
| WA-09 | Control de cambios | Registrar una solicitud con ID y evaluar su impacto antes de modificar alcance, plazo o costo. PO deja constancia de la decisión y todo ajuste de sprint se acuerda con Developers protegiendo el Sprint Goal. |
| WA-10 | Mejora continua | Revisar los acuerdos en cada Retrospective prevista y registrar de una a tres mejoras con responsable, fecha y evidencia esperada. En la siguiente Retrospective, comprobar su estado y documentar los impedimentos abiertos. |

#### Evaluación mediante puño de cinco

Cada persona expresa simultáneamente su apoyo de 0 a 5. Una valoración de 0 o 1 requiere discutir la objeción y preguntar qué permitiría aumentar el apoyo. Un 2 deja la decisión abierta a discusión. Con al menos 3 de todas las personas, el acuerdo puede cerrarse en el escenario.

Las puntuaciones representan únicamente el apoyo supuesto de Jeremy (D7) y Brian (SM). No acreditan una votación de los otros integrantes ni la aprobación real de César (PO). La revisión y conformidad de los autores sobre el expediente siguen pendientes; aplicar los acuerdos al Scrum Team requeriría el apoyo de todos sus miembros.

| Acuerdo | Brian (SM) | Jeremy (D7) | Resultado de los dos roles en el caso |
|---|---:|---:|---|
| WA-01 | 5 | 5 | Aprobado (simulado) |
| WA-02 | 4 | 4 | Aprobado (simulado) |
| WA-03 | 5 | 4 | Aprobado (simulado) |
| WA-04 | 5 | 5 | Aprobado (simulado) |
| WA-05 | 4 | 5 | Aprobado (simulado) |
| WA-06 | 5 | 5 | Aprobado (simulado) |
| WA-07 | 5 | 4 | Aprobado (simulado) |
| WA-08 | 4 | 4 | Aprobado (simulado) |
| WA-09 | 5 | 5 | Aprobado (simulado) |
| WA-10 | 4 | 5 | Aprobado (simulado) |

WA-01, WA-04, WA-06 y WA-09 obtienen 5 de ambos en el caso porque fijan cómo rastrear decisiones, qué evidencia exige Hecho, quién decide y cómo se protege la planificación ante cambios. Los demás reciben 4 o 5 porque hacen verificables la comunicación de ausencias, el seguimiento de bloqueos, la revisión entre pares, el escalamiento y la mejora continua, con compromisos que requieren coordinación sostenida.

#### Seguimiento de los acuerdos

En las Retrospectives previstas, SM facilitaría la revisión de tarjetas con impedimentos y ausencias, decisiones con referencias, comprobaciones de la DoD y revisiones técnicas, y solicitudes CR con su resolución. El equipo contrastaría esas evidencias con los acuerdos y seleccionaría de una a tres mejoras para el Sprint Backlog siguiente. Jeremy seguiría los compromisos y Brian documentaría cada acuerdo revisado, la acción, su responsable, fecha y comprobación.

La [Retrospective de S1 de Semana 9](#acta-de-sprint-retrospective-del-sprint-1) sirve como referencia para ese seguimiento con AM01–AM03. Sus resultados pertenecen al cierre simulado de S1.
