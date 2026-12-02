# Normalización de Bases de Datos 5

## Descripción

Este documento detalla el proceso de normalización de bases de datos para un sistema de gestión académica universitaria, recorriendo desde la tabla inicial sin normalizar (0FN) y la primera forma normal (1FN) hasta la segunda forma normal (2FN) y tercera forma normal (3FN), abarcando carreras, planes de estudio, asignaturas, correlatividades, profesores, ciclos lectivos, comisiones, alumnos, inscripciones, evaluaciones parciales y notas de parciales.

---

## Proceso de Normalización

### Normalización Forma 0 (0FN)

Tabla inicial con valores múltiples o campos compuestos:

* `codigo_carrera`, `Carrera_nombre / Titulo`, `duracion / estado`, `id_Plan_de_Estudio`, `Fecha_Inicio / Fecha_Final`, `id_Cod_Asignatura`, `Asignatura_nombre / Carga_horaria`, `id_Cod_Correlativa`, `id_ciclo`, `Año / Periodo`, `nombre_comision`, `Profesor_legajo`, `Profesor_datos`, `id_legajo_alumno`, `Alumno_datos`, `id_inscripcion`, `Fecha_insc / Condicion`, `id_Evaluacion`, `Parcial_datos / Nota`



### Primera Forma Normal (1FN)

Se atomizan los campos y se separan los registros en columnas individuales:

* `codigo_carrera`, `Carrera_nombre`, `id_Plan_de_Estudio`, `id_Cod_Asignatura`, `Asignatura_nombre`, `Carga_horaria`, `Año_cursada`, `id_Cod_Correlativa`, `id_ciclo`, `Año`, `Periodo`, `id_comision`, `nombre_comision`, `Profesor_legajo`, `Profesor_nombre`, `id_legajo_alumno`, `Alumno_nombre`, `id_inscripcion`, `id_Evaluacion`, `Nota`



---

## Estructura de Tablas y Atributos (2FN)

### 1. Carrera 2FN

* **PK (Clave Primaria):** `codigo_carrera`
* **Atributos:**
* `nombre`
* `titulo`
* `duracion`
* `estado`





### 2. Planes de Estudio 2FN

* **PK (Clave Primaria):** `id_Plan_de_Estudio`
* **FK (Claves Foráneas):** `codigo_carrera` (asociado a Carrera)
* **Atributos:**
* `fecha_inicio`
* `fecha_final`
* `estado`





### 3. Asignaturas 2FN

* **PK (Clave Primaria):** `id_Cod_Asignatura`
* **FK (Claves Foráneas):** `id_Plan_de_Estudio` (asociado a Planes de Estudio)
* **Atributos:**
* `Nombre`
* `Carga_horaria`
* `Año_cursada`





### 4. Correlatividades 2FN

* **FK (Claves Foráneas):**
* `id_Cod_Asignatura` (asociado a Asignaturas)
* `id_Cod_Correlativa` (asociado a Asignaturas)





### 5. Profesores 2FN

* **PK (Clave Primaria):** `legajo`
* **Atributos:**
* `Nombre`
* `Apellido`
* `DNI`
* `Teléfono`





### 6. Ciclo_Lectivo 2FN

* **PK (Clave Primaria):** `id_ciclo`
* **FK (Claves Foráneas):** `id_comision` (asociado a Comisiones)
* **Atributos:**
* `Año`
* `Periodo`
* `estado`





### 7. Comisiones 2FN

* **PK (Clave Primaria):** `id_comision`
* **FK (Claves Foráneas):**
* `id_Cod_Asignatura` (asociado a Asignaturas)
* `legajo` (asociado a Profesores)
* `id_ciclo` (asociado a Ciclo_Lectivo)


* **Atributos:**
* `nombre_comision`
* `cupo_maximo`





### 8. Alumnos 2FN

* **PK (Clave Primaria):** `id_legajo`
* **Atributos:**
* `Nombre`
* `Apellido`
* `DNI`
* `Correo`





### 9. Inscripciones 2FN

* **PK (Clave Primaria):** `id_inscripcion`
* **FK (Claves Foráneas):**
* `id_legajo` (asociado a Alumnos)
* `id_comision` (asociado a Comisiones)


* **Atributos:**
* `Fecha_de_Inscripcion`
* `Condicion`





### 10. Evaluaciones_Parciales 2FN

* **PK (Clave Primaria):** `id_Evaluacion`
* **FK (Claves Foráneas):** `id_comision` (asociado a Comisiones)
* **Atributos:**
* `numero_de_parcial`
* `Fecha`





### 11. Nota_Parciales 2FN

* **FK (Claves Foráneas):**
* `id_inscripcion` (asociado a Inscripciones)
* `id_Evaluacion` (asociado a Evaluaciones_Parciales)


* **Atributos:**
* `Nota`





---

## Estructura de Tablas y Atributos (3FN)

### 1. Carrera 3FN

* **PK (Clave Primaria):** `codigo_carrera`
* **Atributos:**
* `nombre`
* `titulo`
* `duracion`
* `estado`





### 2. Planes de Estudio 3FN

* **PK (Clave Primaria):** `id_Plan_de_Estudio`
* **FK (Claves Foráneas):** `codigo_carrera` (asociado a Carrera)
* **Atributos:**
* `fecha_inicio`
* `fecha_final`
* `estado`





### 3. Asignaturas 3FN

* **PK (Clave Primaria):** `id_Cod_Asignatura`
* **FK (Claves Foráneas):** `id_Plan_de_Estudio` (asociado a Planes de Estudio)
* **Atributos:**
* `Nombre`
* `carga_horaria`
* `año_cursada`





### 4. Correlatividades 3FN

* **FK (Claves Foráneas):**
* `id_Cod_Asignatura` (asociado a Asignaturas)
* `id_Cod_Correlativa` (asociado a Asignaturas)





### 5. Profesores 3FN

* **PK (Clave Primaria):** `legajo`
* **Atributos:**
* `Nombre`
* `apellido`
* `DNI`
* `teléfono`





### 6. Ciclo_Lectivo 3FN

* **PK (Clave Primaria):** `id_ciclo`
* **FK (Claves Foráneas):** `id_comision` (asociado a Comisiones)
* **Atributos:**
* `Año`
* `Periodo`
* `estado`





### 7. Comisiones 3FN

* **PK (Clave Primaria):** `id_comision`
* **FK (Claves Foráneas):**
* `id_Cod_Asignatura` (asociado a Asignaturas)
* `legajo` (asociado a Profesores)
* `id_ciclo` (asociado a Ciclo_Lectivo)


* **Atributos:**
* `nombre_comision`
* `cupo_maximo`





### 8. Alumnos 3FN

* **PK (Clave Primaria):** `id_legajo`
* **Atributos:**
* `Nombre`
* `apellido`
* `DNI`
* `Correo`





### 9. Inscripciones 3FN

* **PK (Clave Primaria):** `id_inscripcion`
* **FK (Claves Foráneas):**
* `id_legajo` (asociado a Alumnos)
* `id_comision` (asociado a Comisiones)


* **Atributos:**
* `Fecha_de_Inscripcion`
* `Condicion`





### 10. Evaluaciones_Parciales 3FN

* **PK (Clave Primaria):** `id_Evaluacion`
* **FK (Claves Foráneas):** `id_comision` (asociado a Comisiones)
* **Atributos:**
* `numero_de_parcial`
* `Fecha`





### 11. Nota_Parciales 3FN

* **PK (Clave Primaria):** `id_Evaluacion` *(figura marcada como PK en el diagrama)*
* **FK (Claves Foráneas):**
* `id_comision` (asociado a Comisiones)
* `id_inscripcion` (asociado a Inscripciones)


* **Atributos:**
* `Nota`





---

## Relaciones Principales

* **Carrera y Planes de Estudio:** Cada plan de estudio pertenece a una carrera identificada por `codigo_carrera`.
* **Planes de Estudio y Asignaturas:** Las asignaturas se integran a un plan de estudio mediante `id_Plan_de_Estudio`.
* **Asignaturas y Correlatividades:** La relación de correlatividad entre asignaturas se gestiona vinculando `id_Cod_Asignatura` con `id_Cod_Correlativa`.
* **Asignaturas, Profesores, Ciclo_Lectivo y Comisiones:** Cada comisión se asocia a una asignatura, un profesor a cargo y un ciclo lectivo.
* **Alumnos y Comisiones (`Inscripciones`):** Los alumnos se inscriben a las comisiones registrando fecha y condición mediante `id_legajo` e `id_comision`.
* **Comisiones, Evaluaciones_Parciales y Nota_Parciales:** Las instancias parciales y las calificaciones obtenidas por los alumnos se vinculan mediante las claves correspondientes de comisión, evaluación e inscripción.


<img width="3552" height="912" alt="Normalizacion 5 drawio" src="https://github.com/user-attachments/assets/16b927ec-2d1f-4119-85a0-517d68ef7aa4" />
