# 🎓 Examen Parcial: Bases de Datos II - ConnectU

Solución al examen parcial de Bases de Datos II de la Universidad Da Vinci de Guatemala. El proyecto implementa un modelo para la red social universitaria "ConnectU" utilizando Neo4j y Redis.

**Autor:** William Cardona
**Carnet:** 202304221

---

## Descripción del Proyecto

El caso de estudio "ConnectU" requiere modelar una red social académica donde los estudiantes pueden seguirse, unirse a grupos de estudio, recomendar profesores y más. La solución utiliza:

* **Neo4j (Base de Datos de Grafos):** Para modelar y consultar las relaciones complejas entre estudiantes, grupos, cursos y profesores.
* **Redis (Base de Datos Clave-Valor):** Para manejar datos de acceso rápido y temporal, como sesiones, caché y rankings de popularidad.

## Tecnologías Utilizadas

* [Neo4j (Cypher)](https://neo4j.com/)
* [Redis](https://redis.io/)

---

## Estructura del Repositorio

* `neo4j-setup.cypher`: Script con los comandos `CREATE` para poblar la base de datos de Neo4j con datos de ejemplo.
* `neo4j-queries.cypher`: Contiene las 3 consultas Cypher (`MATCH`) utilizadas para resolver las preguntas de la Sección II-A.
* `redis-commands.txt`: Lista de comandos de ejemplo ejecutados en Redis para la Sección II-B.

---

## Sección II-A: Modelado y Consultas Neo4j

### Modelo del Grafo

El modelo se compone de los siguientes nodos y relaciones:

* **Nodos:**
    * `(:Estudiante {nombre: "..."})`
    * `(:GrupoDeEstudio {nombre: "..."})`
    * `(:Curso {nombre: "..."})`
    * `(:Profesor {nombre: "..."})`
* **Relaciones:**
    * `(:Estudiante) - [:SIGUE] -> (:Estudiante)`
    * `(:Estudiante) - [:PERTENECE_A] -> (:GrupoDeEstudio)`
    * `(:GrupoDeEstudio) - [:ASOCIADO_A] -> (:Curso)`
    * `(:Estudiante) - [:RECOMIENDA] -> (:Profesor)`

### Consultas Cypher

Las consultas para resolver los problemas se encuentran en `neo4j-queries.cypher`:
1.  Encontrar los compañeros de grupo de 'Juan Pérez'.
2.  Contar cuántos estudiantes recomiendan al profesor 'Carlos García'.
3.  Obtener los grupos asociados al curso 'Bases de Datos II'.

---

## Sección II-B: Uso de Redis

Se propusieron y ejecutaron varios comandos en Redis para demostrar su uso en casos de alta velocidad:

* **Perfiles de Usuario (HASH):** Almacenar datos de un perfil de usuario.
* **Sesiones (STRING):** Guardar un token de sesión.
* **Miembros de Grupo (SET):** Almacenar listas de miembros únicos.
* **Cursos Visitados (LIST):** Usando `LPUSH` y `LTRIM` para mantener un historial de las últimas 5 visitas.
* **Grupos Populares (SORTED SET):** Usando `ZINCRBY` y `ZREVRANGE` para implementar un ranking (leaderboard).

---

## Sección III: Análisis y Diseño Avanzado

Para la funcionalidad de "recomendaciones personalizadas", se propuso una estrategia combinada:

1.  **Modelado en Neo4j:** Se enriquece el grafo añadiendo un nodo `(:Interes)` para conectar los intereses de estudiantes y grupos.
2.  **Estrategia Híbrida (Neo4j + Redis):**
    * **Neo4j** realiza un cálculo pesado (ej. cada noche) para generar las recomendaciones para todos los usuarios.
    * **Redis** almacena estos resultados pre-calculados en un caché.
    * La **aplicación** lee las recomendaciones instantáneamente desde Redis, brindando una experiencia de usuario rápida.

Esta estrategia aprovecha el poder de Neo4j para análisis de grafos y la velocidad de Redis para la entrega de datos.