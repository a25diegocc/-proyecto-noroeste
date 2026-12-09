# Catálogo de requisitos – Modernización informática de Noroeste Diseño S.L.

## 1. Requisitos funcionales

A partir de las necesidades del cliente y de las declaraciones recogidas en la reunión inicial, se definen los siguientes requisitos funcionales agrupados por ámbitos:

| ID | Ámbito | Descripción del requisito | Prioridad (MoSCoW) |
| --- | --- | --- | --- |
| **RF01** | Almacenamiento compartido | El sistema debe proporcionar un repositorio centralizado de archivos accesible desde todos los puestos de la red local para eliminar el almacenamiento disperso y las versiones duplicadas. | **Must** |
| **RF02** | Almacenamiento compartido | La estructura de carpetas compartidas debe organizarse por departamentos (Técnico, Administración y Dirección/Comercial) y proyectos, permitiendo el trabajo colaborativo con archivos de gran tamaño. | **Must** |
| **RF03** | Gestión de usuarios y permisos | El sistema debe permitir la gestión centralizada de cuentas de usuario y grupos correspondientes a los 20 trabajadores de la empresa. | **Must** |
| **RF04** | Gestión de usuarios y permisos | La solución debe aplicar listas de control de acceso (permisos de lectura, escritura y denegación) para garantizar que la documentación confidencial de Administración y Dirección sea accesible únicamente por personal autorizado. | **Must** |
| **RF05** | Copias de seguridad | El sistema debe ejecutar copias de seguridad de forma automática y programada sobre toda la información centralizada, eliminando la dependencia de procesos manuales. | **Must** |
| **RF06** | Copias de seguridad | La solución debe permitir la restauración íntegra o granular (por archivo o carpeta) de los datos respaldados ante borrados accidentales o fallos del sistema. | **Must** |
| **RF07** | Acceso remoto | El sistema debe habilitar un canal de acceso remoto seguro que permita a los empleados autorizados conectarse desde fuera de la oficina a los recursos compartidos de la empresa. | **Should** |
| **RF08** | Monitorización | La infraestructura debe contar con un servicio de supervisión capaz de comprobar continuamente el estado de los servidores, el almacenamiento y los servicios críticos. | **Should** |
| **RF09** | Monitorización | El sistema de supervisión debe generar y enviar notificaciones o alertas automáticas cuando se detecte una caída de servicio, un fallo de copia de seguridad o falta de espacio en disco. | **Could** |
| **RF10** | Gestión documental | La plataforma de archivos podría incorporar un control básico de historial de versiones para recuperar modificaciones anteriores de los planos y documentos técnicos. | **Could** |

## 2. Requisitos no funcionales

| ID | Categoría | Descripción del requisito | Prioridad (MoSCoW) |
| --- | --- | --- | --- |
| **RNF01** | Capacidad | El sistema de almacenamiento centralizado debe contar con una capacidad útil superior a los 2 TB actuales (aprovechando o ampliando los 4 TB existentes) para albergar los datos migrados y absorber el crecimiento a corto y medio plazo. | **Must** |
| **RNF02** | Seguridad | El acceso a los recursos compartidos y el tráfico de acceso remoto deben realizarse mediante canales cifrados y autenticación individual por usuario, impidiendo accesos anónimos. | **Must** |
| **RNF03** | Rendimiento | La transferencia de archivos de gran tamaño (planos y modelos de arquitectura e ingeniería) en la red local debe operar sobre la infraestructura Ethernet Gigabit existente sin degradar la fluidez del trabajo simultáneo de los 12 técnicos. | **Must** |
| **RNF04** | Disponibilidad y continuidad | La migración y puesta en marcha de la nueva infraestructura debe realizarse minimizando las interrupciones durante la jornada laboral, evitando paradas de actividad de varios días. | **Must** |
| **RNF05** | Escalabilidad | La arquitectura implantada debe permitir ampliar en el futuro la capacidad de almacenamiento, el número de cuentas de usuario y nuevos servicios sin necesidad de rediseñar el sistema desde cero. | **Should** |
| **RNF06** | Recuperación ante fallos | Las copias de seguridad deben garantizar un punto de recuperación (RPO) máximo de 24 horas mediante respaldos diarios automáticos, almacenando al menos una copia aislada de los datos en producción. | **Must** |
| **RNF07** | Mantenibilidad | Toda la infraestructura resultante debe quedar documentada mediante esquemas de red, inventario de activos y manuales operativos que permitan su administración por personal técnico externo. | **Should** |

## 3. Justificación de la priorización (Método MoSCoW)

* **RF01 y RF05 (Must – Imprescindible):** La centralización de los ~2 TB dispersos y la automatización de las copias de seguridad son el núcleo del encargo. Sin estos dos requisitos no se resuelve el riesgo crítico de pérdida de información de clientes señalado por el Director ni el problema de versiones duplicadas del departamento técnico.
* **RF07 (Should – Importante):** El acceso remoto seguro es una necesidad real para los empleados que teletrabajan, pero su despliegue puede realizarse en una segunda fase dentro de las seis semanas una vez asegurada la infraestructura local, los permisos y las copias de seguridad.
* **RF10 (Could – Deseable):** Aunque el responsable técnico mencionó trabajar con distintas versiones de un mismo archivo, la centralización de carpetas (RF01/RF02) ya mitiga el problema principal; un sistema avanzado de versionado aporta valor añadido, pero no es indispensable para cumplir los objetivos mínimos dentro del presupuesto.

## 4. Restricciones del proyecto

| Restricción | Implicaciones para el desarrollo del proyecto |
| --- | --- |
| **Presupuesto máximo de 8.000 €** | Condiciona la selección de equipamiento y licencias. Impide renovar toda la infraestructura y obliga a priorizar soluciones eficientes en costes y a aprovechar el hardware actual. |
| **Plazo máximo de ejecución de 6 semanas** | Exige un calendario ajustado con hitos semanales definidos y limita la inclusión de funcionalidades secundarias que puedan retrasar la entrega final. |
| **Reutilización del equipamiento existente** | La solución debe integrarse con los 20 ordenadores con Windows 11, el servidor físico de 5 años, el NAS de 4 TB, la red Gigabit y la fibra de 600 Mbps, siempre que su estado técnico sea apto tras la auditoría. |
| **Integridad de los datos actuales (~2 TB)** | Impide realizar formateos o migraciones destructivas sin verificación previa; requiere un inventario y respaldo inicial antes de mover cualquier archivo de los puestos de trabajo. |
| **Mínima interrupción de la jornada laboral** | Obliga a programar las tareas críticas (migración masiva de datos, cortes de red o cambios de configuración en los puestos) fuera del horario comercial o de forma escalonada por departamentos. |
| **Ausencia de departamento informático propio** | La solución implantada debe ser estable, automatizada y fácil de administrar, además de incluir documentación clara para el mantenimiento futuro. |

## 5. Criterios de aceptación

* **Para RF04 (Control de permisos por departamento):**
  * *Prueba a realizar:* Iniciar sesión en un equipo con una cuenta perteneciente al *Departamento Técnico* e intentar abrir, modificar o eliminar un documento alojado en la carpeta compartida del *Departamento de Administración*. Posteriormente, repetir la prueba con una cuenta de *Administración*.
  * *Condición de aceptación:* El sistema debe denegar el acceso al usuario técnico y permitir la lectura y escritura únicamente al usuario autorizado de Administración.
* **Para RF05 (Copias de seguridad automatizadas):**
  * *Prueba a realizar:* Verificar la programación de tareas de respaldo y comprobar la ejecución automática tras cumplirse el horario establecido, realizando a continuación una prueba de restauración de un archivo de muestra eliminado previamente.
  * *Condición de aceptación:* La copia debe completarse sin errores ni intervención manual dentro de la ventana programada, y el archivo restaurado debe recuperarse íntegro en su ubicación original.
* **Para RF07 (Acceso remoto seguro):**
  * *Prueba a realizar:* Desde una conexión externa a la red de la oficina, establecer conexión mediante el canal remoto con las credenciales de un empleado autorizado y acceder a una carpeta compartida de su departamento.
  * *Condición de aceptación:* La conexión debe autenticarse correctamente, cifrar el tráfico y permitir abrir un archivo compartido en tiempo razonable, rechazando cualquier intento de conexión con credenciales no válidas o no autorizadas.

## 6. Información pendiente de confirmar con el cliente

Antes de iniciar el diseño técnico detallado de la solución, es necesario aclarar los siguientes puntos con la dirección y los responsables de Noroeste Diseño S.L.:

1. **Estado técnico y garantías del hardware actual:** ¿Cuáles son las especificaciones exactas (procesador, memoria RAM, capacidad libre y estado de los discos) del servidor físico de cinco años y del dispositivo NAS de 4 TB para confirmar si pueden reutilizarse en producción o destinarse únicamente a copias de seguridad?
2. **Número de usuarios simultáneos en teletrabajo y dispositivos utilizados:** ¿Cuántos de los 20 empleados necesitan acceso remoto de forma concurrente y si utilizarán portátiles corporativos o equipos personales desde sus domicilios?
3. **Política de retención y copia externa (off-site):** ¿Cuánto tiempo histórico desean conservar las versiones de las copias de seguridad y si requieren que exista una copia adicional fuera de las instalaciones físicas de la oficina (por ejemplo, en la nube) frente a robos o incendios?
4. **Horario laboral y ventanas de mantenimiento:** ¿Cuál es el horario exacto de apertura y cierre de la oficina y si existe disponibilidad para realizar la migración de los 2 TB durante tardes o fines de semana sin afectar a la producción?