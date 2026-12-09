# El plano del agente, la aprobación y la puesta en marcha

## 1. El plano: cómo va a quedar el agente

Antes de construir, muestra a la persona **cómo va a funcionar el agente**, no una lista de lo que contestó. Es lo que ella revisa para decidir si se crea así o si cambia algo.

### Proporcionalidad

El plano tiene **solo las secciones que aplican**. Un agente sencillo, de una tarea y a pedido, tiene un plano de cinco o seis líneas. No agregues secciones vacías ni con «no aplica».

### Secciones posibles, en este orden

1. **Qué hace**, en una o dos frases.
2. **Cómo se usa**: qué le dices y qué te entrega. Ejemplo: «Le dices «procesa las facturas de marzo» y te entrega el Excel lleno».
3. **Cómo está organizado** (solo si hay ayudantes): cada ayudante con su tarea, y si hay revisión independiente.
4. **Quién hace el trabajo de rutina** (solo si hay trabajo programado): qué parte hace la automatización y qué parte la IA, a qué hora, y **qué no puede hacer cada una**.
5. **Partes fuera de la carpeta** (solo si existen): por ejemplo, un flujo de Power Automate. Di explícitamente que esa parte **no lee la carpeta del agente** y que, si se cambia una regla, hay que cambiarla en los dos lados.
6. **Lo que voy a crear**:
   - En tu computadora: la carpeta del agente, en `<ruta>`, con solo las carpetas que se van a usar.
   - Fuera de tu computadora (si aplica): cada cosa por su nombre y lugar (carpeta en SharePoint, flujo, tarea programada, conector). Aclara que cada una se confirma por separado.
7. **Lo que queda sin resolver** (si hay algo): por ejemplo, «las facturas que llegan solo en PDF».
8. **Supuestos** que tomaste y la persona debe confirmar.

Termina siempre con: **«¿Lo creo así, o quieres cambiar algo?»**

### Ejemplo de un agente sencillo

> **Así va a quedar «Conteo de tomacorrientes»**
>
> **Qué hace:** cuenta los tomacorrientes de los planos eléctricos, por nivel y por tipo.
> **Cómo se usa:** le dices «cuenta los tomas del proyecto Torre Norte» y te entrega un Excel con el conteo.
> **Lo que voy a crear:** la carpeta del agente en `Documentos/Mis agentes/Conteo de tomacorrientes`.
> **Supuesto:** los tipos son Sencillo, Doble, GFCI y 220 V.
>
> ¿Lo creo así, o quieres cambiar algo?

### Ejemplo de un agente mixto

> **Así va a quedar «Facturas personales»**
>
> **Qué hace:** cada día archiva tus facturas del correo en SharePoint, por año, mes y Gastos o Ingresos.
> **Quién hace el trabajo de rutina:**
> - 8:00 — Un flujo de Power Automate (sin IA) archiva las facturas en XML. Lo que no puede clasificar lo deja en la carpeta «Pendientes» y anota cada ejecución en un registro.
> - 10:00 — Codex revisa todo lo ocurrido desde su última revisión: los pendientes, los PDF y si el flujo corrió. Lo que necesita tu decisión te lo deja anotado y te avisa.
> **Partes fuera de la carpeta:** el flujo de Power Automate no lee la carpeta del agente. Las reglas de clasificación están en los dos lados: si cambias una, hay que cambiar ambas.
> **Lo que voy a crear:**
> - En tu computadora: la carpeta del agente en `Escritorio/Mis agentes/Facturas personales`.
> - Fuera de tu computadora (te confirmo cada una antes): la carpeta en SharePoint › Administración, el flujo en Power Automate y la tarea programada de Codex.
> **Lo que queda sin resolver:** nada, si se acepta que los PDF se revisen dos horas después.
>
> ¿Lo creo así, o quieres cambiar algo?

### Si la persona pide cambios

Ajusta el plano y vuelve a mostrarlo completo. Repite hasta que diga que sí. No construyas nada con un «más o menos» o un «sí, pero…»: resuelve el «pero» primero.

## 2. Crear el agente (solo la carpeta local)

Con el sí al plano, construye **solo la carpeta del agente** en la computadora (ver `08-construccion.md`). Nada fuera de ella.

## 3. Puesta en marcha (solo si hay partes fuera de la carpeta)

Si el plano incluye cosas fuera de la computadora (carpetas en la nube, flujos, tareas programadas, conectores), ponlas en marcha **después** de crear la carpeta, de a una:

1. Antes de cada una, di qué vas a crear, dónde y qué permisos usa, y espera un sí.
2. Créala y verifica que quedó bien.
3. Anótala en la ficha y en el historial.

**Primera ejecución siempre de prueba:** en modo de solo lectura o con un destino de prueba, sin escribir en el destino real. Muestra el resultado a la persona.

**Primera ejecución real, por separado:** pide un sí explícito antes de la primera ejecución que escribe en el destino real (archivar, enviar, modificar). Si incluye trabajo atrasado (por ejemplo, «todo diciembre»), dilo en la pregunta.

Si la persona prefiere hacer alguna parte ella misma, dale los pasos y anótalo en la ficha como «a cargo de la persona».

## 4. Cierre

Termina con tres partes cortas:
- **Qué quedó funcionando.**
- **Qué falta**, si algo quedó pendiente.
- **Cómo se usa en el día a día**, con una frase de ejemplo. Por ejemplo: «Cada mañana corre solo. Si quieres ver las decisiones pendientes, abre Codex en la carpeta y escribe «¿qué tengo pendiente?»».
