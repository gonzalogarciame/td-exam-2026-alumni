*Grado en Ingeniería Matemática e Inteligencia Artificial - Tecnologías para la digitalización*
*Examen práctico, convocatoria de abril 2026*

# Instrucciones Generales

* La práctica se realizará de forma individual.
* Se debe entregar un breve documento y/o repositorio con los archivos utilizados así como pantall*Grado en Ingeniería Matemática e Inteligencia Artificial - Tecnologías para la digitalización*
*Examen práctico, convocatoria de abril 2026*

# Instrucciones Generales

* La práctica se realizará de forma individual.
* Se debe entregar un breve documento y/o repositorio con los archivos utilizados así como pantallazos de toda creación/modificación de recursos realizada mediante la consola web. **Enviarlo por email a jvherrera@comillas.edu**
* La validación de los retos será realizada "en vivo" por el profesor.
* Se permite consultar la documentación de la asignatura así como la documentación oficial de Google Cloud Computing.
* El cuestionario teórico está en `examen_td_2026_abril.md`.
* **Tiempo:** 90 minutos

# Requisitos

* Proyecto de Google Cloud `imat-td-2026-<TU_ID>`.
* Rama `simulacro` del repositorio https://github.com/gonzalogarciame/td-exam-2026-alumni
* La aplicación se despliega en el namespace `default`. No se debe modificar el código de los microservicios.

# Challenge 1: Los cimientos

**Objetivo:** Crear con Terraform un clúster de GKE, completando los ficheros de `terraform/`.

* **Requisitos:**
    * Región `us-central1`, zona `us-central1-a` y red `default`.
    * Clúster zonal llamado `<tu-nombre>-td2026`, con 2 nodos `e2-small`.

**IMPORTANTE:** No añadir ningún `default` en `variables.tf`; los valores van en `terraform.tfvars`.

# Challenge 2: La puerta de entrada

**Objetivo:** Desplegar **2 réplicas** del microservicio `api-gw` y exponerlo al mundo exterior en el puerto **80**. El despliegue debe llamarse **deploy-api** y el servicio **svc-api**.

# Challenge 3: Para toda la vida…

**Objetivo:** Desplegar los microservicios con estado para que sus datos sobrevivan al reinicio o borrado de un Pod.

* **Requisitos:**
    * Un StatefulSet **sts-router** con 1 réplica y otro **sts-storage** con 1 réplica.
    * Cada réplica tiene su propio volumen de **1Gi**, aprovisionado dinámicamente, con modo de acceso `ReadWriteOnce` y montado en `/data`.

# Challenge 4: Que se encuentren

**Objetivo:** Comunicar los tres microservicios entre sí.

* **Tarea:** Crear los servicios **svc-router** y **svc-storage**, accesibles solo desde dentro del clúster.

# Challenge 5: A mano no se toca

**Objetivo:** Configurar un Workflow en GitHub Actions que se dispare automáticamente cada vez que se haga un push a la rama `simulacro`. El pipeline debe construir y subir las tres imágenes a `gcr.io`, con las etiquetas `$GITHUB_SHA` y `latest`, y aplicar todos los archivos YAML en el clúster de GKE. **(No se debe incluir la creación del clúster).**

* **Requisito:** Usar las variables `GCP_PROJECT_ID`, `GKE_CLUSTER` y `GKE_ZONE` y el secreto `GCP_SA_KEY`.

**Verificación:** Realizar un cambio menor (en un fichero README.md, por ejemplo), ejecutar `git push` y mostrar cómo GitHub Actions realiza el despliegue automáticamente.

# Challenge 6: La prueba del algodón

**Objetivo:** Demostrar que la aplicación funciona.

* **Tarea:** Crear 6 usuarios y consultarlos.
  `curl -X POST http://<IP>/user/1 -H "Content-Type: application/json" -d '{"name":"Ana","age":22}'`
* **Requisito:** Escalar `sts-storage` a 3 réplicas, crear otros 6 usuarios y explicar cómo se reparten.

**Verificación:** Borrar un pod de storage y comprobar que sus usuarios siguen disponibles.
azos de toda creación/modificación de recursos realizada mediante la consola web. **Enviarlo por email a jvherrera@comillas.edu**
* La validación de los retos será realizada "en vivo" por el profesor.
* Se permite consultar la documentación de la asignatura así como la documentación oficial de Google Cloud Computing.
* El cuestionario teórico está en `examen_td_2026_abril.md`.
* **Tiempo:** 90 minutos

# Requisitos

* Proyecto de Google Cloud `imat-td-2026-<TU_ID>`.
* Rama `simulacro` del repositorio https://github.com/gonzalogarciame/td-exam-2026-alumni
* La aplicación se despliega en el namespace `default`. No se debe modificar el código de los microservicios.

# Challenge 1: Los cimientos

**Objetivo:** Crear con Terraform un clúster de GKE, completando los ficheros de `terraform/`.

* **Requisitos:**
    * Región `us-central1`, zona `us-central1-a` y red `default`.
    * Clúster zonal llamado `<tu-nombre>-td2026`, con 2 nodos `e2-small`.

**IMPORTANTE:** No añadir ningún `default` en `variables.tf`; los valores van en `terraform.tfvars`.

# Challenge 2: La puerta de entrada

**Objetivo:** Desplegar **2 réplicas** del microservicio `api-gw` y exponerlo al mundo exterior en el puerto **80**. El despliegue debe llamarse **deploy-api** y el servicio **svc-api**.

# Challenge 3: Para toda la vida…

**Objetivo:** Desplegar los microservicios con estado para que sus datos sobrevivan al reinicio o borrado de un Pod.

* **Requisitos:**
    * Un StatefulSet **sts-router** con 1 réplica y otro **sts-storage** con 1 réplica.
    * Cada réplica tiene su propio volumen de **1Gi**, aprovisionado dinámicamente, con modo de acceso `ReadWriteOnce` y montado en `/data`.

# Challenge 4: Que se encuentren

**Objetivo:** Comunicar los tres microservicios entre sí.

* **Tarea:** Crear los servicios **svc-router** y **svc-storage**, accesibles solo desde dentro del clúster.

# Challenge 5: A mano no se toca

**Objetivo:** Configurar un Workflow en GitHub Actions que se dispare automáticamente cada vez que se haga un push a la rama `simulacro`. El pipeline debe construir y subir las tres imágenes a `gcr.io`, con las etiquetas `$GITHUB_SHA` y `latest`, y aplicar todos los archivos YAML en el clúster de GKE. **(No se debe incluir la creación del clúster).**

* **Requisito:** Usar las variables `GCP_PROJECT_ID`, `GKE_CLUSTER` y `GKE_ZONE` y el secreto `GCP_SA_KEY`.

**Verificación:** Realizar un cambio menor (en un fichero README.md, por ejemplo), ejecutar `git push` y mostrar cómo GitHub Actions realiza el despliegue automáticamente.

# Challenge 6: La prueba del algodón

**Objetivo:** Demostrar que la aplicación funciona.

* **Tarea:** Crear 6 usuarios y consultarlos.
  `curl -X POST http://<IP>/user/1 -H "Content-Type: application/json" -d '{"name":"Ana","age":22}'`
* **Requisito:** Escalar `sts-storage` a 3 réplicas, crear otros 6 usuarios y explicar cómo se reparten.

**Verificación:** Borrar un pod de storage y comprobar que sus usuarios siguen disponibles.
