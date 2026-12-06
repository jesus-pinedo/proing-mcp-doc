# 10 — LibreChat: agentes corporativos, grupos y control de acceso

**Versión:** 1.0  
**Fecha:** 2026-12-06  
**Estado:** POC funcional validada parcialmente; SSO, costos y autorización de backend pendientes.  
**Responsable funcional:** área TIC / Desarrollo de Software de Proing.

## 1. Objetivo y alcance

Esta guía describe la configuración adoptada para Proing IA y el procedimiento operativo para incorporar usuarios, agentes y nuevas Tools al MCP. La finalidad es que cada usuario utilice únicamente los agentes correspondientes a sus responsabilidades, sin repetir permisos ni restricciones de interfaz por cada área.

La POC emplea LibreChat v0.8.9 (commit `d4e85d220`), Anthropic Claude Sonnet 4.6, el servidor MCP existente y Artefactos React. No incluye Code Interpreter ni Programmatic Tool Calling (PTC). La autenticación local es temporal; Google Workspace SSO está pendiente.

## 2. Arquitectura

```mermaid
flowchart TD
    U[Usuario corporativo] --> A[Autenticación local / Google SSO futuro]
    A --> L[LibreChat]
    L --> R[Rol USER: permisos y configuración común]
    R --> G[Grupo GERENCIA]
    R --> O[Grupo OPERACIONES]
    G --> AG[Proing IA Gerencia]
    O --> AO[Proing IA Operaciones]
    AG --> F1[finanzas_consultar_contratos]
    AG --> F2[finanzas_consultar_produccion]
    AG --> V[operacion_consultar_historico_vehiculos]
    AO --> V
    F1 --> M[MCP Proing — HTTPS / Bearer]
    F2 --> M
    V --> M
    M --> P[PostgreSQL — lectura]
    L --> C[Anthropic API]
```

- LibreChat: `https://ia.proing.com.co`; directorio de despliegue `/opt/librechat`.
- MCP: `https://mcp.proing.com.co/mcp`, autenticación Bearer, sin SQL libre.
- Contenedores observados: LibreChat, admin-panel, chat-mongodb y chat-meilisearch.
- EC2 ARM64, 2 vCPU, 3,7 GiB RAM, 2 GiB swap; sin KVM. No instalar un sandbox de ejecución arbitraria en este host para producción.

## 3. Roles, grupos y permisos de recursos

Los roles definen funcionalidades de plataforma; los grupos representan áreas empresariales y se utilizan para compartir agentes. Model Specs determina qué opciones de chat se ofrecen; no sustituye los permisos del recurso ni los controles del servidor MCP.

| Rol | Finalidad |
|---|---|
| ADMIN | Crear y editar agentes, configurar servidores, modelos, usuarios y accesos. |
| USER | Consumir agentes autorizados, con restricciones comunes. |

| Grupo | Agente | Alcance |
|---|---|---|
| GERENCIA | Proing IA Gerencia | Finanzas y Operaciones |
| OPERACIONES | Proing IA Operaciones | Operaciones |

No se requieren roles personalizados por área. Se creó inicialmente un rol GERENCIA, pero quedó fuera del diseño definitivo; eliminarlo solamente tras verificar que no tenga miembros, perfiles o recursos asociados. Conservar el grupo homónimo.

### Permisos comunes del rol USER

En Admin Panel → Access management → Roles → USER:

| Permiso | Configuración objetivo |
|---|---|
| Agents → Use | Sí |
| Agents → Create / Share / Share publicly | No |
| MCP servers → Create / Share / Share publicly / Configure on-behalf-of | No |
| MCP servers → Use | Revisar valor efectivo; impedir acceso directo sin romper las herramientas del agente |
| Run code, Web search, Marketplace | No para esta POC |
| Shared links | No, para evitar compartir conversaciones corporativas |
| Prompts, Memories, Remote agents, Skills, Schedules, People picker | Deshabilitar capacidades no necesarias, según necesidad y validación |
| Bookmarks | Opcional |

Agents → Use activado y Create/Share/Share publicly desactivados fueron observados en la interfaz. No se dispone de un inventario completo verificado de los demás valores efectivos de USER: comprobarlos antes de replicar o endurecer. No confundir ocultar el menú MCP con denegar una llamada en backend.

## 4. Configuración centralizada: Model Specs

Admin Panel → Configuration → selector de perfiles → USER → Model specs.

- How users pick models: **Specs only** (requiere una especificación válida).
- Also show these endpoints: vacío.
- Mantener una lista centralizada con todos los agentes corporativos.
- Default for new chats: **No** en ambos specs.
- No crear perfiles por grupo para esta POC.
- Mantener las restricciones de interfaz ya configuradas en USER (selector/menús y parámetros/presets según los overrides efectivos). Revisar mediante View overrides; no se ha exportado el conjunto exacto de las cuatro sobrescrituras originales.

| Campo | Operaciones | Gerencia |
|---|---|---|
| Label / Model label | Proing IA Operaciones | Proing IA Gerencia |
| Name | proing-operaciones | proing-gerencia |
| Endpoint | Agents | Agents |
| Agent ID | ID del agente existente | ID del agente existente |
| Default | No | No |

Obtener el Agent ID desde la URL copiada en Compartir → Copy URL to clipboard, parámetro `agent_id`. No elegir Anthropic como endpoint del spec: el modelo y las tools se definen en el agente. No duplicar prompts ni parámetros del agente en el spec sin necesidad.

Guardar con Review & save. En la POC se observó que el selector filtra los Model Specs según acceso al agente: Gerencia ve Gerencia y Operaciones ve Operaciones.

### Herencia y experiencia inicial

La interfaz muestra Base configuration, perfiles por rol (prioridad 10), grupo (20) y usuario (100). Los perfiles de mayor prioridad prevalecen en los campos que sobrescriben. La lista de Model Specs se reemplaza como conjunto, no elemento a elemento. Evitar duplicar listas por área.

Con ambos defaults desactivados, el primer acceso puede pedir seleccionar el agente manualmente. La selección se conserva en usos posteriores según las pruebas. Se acepta esta limitación para evitar perfiles adicionales; puede reaparecer en otro navegador o al borrar datos locales. El idioma puede aparecer parcialmente en inglés al iniciar una sesión nueva; español predeterminado pendiente.

## 5. Configuración de agentes

En el constructor de agentes, seleccionar o crear el agente correspondiente.

| Parámetro | Configuración POC |
|---|---|
| Proveedor | Anthropic |
| Modelo | claude-sonnet-4-6 |
| Pensando / Extended Thinking | Desactivado para Gerencia; replicar/verificar en Operaciones |
| Thinking Budget / Effort | No ajustar adicionalmente en esta prueba |
| Caché de instrucciones | Activada (observada en Gerencia) |
| Duración de caché | Default (1 hora en interfaz) |
| Artefactos | Habilitados |
| Ejecutar código | Deshabilitado |
| Skills | Off |
| Búsqueda web | Deshabilitada |

No alterar límites ni sampling sin una prueba controlada. Gerencia tenía temperatura 1, Top P 0,70 y Top K 5; se conservaron al desactivar Pensando. Estos valores son observados, no recomendaciones universales.

### Matriz de Tools

| Tool publicada | Gerencia | Operaciones |
|---|:---:|:---:|
| `operacion_consultar_historico_vehiculos` | Sí | Sí |
| `finanzas_consultar_contratos` | Sí | No |
| `finanzas_consultar_produccion` | Sí | No |

En Tools → Proing MCP, seleccionar únicamente las herramientas aprobadas. Guardar el agente.

En Compartir (icono de compartir inferior del constructor):
1. Conservar al administrador propietario (Owner).
2. Buscar el grupo local correspondiente, no un rol homónimo.
3. Conceder Visualizador; no conceder edición, administración ni View insights.
4. Mantener Share with everyone desactivado.
5. Revisar y retirar accesos individuales o generales innecesarios, sin quitar al propietario.
6. Guardar.

Las instrucciones permanentes deben estar en español, usar el MCP como fuente oficial, reutilizar resultados, evitar llamadas redundantes, no inventar relaciones, verificar totales y diferenciar producción valorizada de facturación e ingresos. Contar legalizaciones únicas por ID y distinguir actividades (A) de materiales (M). No prometer archivos inexistentes; utilizar las capacidades disponibles. Las instrucciones no son un mecanismo de autorización.

## 6. Alta de usuarios

Durante la POC, crear cuentas locales mediante la CLI desde la EC2:

```bash
cd /opt/librechat
sudo docker compose exec api npm run create-user
```

Introducir correo corporativo y contraseña temporal segura en el asistente. No registrar contraseñas en documentación ni chats. Verificar en Admin Panel → Users que el rol sea USER.

Asignar grupo en Access management → Groups → grupo correspondiente → Members. Buscar al usuario y guardar. Verificar que no pertenezca a grupos adicionales no autorizados.

| Usuario de prueba | Rol | Grupo |
|---|---|---|
| Administrador TIC | ADMIN | No necesario |
| Gerente de prueba | USER | GERENCIA |
| Usuario de pruebas operativas | USER | OPERACIONES |

Probar en sesiones separadas (incógnito o perfiles independientes). El alta de LibreChat no implica crear automáticamente una identidad/token en el MCP. Revisar qué credencial utiliza el conector y no entregarla a usuarios finales.

### Google Workspace (fase siguiente)

SSO se utilizará para autenticación; LibreChat conservará autorización mediante USER y grupos locales. Restringir el ingreso a los diez correos inicialmente autorizados, no únicamente al dominio. Verificar vinculación de cuentas locales existentes con Google para evitar duplicados, recuperación administrativa y comportamiento de altas/bajas. No está implementado ni validado todavía.

## 7. Procedimiento para incorporar una nueva Tool

1. Definir capacidad de negocio, dominio, consumidores autorizados, sensibilidad, filtros, volumen y contrato de entrada/salida.
2. Aplicar el proceso de especificación, plan, implementación y verificación del proyecto. Seguir la convención vigente de las Tools publicadas: `{dominio}_{accion}_{recurso}`, por ejemplo `inventario_consultar_existencias` (ejemplo hipotético, no publicado). La nomenclatura histórica con puntos de otros documentos no representa los nombres actuales de ejecución.
3. Implementar contrato validado, servicio, repositorio parametrizado, consultas de lectura controladas y límites/timeout apropiados. No permitir SQL arbitrario. Probar contra la fuente y validar resultados, errores, volumen y paginación si corresponde.
4. Revisar sensibilidad y autorización **antes de publicar**. Según [Seguridad](06-security.md) y DEC-030 de [Decisiones](07-decisions.md), un Bearer válido puede acceder a todas las Tools publicadas. Si la nueva capacidad exige una frontera de autorización real distinta, implementar permisos en el MCP antes de exponerla; no confiar solo en un agente/grupo.
5. Seguir el proceso de revisión y despliegue del MCP; comprobar `tools/list` y `tools/call` autenticados.
6. En LibreChat, refrescar/reconectar el catálogo MCP si la Tool no aparece. No exponer la conexión directamente a usuarios finales.
7. Identificar agentes que requieren la Tool. En el constructor de cada agente autorizado, seleccionar la nueva Tool y guardar. No marcarla en agentes de áreas no autorizadas.
8. Actualizar instrucciones del agente si hay reglas de negocio nuevas. Si el agente ya existe, no crear un nuevo grupo ni Model Spec.
9. Ejecutar pruebas positivas y negativas desde cuentas USER reales, verificar llamadas y resultados, documentar evidencia y actualizar la matriz de Tools.

**Importante:** una Tool no se asigna directamente a un grupo en esta arquitectura. Se asigna a un agente; el agente se comparte con el grupo.

```mermaid
flowchart LR
    T[Nueva Tool MCP] --> V[Validar contrato y seguridad]
    V --> D[Publicar y descubrir]
    D --> A[Seleccionar Tool en agente]
    A --> G[Permisos de grupo del agente]
    G --> U[Usuario USER]
    U --> P[Pruebas positivas y negativas]
```

## 8. Procedimiento para incorporar una nueva área o agente

Ejemplo hipotético: Inventario.

| Paso | Acción |
|---|---|
| 1 | Crear grupo INVENTARIO en Access management → Groups. |
| 2 | Crear Proing IA Inventario con modelo e instrucciones corporativas. |
| 3 | Seleccionar únicamente las Tools aprobadas para Inventario. |
| 4 | Compartir con grupo INVENTARIO como Visualizador; sin acceso general. |
| 5 | Agregar un Model Spec al perfil USER: name proing-inventario, label Proing IA Inventario, endpoint Agents, ID del agente, Default No. |
| 6 | Asignar usuarios USER al grupo INVENTARIO. |
| 7 | Verificar selector, consulta autorizada, rechazo de consultas ajenas y URL directa de otros agentes. |

No crear un nuevo rol por área ni repetir los overrides de USER. Un nuevo usuario de un área existente solo requiere alta y pertenencia al grupo. Si un usuario necesita varios grupos, revisar expresamente la unión de accesos; el objetivo inicial es un solo agente por usuario.

## 9. Pruebas de aceptación ejecutadas

| Prueba | Evidencia / resultado |
|---|---|
| Producción 660, noviembre 2026, como admin | 85 registros, 17 legalizaciones, COP 4.664.953; dashboard React generado. |
| Dashboard, filtros y CSV | Funcionamiento confirmado por operador; CSV compatible con Excel, no se verificó XLSX nativo. |
| Gerente consulta producción | Invocación exitosa, tool ~4 s; errores de conteo y suma en respuesta. |
| Gerente consulta histórico vehicular | 66 registros, tool ~0,1 s; agrupación de eventos inconsistente. |
| Operaciones consulta histórico vehicular | 66 registros, tool ~0,1 s; artefacto React generado. |
| Operaciones solicita producción | Agente declaró no disponer de Tool financiera; no se observó llamada financiera. |
| Operaciones abre URL de Gerencia | Interfaz no cargó el agente; solo ofreció Operaciones. |
| Selector según grupo | Filtrado observado en ambas cuentas. |
| Primer acceso automático | No superado; selección manual aceptada para POC. |

Los tiempos corresponden a la Tool, no a latencia total. La prueba de URL demuestra rechazo a nivel de interfaz, no una auditoría de API. Pendiente probar directamente contratos con Gerencia, rechazo desde backend y acceso a otros endpoints/modelos por URL o API, y verificar que el usuario no pueda adjuntar el MCP completo.

### Checklist para nuevas altas y cambios

- [ ] Rol USER y grupo autorizado.
- [ ] Agente y Model Spec correctos; sin acceso público.
- [ ] Solo agentes permitidos visibles.
- [ ] Tool autorizada ejecuta y devuelve datos correctos.
- [ ] Solicitud de otro dominio no invoca Tool restringida.
- [ ] URL directa de agente ajeno no permite ejecución.
- [ ] API y rutas alternativas no permiten eludir permisos.
- [ ] Revisar precisión, latencia, tokens y costos.
- [ ] Registrar evidencia sin credenciales ni datos personales innecesarios.

## 10. Rendimiento, consumo y limitaciones

Con Pensando activado, una generación de dashboard superó 7 min 52 s y fue detenida. Tras desactivarlo, el agente generó directamente React y completó el dashboard con una mejora de velocidad observada por el operador; no se registró el tiempo exacto final ni se hizo una comparación controlada de tokens.

El saldo/costo inicial comparable fue USD 0,13 (API key de pruebas, mes en curso). La captura posterior usaba otro rango y todas las claves, además de un corte anterior a la finalización del dashboard. No permite calcular el costo incremental. La ausencia de consumo visible no demuestra que las llamadas sean gratuitas.

Medir en Anthropic con la misma clave, rango y corte actualizado; separar tokens de entrada, salida, caché y razonamiento cuando estén disponibles. Registrar hora, modelo, configuración, número de llamadas, volumen y duración. Interacciones locales de React (filtros, ordenación, CSV) no requieren tokens adicionales si no invocan al agente.

Sin ejecución de código se observaron errores numéricos: 17 × 274.409 = 4.664.953 COP, pero una respuesta del gerente indicó 4.665.953; el conteo GPS agrupado sumó 76 pese a declarar 66 registros. No utilizar cifras no conciliadas como resultados financieros definitivos. Validar contra la fuente.

Los Artefactos React ejecutan JavaScript en el navegador, con datos incorporados en el código generado. Son útiles para dashboards de bajo volumen, pero copiar grandes JSON puede consumir tokens y producir omisiones. La prueba de producción de alto volumen (5.074 registros) no se ha validado en LibreChat.

Code Interpreter se difiere por requisitos de infraestructura y aislamiento; PTC es complementario y permitiría procesar resultados MCP fuera del contexto del modelo si la integración funciona. Evaluar en infraestructura aislada, con pruebas de seguridad, archivos nativos, exactitud y ahorro real. No asumir que Code Interpreter por sí solo reduce tokens.

## 11. Seguridad, pendientes y operación

Esta POC separa acceso funcional en LibreChat; **no implementa autorización por Tool en el MCP**. Cualquier Bearer válido sigue teniendo acceso a las Tools publicadas. El prompt, el selector y la prueba de URL no constituyen una frontera de seguridad de backend. Antes de ampliar la exposición, validar permisos efectivos, proteger credenciales, revisar acceso directo a MCP y definir autorización por identidad, dominio y Tool. La política de [06-security.md](06-security.md) sigue vigente.

Pendientes:
- Google SSO y lista de diez correos autorizados.
- Confirmar configuración efectiva de USER y eliminar perfiles/roles experimentales sin uso tras revisión.
- Validación negativa de API y de accesos directos al MCP/otros endpoints.
- Español predeterminado y selección automática inicial (mejoras no bloqueantes de UX).
- Medición real de costos y evaluación de consultas de mayor volumen.
- Code Interpreter/PTC en fase posterior, con aislamiento adecuado.
- Auditoría por usuario/Tool y permisos de backend.

Para revocar acceso, retirar al usuario del grupo y verificar nuevas sesiones y acceso directo; deshabilitar su cuenta si corresponde. La revocación de credenciales MCP es un procedimiento separado conforme a [06-security.md](06-security.md).

## 12. Referencias

- [Arquitectura](02-architecture.md)
- [Tools](03-tools.md)
- [Seguridad](06-security.md)
- [Decisiones](07-decisions.md)
- [LibreChat — documentación oficial](https://www.librechat.ai/docs)
- [LibreChat — Code Interpreter](https://www.librechat.ai/docs/configuration/tools/code_interpreter)
- [Repositorio Code Interpreter](https://github.com/LibreChat-AI/code-interpreter)

Esta guía registra las decisiones y pruebas de la POC del 6 de diciembre de 2026. No reemplaza los contratos técnicos ni constituye una certificación de seguridad.
