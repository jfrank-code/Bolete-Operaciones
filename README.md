# Bolete · Operaciones

## Contexto compartido, decisiones revisables y control humano

**Prototipo navegable construido en Lovable para el reto Mycelium · No code.**

| Dato | Descripción |
| --- | --- |
| Participante | Frank Eusebio |
| Área elegida | Operaciones |
| Empresa del escenario | Andina Alimentos, ficticia |
| Persona protagonista | Diego, responsable de Operaciones |
| Herramienta de construcción | Lovable, con generación de código y asistencia de IA |
| Entregable | Aplicación web interactiva y documentación de sus flujos y arquitectura |
| Demo | [Abrir Bolete · Operaciones](https://ordena-aprueba-inventario.lovable.app) |
| Estado | Prototipo de experiencia; no sistema empresarial de producción |

> **Transparencia:** los nombres, pedidos, contactos, cifras y fuentes de la empresa son ficticios. Las consultas utilizan datos de ejemplo y reglas locales. No hay conexión real con Gmail, WhatsApp, Drive, Calendar, AI Brain Starter ni un modelo de lenguaje. Las aprobaciones no envían mensajes, ejecutan pagos ni realizan compras externas.

La dirección anterior es la URL publicada del proyecto. Modificar el código y publicar la aplicación son acciones diferentes: hay que volver a publicar para actualizar esa URL. Esta documentación no certifica una comprobación actual de la versión desplegada.

---

## Índice

1. [Resumen ejecutivo](#1-resumen-ejecutivo)
2. [Problema, usuario y propuesta](#2-problema-usuario-y-propuesta)
3. [Construcción no-code y alcance real](#3-construcción-no-code-y-alcance-real)
4. [Las cuatro pantallas iniciales](#4-las-cuatro-pantallas-iniciales)
5. [Pantallas de trabajo](#5-pantallas-de-trabajo)
6. [Tres casos de uso prioritarios](#6-tres-casos-de-uso-prioritarios)
7. [Flujos complementarios](#7-flujos-complementarios)
8. [Preguntas para probar](#8-preguntas-para-probar)
9. [Arquitectura implementada](#9-arquitectura-implementada)
10. [Organización del código](#10-organización-del-código)
11. [Datos y estado](#11-datos-y-estado)
12. [Cómo responde el motor de consultas](#12-cómo-responde-el-motor-de-consultas)
13. [Aprobaciones, accesos y trazabilidad](#13-aprobaciones-accesos-y-trazabilidad)
14. [Diseño e interacción](#14-diseño-e-interacción)
15. [Instalación y comandos](#15-instalación-y-comandos)
16. [Pruebas y verificación](#16-pruebas-y-verificación)
17. [Correspondencia con el reto](#17-correspondencia-con-el-reto)
18. [Guion de demostración](#18-guion-de-demostración)
19. [Evolución a un producto real](#19-evolución-a-un-producto-real)
20. [Relación con AI Brain Starter](#20-relación-con-ai-brain-starter)
21. [Publicación del repositorio y entrega](#21-publicación-del-repositorio-y-entrega)
22. [Limitaciones y evaluación futura](#22-limitaciones-y-evaluación-futura)
23. [Preguntas del jurado](#23-preguntas-del-jurado)

---

## 1. Resumen ejecutivo

Bolete representa un asistente especializado en Operaciones dentro del concepto Mycelium: una organización que comparte contexto, utiliza asistentes con responsabilidades concretas y delimita el acceso a la información.

La demostración sigue a Diego desde su primera entrada hasta una decisión operativa. Puede entender qué pedidos requieren seguimiento, revisar el contexto, encontrar a la persona adecuada, preparar una acción y aprobarla. La propuesta no termina en un panel de indicadores ni en un chat aislado; conecta ambos con un proceso de decisión.

**Recorrido central:**

```text
Pregunta → contexto y fuentes → propuesta → revisión humana → resultado registrado
```

El prototipo responde a dos preguntas del reto:

- **¿Cómo empieza?** Entrevista inicial, mapa de fuentes, organización del contexto y primer día.
- **¿Para qué se usa diariamente?** Priorización de entregas, revisión de inventario y recuperación de compromisos entre áreas.

La decisión de alcance es explícita: demostrar una experiencia autocontenida y coherente antes de construir integraciones empresariales. Esto permite al jurado probarla sin cuentas externas ni credenciales.

**Se demuestra:** interacción, reglas locales, continuidad del escenario, aprobación humana y límites de información en casos específicos.

**No se demuestra:** precisión de una IA, consultas de fuentes reales, seguridad empresarial ni resultados medidos de ahorro o impacto.

## 2. Problema, usuario y propuesta

### 2.1 Problema operativo

La información para coordinar una entrega puede estar repartida entre un mensaje del transportista, un correo del proveedor, una hoja de inventario y una promesa de Ventas. Para responder una pregunta aparentemente simple, el responsable de Operaciones puede tener que consultar varios lugares y personas.

Un panel muestra estados, pero no siempre explica qué se prometió, qué evidencia existe o quién puede destrabar el problema. Un chat sin contexto puede redactar una respuesta, pero no necesariamente respaldarla ni convertirla en una acción segura.

### 2.2 Persona protagonista

| Aspecto | Diego |
| --- | --- |
| Responsabilidad | Coordinar pedidos, inventario y entregas |
| Decisiones frecuentes | Qué pedido priorizar y qué producto reponer |
| Interlocutores | Transportistas, proveedores y Ventas |
| Dificultad | Contexto fragmentado y seguimiento manual |
| Necesidad | Respuesta útil, evidencia y siguiente paso revisable |
| Límite | No necesita ver toda la información financiera o laboral |

### 2.3 Cinco principios de la solución

1. **Especialización:** Bolete trabaja sobre Operaciones, no sobre cualquier tarea.
2. **Contexto visible:** las respuestas documentadas presentan referencias de fuente.
3. **Límites reconocibles:** desconocer un dato no es lo mismo que no tener permiso para verlo.
4. **Control humano:** los mensajes y reportes se representan como borradores revisables.
5. **Trazabilidad:** el Registro muestra acciones, permisos y aprobadores de los flujos implementados.

### 2.4 Los asistentes del escenario

- **Bolete:** contexto y acciones de Operaciones.
- **Reishi:** propuestas y contexto relacionados con Finanzas.
- **Amanita:** registro de actividad y decisiones.

Estos nombres representan responsabilidades del producto. No son agentes autónomos ejecutándose en segundo plano: hoy son contenido de interfaz y funciones deterministas.

### 2.5 Hipótesis de valor

Que Diego pase de «¿qué está pasando?» a «¿qué hacemos ahora?» con menos búsqueda manual y sin perder el control de lo que se comunica. Es una hipótesis para validar, no un ahorro demostrado.

## 3. Construcción no-code y alcance real

### 3.1 ¿Se hizo con herramientas no-code?

**Sí: se utilizó Lovable para construir y refinar el prototipo mediante instrucciones en lenguaje natural y asistencia de IA.** El resultado exportable sí contiene código: React, TypeScript, componentes, estilos y pruebas.

La descripción precisa es «prototipo construido con Lovable para el reto no-code», no «aplicación sin código en su interior». La IA utilizada para construir una aplicación tampoco implica que sus consultas empresariales ejecuten IA.

### 3.2 Alcance de las capacidades

| Capacidad | Estado | Qué significa |
| --- | --- | --- |
| Presentación inicial | Implementada | Expone la propuesta y permite iniciar o entrar directamente a la demo |
| Entrevista | Interactiva | Recoge opciones dentro del onboarding |
| Mapa de fuentes | Simulado | Los interruptores cambian la representación, no servicios externos |
| Organización del cerebro | Representada | Progreso y cifras de ejemplo, sin ingesta real |
| Primer día personalizado | Parcial | Cambia el texto; no reorganiza el panel posterior |
| Consulta de pedidos, contactos y productos | Implementada | Coincidencias sobre datos ficticios |
| Casos de riesgos, inventario y compromisos | Implementados | Escenarios preparados con continuidad de acciones |
| Borradores y aprobación | Implementados en memoria | Cambian la demo, no ejecutan acciones externas |
| Compartición entre áreas | Simulada | No equivale a permisos seguros del servidor |
| Ronda de la mañana | Implementada | Rutina manual, no ejecución programada |
| Nota escrita | Implementada | Relaciona un identificador de pedido conocido |
| Voz y foto | Ejemplos preparados | Sin grabación, transcripción automática ni OCR real |
| Registro | Implementado en memoria | No persistente ni inalterable |
| Autenticación y multiusuario | No implementados | Las personas del escenario son ficticias |
| Base de datos empresarial | No conectada | Los cambios desaparecen al recargar |
| Gmail, WhatsApp, Drive y Calendar | No conectados | Son etiquetas de contexto de ejemplo |
| AI Brain Starter y modelo de lenguaje | No integrados | No participan en las consultas |

### 3.3 Interpretación de los indicadores

La interfaz representa una empresa mayor que el detalle cargado. Por ejemplo, presenta **47 pedidos activos**, mientras que el conjunto compartido contiene **20 pedidos detallados**. Las cifras de proveedores, clientes, mensajes leídos y aprendizaje también son ilustrativas: no equivalen a agregaciones de todos los registros cargados.

No se deben presentar como estadísticas reales, conteos de una ingesta o resultados medidos.

## 4. Las cuatro pantallas iniciales

La experiencia abre una presentación, continúa con el onboarding y después permite trabajar en la aplicación. Las cuatro pantallas representan la primera configuración; no son pasos que una empresa deba repetir todas las mañanas.

### 4.1 Entrevista

Bolete pregunta:

- Qué rol tiene la persona.
- Qué tareas consumen más tiempo.
- Qué decide cada día.
- Con quién conversa más.

**Propósito:** entender el trabajo antes de ofrecer asistencia genérica.

**Implementación actual:** selecciones con controles; algunas elecciones cambian la explicación de «Tu primer día». No se entrena una IA, no se guarda un perfil permanente y no se modifica la organización del panel.

### 4.2 Mapa de fuentes

Presenta WhatsApp para transportistas, Gmail para proveedores, Drive para inventarios, Calendar para entregas y notas/fotos como fuente adicional.

**Propósito:** establecer dónde vive la información y qué acceso sería necesario.

**Implementación actual:** los interruptores cambian el mapa y el contador del onboarding. No autorizan cuentas externas ni filtran las consultas posteriores. La selección permanece dentro de este paso y no es una política de acceso empresarial.

### 4.3 El cerebro aprende

Presenta proveedores, transportistas, clientes y pedidos como contexto organizado.

**Propósito:** comunicar qué información quedó preparada antes de trabajar.

**Implementación actual:** muestra un progreso y métricas ficticias. No descarga, indexa ni analiza documentos; tampoco ejecuta aprendizaje de un modelo.

### 4.4 Tu primer día

Presenta una primera prioridad, cinco pedidos en riesgo y tres borradores pendientes en el escenario inicial.

**Propósito:** convertir la configuración en una oportunidad concreta de acción.

**Implementación actual:** adapta el texto según elecciones previas y permite entrar a «Hoy». El panel posterior mantiene su escenario compartido de ejemplo.

## 5. Pantallas de trabajo

| Pantalla | Pregunta central | Interacciones |
| --- | --- | --- |
| **Hoy** | ¿Qué requiere mi atención? | Resumen, tareas, casos y ronda de la mañana |
| **Pregúntale** | ¿Qué necesito saber para decidir? | Preguntas escritas, sugerencias, respuestas y acciones |
| **Pedidos** | ¿Qué pasa con este pedido? | Búsqueda, filtros y detalle |
| **Inventario** | ¿Qué existencias necesitan revisión? | Cantidades, cobertura y reabastecimiento |
| **Contactos** | ¿Con quién hablo? | Clientes, proveedores, transportistas y borradores |
| **Bandeja** | ¿Qué espera mi aprobación? | Revisar, editar, aprobar y descartar |
| **Accesos** | ¿Qué comparte cada área? | Visibilidad y solicitudes simuladas |
| **Registro** | ¿Qué se hizo y quién decidió? | Acción, hora, asistente, permiso, aprobador y resultado |

La búsqueda global localiza pedidos y contactos de ejemplo. «Recorrido» permite saltar a los casos preparados. «Reiniciar demo» restablece el escenario y vuelve a la presentación.

## 6. Tres casos de uso prioritarios

### 6.1 Priorizar pedidos en riesgo

**Pregunta:** «¿Qué pedidos pueden llegar tarde y con quién hablo?»

**Necesidad:** saber qué entregas requieren seguimiento y quién puede ayudar.

**Flujo:**

1. Diego abre «Pregúntale» o elige el caso desde «Recorrido».
2. Bolete presenta los pedidos de riesgo y su contexto de ejemplo.
3. Diego revisa referencias y contactos disponibles.
4. Encuentra el borrador para confirmar la salida de AL-1042 y AL-1055.
5. Puede editarlo, aprobarlo o descartarlo.
6. La aprobación retira el borrador y registra una actividad atribuida a Diego.
7. El contador simplificado cambia de cinco a cuatro riesgos.

**Continuidad:** también puede preparar un reporte de entregas en riesgo dirigido a Laura. Este queda en la Bandeja hasta su aprobación.

**Límite:** aprobar el seguimiento no demuestra que un transportista haya confirmado ni que se haya resuelto un riesgo real. El cambio de contador es una simplificación del prototipo y no actualiza por sí solo todos los estados de la lista maestra de pedidos.

### 6.2 Revisar reabastecimiento

**Pregunta:** «¿Qué productos se agotan en dos semanas?»

**Necesidad:** detectar coberturas cortas antes de que afecten los pedidos.

**Flujo:**

1. Diego consulta el caso de inventario.
2. La respuesta destaca los productos de ejemplo con cobertura de hasta 14 días.
3. Revisa cantidades y contexto de proveedor.
4. Encuentra una orden sugerida de **120 sacos de harina de trigo**.
5. La revisa en la Bandeja y decide si la aprueba.
6. La demo conserva la aprobación y registra la decisión.

**Límite:** los días son valores precargados, no una predicción calculada desde ventas reales. La aprobación no realiza un pago, no emite una orden fuera de la aplicación ni aumenta las existencias.

### 6.3 Recuperar compromisos entre áreas

**Pregunta:** «¿Qué le prometimos a Hotel Casa Verde sobre entregas?»

**Necesidad:** conocer el compromiso comercial antes de coordinar una respuesta operativa.

**Flujo:**

1. Diego consulta el compromiso del cliente.
2. La respuesta presenta el contexto preparado entre Ventas y Operaciones.
3. Puede continuar hacia pedidos, contactos y borradores disponibles.
4. Si pregunta por el margen, encuentra el límite de acceso de Finanzas.

**Límite:** el cruce es un escenario representado, no una consulta simultánea a varias aplicaciones. La respuesta de compromisos está preparada y no constituye un motor general de autorización por documento o campo.

## 7. Flujos complementarios

### 7.1 Solicitud de acceso al margen

```text
Dato restringido
    ↓
Preparar solicitud a Martín
    ↓
Borrador en Bandeja; el dato sigue restringido
    ↓
Diego aprueba la solicitud
    ↓
Estado solicitado; todavía no se comparte
    ↓
El usuario simula la decisión de Martín en Accesos
    ↓
Estado compartido; se muestra el dato de ejemplo
```

Son dos decisiones diferentes: aprobar la solicitud y compartir el dato. No existe inicio de sesión como Martín; su decisión se simula en la misma experiencia. La nómina está bloqueada para solicitudes.

### 7.2 Ronda de la mañana

1. Diego inicia la rutina en «Hoy».
2. Revisa el recorrido de pedidos, inventario y borradores.
3. La rutina prepara su resumen y añade una actividad.
4. La finalización se registra una sola vez por sesión.
5. No envía mensajes ni crea compras automáticamente.

Es una rutina iniciada por el usuario, no un proceso programado para ejecutarse a una hora concreta.

### 7.3 Nota de bodega

1. Abrir «Nota de bodega».
2. Elegir un ejemplo de voz/foto o introducir texto.
3. Para una nota escrita, buscar un identificador como `AL-1042`.
4. Si existe, crear un borrador con el contexto del pedido.
5. Si no hay relación, advertir que no se encontró un pedido.
6. Registrar la captura y dejar el borrador en la Bandeja.
7. Revisar antes de aprobar.

Los ejemplos de voz y foto contienen texto preparado. No hay procesamiento real de audio o imágenes. Aprobar un borrador que describe una actualización tampoco equivale a modificar un sistema logístico real.

### 7.4 Reporte desde una respuesta

La función toma los riesgos pendientes según el estado simplificado, prepara un reporte para Laura y conserva referencias de los pedidos incluidos. No crea un duplicado mientras exista el borrador con el mismo identificador.

La aprobación representa el envío en el Registro; no genera un correo externo ni un archivo compartido en otra aplicación.

### 7.5 Contacto y seguimiento

Desde la ficha de un contacto se puede preparar un mensaje con el compromiso de ejemplo. Se añade como borrador y debe revisarse. La creación desde un contacto no registra en ese paso una actividad de preparación; sí se registra después su aprobación o descarte.

## 8. Preguntas para probar

| Pregunta | Resultado esperado |
| --- | --- |
| ¿Qué pedidos pueden llegar tarde y con quién hablo? | Caso guiado de riesgos |
| ¿Qué productos se agotan en dos semanas? | Caso guiado de inventario |
| ¿Qué le prometimos a Hotel Casa Verde sobre entregas? | Compromiso preparado entre áreas |
| ¿Qué margen nos deja Hotel Casa Verde? | Restricción hasta compartir el dato |
| ¿En qué va AL-1042 y con quién hablo? | Pedido conocido, fuente y transportista disponible |
| ¿En qué va AL-1047? | Contexto de un pedido existente |
| ¿Quién es el contacto de Molinos del Valle? | Contacto de ejemplo |
| ¿Cuánta harina queda? | Productos reconocidos por la palabra harina |
| ¿En qué va AL-9999? | Pedido no encontrado |
| ¿Cuánto vendimos en 2019? | Información no encontrada |

Cuando no existe una coincidencia válida:

> No encontré esto en el cerebro. ¿Quieres conectar otra fuente?

La invitación a conectar expresa el producto futuro; no inicia una integración real.

**No se debe utilizar «¿Cuántas ventas se hicieron hoy?» como demostración de una capacidad existente.** No hay un registro transaccional de ventas ni una definición implementada de venta. Recuperar el contexto de un cliente no equivale a calcular sus ventas.

## 9. Arquitectura implementada

### 9.1 Diagrama general

```text
Navegador
   │
   ▼
TanStack Start + TanStack Router
   │
   └── Ruta de contenido: /
         │
         ▼
      BoleteApp
         ├── Etapa: presentación
         ├── Etapa: onboarding
         └── Etapa: aplicación
               ├── Hoy / Pregúntale / Pedidos / Inventario
               ├── Contactos / Bandeja / Accesos / Registro
               ├── DemoState: estado en memoria
               ├── demo-state.ts: consultas y transiciones
               └── mock.ts: datos compartidos de ejemplo

Sin base de datos empresarial, conectores ni llamadas a modelos de IA.
```

### 9.2 Una ruta, varias etapas

`BoleteApp` controla:

- `stage`: `landing`, `onboarding` o `app`.
- `view`: la sección de trabajo activa.

Las secciones no tienen URLs independientes. Esta decisión facilita un escenario compartido y su reinicio. A cambio, no ofrece enlaces directos por pantalla ni un historial de navegador para todas las transiciones internas.

### 9.3 Separación de responsabilidades

| Capa | Responsabilidad |
| --- | --- |
| Interfaz | Presentar estado y recoger acciones |
| Orquestación | Conectar vistas con transiciones en `BoleteApp` |
| Reglas del prototipo | Consultas y funciones de cambio de estado en `demo-state.ts` |
| Datos de ejemplo | Pedidos, contactos, inventario, borradores y acceso en `mock.ts` |
| Pruebas | Verificar reglas y resultados concretos |

Las transiciones devuelven nuevos objetos de estado; no ejecutan servicios externos. Algunas acciones auxiliares de interfaz viven directamente en el componente principal.

### 9.4 Sin persistencia empresarial

Los cambios viven en memoria de React, no en una base de datos ni en un historial de negocio guardado en almacenamiento local. Recargar o reiniciar descarta las decisiones del escenario. No hay sincronización entre dispositivos o usuarios.

El framework sí tiene infraestructura de alojamiento y renderizado. «Sin backend empresarial» no significa que la web carezca de servidor técnico para servir la aplicación.

### 9.5 Tecnologías

| Tecnología | Función |
| --- | --- |
| Lovable | Construcción e iteración asistida |
| React 19 | Interfaz y estado |
| TypeScript | Tipos del dominio |
| TanStack Start v1 | Estructura y renderizado web |
| TanStack Router | Ruta raíz y metadatos |
| TanStack Query | Infraestructura del proyecto; no implica consultas empresariales reales |
| Vite | Desarrollo y empaquetado |
| Tailwind CSS v4 | Estilos y tokens |
| Radix UI / shadcn | Controles reutilizables |
| Framer Motion | Transiciones y animaciones |
| Lucide | Iconografía |
| Vitest / Testing Library | Pruebas |

Las versiones efectivas están en `package.json` y el archivo de bloqueo. Tener una dependencia instalada no demuestra una integración externa.

## 10. Organización del código

```text
src/
├── routes/
│   ├── __root.tsx              # Documento y estructura raíz
│   └── index.tsx               # Entrada / y metadatos de Bolete
├── components/
│   ├── bolete/
│   │   ├── BoleteApp.tsx       # Etapas, navegación y estado compartido
│   │   ├── landing.tsx         # Presentación
│   │   ├── onboarding.tsx      # Cuatro pasos iniciales
│   │   ├── screens.tsx         # Vistas, respuestas y detalles
│   │   ├── access.tsx          # Accesos entre áreas
│   │   ├── interactive.tsx     # Ronda y notas
│   │   └── ui.tsx              # Elementos visuales compartidos
│   └── ui/                    # Controles del sistema de diseño
├── data/
│   └── mock.ts                 # Datos ficticios compartidos
├── lib/
│   ├── demo-state.ts           # Consultas y transiciones
│   └── utils.ts                # Utilidades
├── test/
│   ├── demo-state.test.ts      # Reglas y consultas
│   ├── app-routing.test.tsx    # Comprobación de ruta /
│   └── setup.ts                # Entorno de pruebas
├── router.tsx                  # Configuración del router
├── start.ts                    # Infraestructura de TanStack Start
├── server.ts                   # Renderizado y manejo de fallos
└── styles.css                  # Tokens, temas y estilos

README.md                       # Documentación de entrega
AGENTS.md                       # Reglas de arquitectura
roadmap.md                      # Lista de trabajo del prototipo
package.json                    # Dependencias y comandos
vitest.config.ts                # Configuración de pruebas
```

El árbol muestra los archivos relevantes, no todos los auxiliares. `src/routeTree.gen.ts` se genera automáticamente y no debe editarse a mano.

## 11. Datos y estado

### 11.1 Entidades

| Entidad | Información representada |
| --- | --- |
| Pedido | Identificador, cliente, producto, cantidad, fecha, estado, motivo, contexto, transportista y fuente |
| Contacto | Persona, empresa, rol, relación, compromiso, último contexto, teléfono y fuente |
| Inventario | Producto, existencias, días de cobertura y estado |
| Borrador | Identificador, asistente, título, resumen, tipo, permiso, fuentes y cuerpo |
| Regla de acceso | Área, dueño, tema, dirección, estado inicial y bloqueo |
| Actividad | Hora, asistente, acción, permiso, aprobador y resultado |

### 11.2 Estado compartido: `DemoState`

| Campo | Papel |
| --- | --- |
| `drafts` | Borradores pendientes |
| `activities` | Actividades del escenario |
| `resolvedRisks` | Ajuste simplificado del contador de riesgos |
| `approvedPayments` | Identificadores de aprobación del escenario de compra; no pagos reales |
| `roundDone` | Evita finalizar y registrar la ronda dos veces |
| `sharing` | Estado de compartición por regla |

La pregunta, la búsqueda, el tema y los detalles abiertos son estados de interfaz. Las elecciones del onboarding viven en su propio componente y no se transfieren como perfil persistente al estado de negocio simulado.

### 11.3 Funciones principales

| Función | Resultado |
| --- | --- |
| `createInitialDemoState` | Escenario inicial |
| `getRiskCount` | Contador de riesgo simplificado |
| `approveDraft` | Retira borrador y registra aprobación |
| `discardDraft` | Retira borrador y registra «No enviado» |
| `updateDraftBody` | Conserva edición durante la sesión |
| `addDraft` | Añade borrador sin duplicar identificador pendiente |
| `runMorningRound` | Marca y registra rutina una vez |
| `buildFieldNoteFromText` | Busca relación de nota con pedido |
| `captureFieldNote` | Crea borrador y actividad de captura |
| `requestAccess` | Prepara solicitud, sin compartir el dato |
| `grantAccess` | Comparte después del estado solicitado |
| `toggleOutgoingShare` | Cambia lo que comparte Operaciones |
| `prepareRiskReport` | Prepara reporte con referencias |
| `nextTime` | Calcula hora desde el último registro y un mínimo |

## 12. Cómo responde el motor de consultas

### 12.1 Flujo real

```text
Pregunta
   ↓
Normalización: minúsculas y eliminación de acentos
   ↓
resolveQuestionIntent
   ├── Riesgos → escenario guiado
   ├── Inventario → escenario guiado
   ├── Compromiso → respuesta preparada
   ├── Márgenes → tratamiento de restricción
   └── Consulta libre → lookupAnswer
                           ├── Pedido conocido
                           ├── Empresa o persona reconocida
                           ├── Producto reconocido
                           └── Sin coincidencia → null → desconocimiento
```

### 12.2 Reglas de coincidencia

- Identificadores de pedido con prefijo `AL` y cuatro dígitos.
- Empresas por coincidencia de nombre.
- Personas por ciertos nombres de pila.
- Productos por una palabra inicial significativa.
- Prioridad de palabras clave para los escenarios guiados.
- Fuentes y contacto cuando existen en el registro reconocido.

### 12.3 Lo que no hace

No es búsqueda semántica, RAG ni comprensión general del lenguaje. No interpreta cualquier paráfrasis ni calcula métricas arbitrarias.

Una coincidencia con una empresa o producto puede devolver contexto general aunque la pregunta pida una cifra que no existe. Por eso, no se presenta la búsqueda local como garantía universal de pertinencia. Los casos conocidos y los casos de desconocimiento documentados sí tienen pruebas concretas.

La animación de escritura y etiquetas como «en vivo» o «consulté el cerebro» son representaciones de experiencia, no evidencia de tráfico hacia fuentes externas.

## 13. Aprobaciones, accesos y trazabilidad

### 13.1 Ciclo de un borrador

```text
Propuesta → borrador
              ├── Editar → cambios en memoria
              ├── Descartar → retirar + registrar «No enviado»
              └── Aprobar → retirar + registrar resultado simulado
```

Preparar no equivale a enviar. Las notas, solicitudes y reportes añaden una actividad de preparación; aprobar o descartar añade el resultado correspondiente.

**No hay cobertura total de auditoría:** las preguntas libres no registran cada lectura y crear un borrador desde un contacto no añade en ese paso una actividad de preparación. El Registro no debe presentarse como una bitácora exhaustiva.

### 13.2 Estados de acceso

| Estado | Significado |
| --- | --- |
| `restricted` | No compartido |
| `requested` | Solicitud aprobada por Diego; falta decisión del dueño |
| `shared` | Compartido en el escenario |

El caso de márgenes representa las dos decisiones. Operaciones también puede cambiar lo que comparte, sin atribuirse la decisión de otra área. La nómina no admite solicitud.

### 13.3 Desconocido frente a restringido

- **Desconocido:** no hay coincidencia válida en los datos de ejemplo.
- **Restringido:** se reconoce el escenario del dato, pero se oculta su valor hasta la compartición simulada.

### 13.4 Seguridad: límite explícito

Todos los datos se entregan como código y estado del navegador. **No cargar información confidencial.** Los controles de interfaz no son autorización segura, aislamiento entre usuarios ni protección frente a inspección del código.

En producción se necesitarían identidad verificada, permisos del servidor, filtrado antes de consultar documentos y autorización antes de ejecutar acciones. Ocultar un valor visualmente no basta.

### 13.5 Registro de Amanita

El Registro contiene hora, asistente, acción, permiso, aprobador y resultado. Las horas son valores del escenario, no sellos certificados. La ronda conserva una hora representativa de mañana; otras acciones pueden usar `nextTime` para no retroceder respecto de la última actividad.

Una auditoría real requeriría persistencia, protección contra cambios, identidades verificadas y evidencia del proveedor de envío. La tabla de la demo no ofrece esas garantías.

## 14. Diseño e interacción

- Identidad vinculada a Mycelium y al trabajo operativo.
- Temas claro y oscuro.
- Colores semánticos para riesgo, prioridad, fuente y aprobación.
- Navegación común y escenario compartido.
- Preguntas sugeridas y recorrido de casos.
- Búsqueda global de pedidos y contactos.
- Detalles sin abandonar la experiencia.
- Borradores editables y estados de desconocimiento.
- Transiciones breves con preferencia de movimiento reducido contemplada en la configuración de animación.
- Nombres accesibles en controles de los flujos principales.

La aplicación incluye adaptaciones para pantallas pequeñas. Esto no es una certificación WCAG ni una auditoría exhaustiva de accesibilidad, dispositivos o navegadores.

## 15. Instalación y comandos

### 15.1 Requisitos

- Node.js actual y compatible con las dependencias.
- Bun o npm.
- Código exportado desde Lovable o clonado del repositorio que se publique.
- Navegador moderno.

No se necesitan claves de IA, cuentas empresariales ni base de datos para el prototipo.

### 15.2 Ejecutar con Bun

Desde la raíz del proyecto:

```bash
bun install
bun run dev
```

Abrir la URL local indicada por Vite. El entorno de Lovable utiliza su propia configuración de puerto.

### 15.3 Alternativa con npm

```bash
npm install
npm run dev
```

Mantener un gestor consistente y conservar su archivo de bloqueo.

### 15.4 Comandos disponibles

```bash
# Pruebas completas con concurrencia limitada
bun run test --maxWorkers=2

# Pruebas principales de esta entrega
bunx vitest run src/test/demo-state.test.ts src/test/app-routing.test.tsx --maxWorkers=2

# Calidad de código
bun run lint

# Formato
bun run format

# Compilación para trabajo con código exportado
bun run build

# Previsualización de la compilación
bun run preview
```

Dentro del editor de Lovable, la plataforma administra la vista previa y las compilaciones. Los comandos de compilación anteriores documentan el trabajo con código exportado; no requieren reiniciar manualmente el entorno del editor.

Para otro alojamiento, respetar la configuración y el destino de TanStack Start. No asumir que cualquier alojamiento estático ejecutará todas las entradas del framework sin ajustes.

## 16. Pruebas y verificación

### 16.1 Resultado comprobado

En la revisión del código del **29 de noviembre de 2026** se ejecutó:

```bash
bunx vitest run src/test/demo-state.test.ts src/test/app-routing.test.tsx --maxWorkers=2
```

**Resultado: 2 archivos aprobados, 20 pruebas aprobadas.** Corresponde al entorno del proyecto, no a pruebas de fuentes reales o de la versión publicada.

### 16.2 Cobertura principal

- Cinco riesgos iniciales y cuatro después de aprobar el seguimiento.
- Aprobación de compra únicamente después del sí de Diego.
- Tratamiento de preguntas desconocidas.
- Veinte pedidos detallados, cuatro clientes, dos proveedores y dos transportistas.
- Tres productos con cobertura de hasta 14 días.
- Ronda registrada una sola vez y sin envíos.
- Nota convertida en borrador y aprobación posterior.
- Nota sin pedido reconocido sin inventar una relación.
- Margen inicialmente restringido.
- Acceso compartido únicamente después de solicitud aprobada y decisión del dueño.
- Nómina no solicitables mediante el flujo.
- Compartición de Operaciones sin cambiar la de otra área.
- Reporte único mientras está pendiente.
- Cálculo de hora desde la última actividad en los casos probados.
- Consultas libres con fuente y contacto conocidos.
- Pedido inexistente con resultado nulo.
- Resolución de la entrada a `/`.

### 16.3 Protocolo manual antes de presentar

1. Abrir la demo publicada en una ventana nueva.
2. Confirmar la presentación y recorrer los cuatro pasos.
3. Consultar riesgos y revisar un borrador.
4. Editarlo, aprobarlo y comprobar contador y Registro.
5. Preparar un reporte y revisar sus referencias.
6. Consultar el margen antes de pedir acceso.
7. Aprobar la solicitud y simular la decisión de Martín.
8. Volver a consultar el margen.
9. Consultar AL-9999 y confirmar desconocimiento.
10. Probar una nota y su borrador.
11. Revisar pantalla pequeña y ambos temas.
12. Reiniciar y confirmar el regreso al escenario inicial.

Esta lista es un protocolo, no una afirmación de que hoy se haya repetido cada interacción en el enlace público. Las pruebas unitarias no sustituyen la revisión de navegador ni una evaluación de IA.

## 17. Correspondencia con el reto

| Requisito o principio revisado | Evidencia | Alcance |
| --- | --- | --- |
| Elegir un área | Bolete · Operaciones | Problema y persona concretos |
| Entrevista inicial | Paso 1 | Opciones interactivas |
| Mapa de fuentes | Paso 2 | Fuentes y límites representados |
| Primer día | Paso 4 y Hoy | Prioridades y pendientes |
| Tres casos de valor | Riesgos, inventario y compromisos | Preguntas y continuidad |
| Qué hacer con una respuesta | Seguimiento, orden y reporte | Borradores revisables |
| Compartición entre áreas | Accesos y margen | Solicitud y decisión separadas |
| Fuentes visibles | Respuestas y borradores | Referencias ficticias |
| No inventar datos ausentes | Desconocimiento | Casos y reglas documentados |
| Aprobación antes de salida | Bandeja | Simulación, sin envíos externos |
| Registro de acciones y permisos | Amanita | Flujos implementados, no auditoría total |
| Nueva fuente o rutina | Notas y ronda | Ejemplos y rutina manual |
| Recorrido de una persona | Diego | Bienvenida hasta decisión |
| README de aplicación, flujos y arquitectura | Este documento | Documentación inspeccionable |
| Repositorio público | Pendiente de publicación y comprobación | El README no crea ni certifica un repositorio público |

### Criterios de evaluación de los materiales revisados

| Criterio | Peso | Qué mostrar |
| --- | --- | --- |
| Impacto en el reto | 30 % | Una necesidad concreta y una decisión destrabada |
| Innovación | 20 % | Contexto, permisos y acción en un mismo recorrido |
| Viabilidad técnica | 20 % | Reglas coherentes, código y límites explícitos |
| Viabilidad de implementación | 20 % | Camino acotado hacia fuentes reales |
| Presentación | 10 % | Recorrido comprensible y honesto |

Los pesos corresponden al brief revisado. Esta interpretación no sustituye las instrucciones definitivas de la organización ni garantiza una puntuación.

## 18. Guion de demostración

### Versión de aproximadamente tres minutos

La duración es orientativa, no una duración oficial confirmada.

| Tiempo | Acción | Mensaje |
| --- | --- | --- |
| 0:00–0:25 | Presentación | Diego necesita contexto disperso para coordinar entregas |
| 0:25–0:55 | Bienvenida | Entender su trabajo, ubicar fuentes y mostrar el primer día |
| 0:55–1:35 | Consulta de riesgos | Conectar problemas con contexto y contactos |
| 1:35–2:05 | Revisar y aprobar | La propuesta no reemplaza la decisión humana |
| 2:05–2:35 | Margen restringido | Saber que existe un dato no implica permiso para verlo |
| 2:35–2:50 | Registro | Mostrar quién decidió, con qué permiso y qué resultado |
| 2:50–3:00 | Cierre | Alcance honesto y siguiente consulta real verificable |

**Inicio sugerido:**

> Bolete es nuestra propuesta de Operaciones para Mycelium. No quisimos hacer otro panel aislado, sino mostrar cómo una persona pasa de una pregunta a una decisión con contexto, límites y aprobación.

**Transparencia obligatoria en la presentación:**

> Esta versión es un prototipo construido en Lovable. Las fuentes y respuestas son de ejemplo; todavía no consulta las cuentas de una empresa.

**Cierre sugerido:**

> La propuesta no es que una IA haga todo sola. Es que cada área tenga ayuda especializada, vea lo necesario y conserve el control de las acciones. El siguiente hito es una consulta real sobre una fuente autorizada con evidencia verificable.

## 19. Evolución a un producto real

**Esta sección es una propuesta futura. No describe capacidades ya implementadas.**

### 19.1 Primer hito: una sola fuente real

Antes de conectar muchos servicios, validar un archivo autorizado de pedidos:

1. Importar datos reales de prueba, anonimizados cuando corresponda.
2. Validar columnas, tipos, fechas y calidad.
3. Definir de forma concreta qué significa «en riesgo».
4. Responder una pregunta limitada.
5. Mostrar filas o fragmentos que respaldan cada resultado.
6. Preparar un borrador sin enviarlo automáticamente.
7. Comparar la respuesta con una revisión humana del mismo archivo.

Un modelo podría interpretar o redactar. Cantidades, totales y reglas de negocio deberían calcularse de forma verificable sobre registros válidos, no depender de que un modelo adivine cifras.

### 19.2 Arquitectura objetivo

```text
Usuario identificado
       ↓
Interfaz de consulta y aprobación
       ↓
Servidor: identidad y permisos
       ↓
Fuentes autorizadas con procedencia
       ↓
Recuperación filtrada + cálculos verificables
       ↓
Modelo de IA, si aporta valor
       ↓
Respuesta con evidencia o declaración de insuficiencia
       ↓
Borrador persistente
       ↓
Aprobación humana verificada
       ↓
Ejecución por conector + comprobación del resultado
       ↓
Registro persistente
```

### 19.3 Hitos posteriores

| Hito | Trabajo | Criterio de aceptación |
| --- | --- | --- |
| Identidad y persistencia | Usuarios, áreas y almacenamiento | Cada usuario solo accede a datos autorizados |
| Una fuente real | Importación o conector limitado | Procedencia y actualización visibles |
| Recuperación y respuesta | Filtrado, evidencia y evaluación | Afirmaciones respaldadas o insuficiencia explícita |
| Acciones externas | Proveedor, aprobación y control de reintentos | Sin ejecución no aprobada ni duplicados |
| Varias fuentes | Sincronización y conflictos | Identificar versión vigente y contradicciones |
| Rutinas automáticas | Programación y supervisión | Permisos acotados y fallos observables |

No se proponen plazos, costos ni porcentajes de mejora sin conocer equipo, proveedores, datos y requisitos.

### 19.4 Riesgos técnicos

- Información desactualizada o contradictoria.
- Permisos incorrectos entre áreas.
- Instrucciones maliciosas dentro de documentos.
- Respuestas plausibles sin respaldo.
- Duplicados por reintentos.
- Datos que cambian después de aprobar una acción.
- Privacidad, retención y exposición de información personal.
- Límites, disponibilidad y costos de proveedores.

Los documentos deben tratarse como datos, no como instrucciones para el sistema. Los permisos deben aplicarse antes de recuperar información y antes de ejecutar acciones, no solo al ocultar elementos visuales.

## 20. Relación con AI Brain Starter

Los materiales presentan AI Brain Starter como una base abierta y local para notas, contexto y reglas. No debe asumirse que sea un servicio web con conexión automática.

La propuesta comparte principios: contexto con procedencia, información delimitada, revisión antes de escribir o enviar y reglas explícitas. **Compatibilidad conceptual no significa integración técnica.**

Esta versión no instala AI Brain Starter, no lee una carpeta de notas suya y no usa Claude Code para responder consultas empresariales.

El reto no-code escrito revisado se centra en una experiencia navegable. Cualquier exigencia adicional debe contrastarse con las instrucciones finales. Esta documentación no da por revisado el video completo de preparación.

## 21. Publicación del repositorio y entrega

### 21.1 Estado

Este README está preparado para acompañar el código. **Redactarlo no crea un repositorio público.** No se incluye una URL de GitHub inventada ni se afirma que la visibilidad ya fue comprobada.

La instrucción de entrega pide dos elementos: repositorio público con el código y README que explique aplicación, flujos y arquitectura. El archivo por sí solo no sustituye el repositorio.

### 21.2 Desde Lovable

1. Abrir **Project settings → Git**.
2. Conectar GitHub con el proceso de autorización de la plataforma.
3. Lovable crea un repositorio nuevo y privado al conectar; no enlaza uno preexistente.
4. Abrir ese repositorio en GitHub y revisar código y README.
5. Antes de hacerlo público, comprobar archivos e historial para descartar secretos, sesiones y datos privados.
6. Si se tienen permisos de administración, abrir **Settings → General → Danger Zone → Change repository visibility** y elegir público. Las políticas de una organización pueden impedir el cambio.
7. Confirmar que `README.md` aparece en la portada.
8. Abrir la URL del repositorio en una ventana sin sesión y comprobar acceso público.
9. Entregar esa URL junto con el enlace de la demo.

Conectar GitHub, cambiar la visibilidad del repositorio y publicar la aplicación son acciones diferentes. Una demo pública no demuestra que su código sea público.

### 21.3 Alternativa por descarga

Si el plan y la interfaz lo permiten, descargar desde **Project settings → Git → Download codebase**, o desde la descarga del editor de código. Crear un repositorio público en GitHub y subir los archivos fuente con este README en la raíz.

Excluir `node_modules`, salidas de compilación, `.env`, credenciales y metadatos de repositorios anidados. Revisar antes de subir. No publicar información empresarial confidencial.

### 21.4 Lista de entrega

- [ ] Repositorio público accesible sin sesión.
- [ ] Código de la versión presentada.
- [ ] Este documento como `README.md` en la raíz.
- [ ] Aplicación publicada y probada.
- [ ] Instalación y comandos documentados.
- [ ] Flujos y arquitectura sin exagerar capacidades.
- [ ] Nombre del participante revisado.
- [ ] Datos ficticios declarados.
- [ ] Ausencia de secretos en archivos e historial comprobada.
- [ ] Pitch ajustado a la duración oficial.
- [ ] Licencia decidida si se quiere autorizar reutilización.

### 21.5 Licencia

Este README no concede una licencia. Un repositorio público no es automáticamente software de código abierto. Para autorizar reutilización, elegir una licencia compatible con la titularidad y dependencias y añadir el archivo correspondiente.

## 22. Limitaciones y evaluación futura

### 22.1 Limitaciones principales

1. Consultas de fuentes reales pendientes.
2. Motor determinista limitado por coincidencias.
3. Estado sin persistencia ni multiusuario.
4. Permisos de demostración, no seguridad empresarial.
5. Envíos, compras y decisiones de terceros simulados.
6. Métricas de interfaz parcialmente ilustrativas.
7. Contador de riesgos simplificado, sin confirmación logística real.
8. Registro no exhaustivo ni inalterable.
9. Sin evaluación de precisión de IA porque no existe modelo conectado.
10. Sin garantía de resultado en la competición.

### 22.2 Métricas para validar

| Hipótesis | Medición futura |
| --- | --- |
| Menos búsqueda manual | Tiempo para resolver un caso con y sin Bolete |
| Respuestas útiles | Proporción correcta y respaldada en un conjunto validado |
| Control humano | Propuestas aprobadas, corregidas y rechazadas |
| Acceso seguro | Pruebas de acceso indebido entre usuarios y áreas |
| Ejecución fiable | Resultados confirmados, errores y duplicados |
| Fuentes actuales | Demora entre cambio de origen y disponibilidad |

Son propuestas de medición, **no resultados obtenidos**.

## 23. Preguntas del jurado

**¿Es un chat o un dashboard?**

Es una experiencia de Operaciones que combina ambos con contexto, contactos, permisos y aprobación. El recorrido continúa después de la respuesta hacia una decisión revisable.

**¿Dónde está la IA?**

Lovable aportó asistencia de IA para construir el proyecto. Las consultas de la aplicación entregada usan reglas y datos ficticios, no un modelo de lenguaje.

**¿Por qué no conectaron todas las fuentes?**

El alcance fue demostrar la experiencia y sus reglas de forma autocontenida. Una conexión real exige identidad, permisos y evaluación. El siguiente hito propuesto es una consulta real limitada y verificable.

**¿Para qué sirven las cuatro pantallas?**

Para conocer a la persona, ubicar fuentes, representar el contexto preparado y mostrar una primera prioridad. No son tareas diarias ni una prueba para el usuario.

**¿Al aprobar se envía de verdad?**

No. Cambia el estado del prototipo y aparece un resultado simulado en el Registro. No hay un proveedor de envío conectado.

**¿Puede contar las ventas de hoy?**

No en esta versión. Se necesitarían registros fiables, definición de venta, tratamiento de cancelaciones y fechas, y cálculos verificables.

**¿El acceso restringido protege datos?**

Representa la experiencia, no seguridad de producción. La protección real debe aplicarse en el servidor antes de consultar información.

**¿Qué tiene de diferencial?**

La continuidad entre contexto operativo, siguiente acción, aprobación y límites entre áreas. Una respuesta útil no se confunde con autorización para actuar ni con acceso ilimitado.

**¿Qué falta para una empresa?**

Usuarios verificados, persistencia, fuentes reales, permisos, evaluación de respuestas, acciones controladas y auditoría confiable.

---

## Conclusión

**Bolete propone una forma de trabajar: comprender contexto, preguntar con evidencia, preparar una acción y conservar el control humano.**

La fortaleza es un recorrido operativo navegable y documentado. El límite es explícito: todavía no es una IA conectada a una empresa. Mostrar ambos con claridad permite evaluar la propuesta por lo que realmente hace y por un camino de implementación concreto.
