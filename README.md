MongoDB y Redis — Guía Completa Explicada
Contenido

1. Bases de datos NoSQL vs SQL

2. Rol de MongoDB

3. Conceptos claves en MongoDB

4. Esquema flexible en MongoDB

5. Redis como data structure server

6. Tipos de datos en Redis

7. Laboratorio Turnos

8. Laboratorio Tamagochi

9. Diseño propio con MongoDB + Redis

10. Reflexión final

1. ¿Qué es una base de datos NoSQL y cómo se diferencia de una SQL?

Una base de datos NoSQL permite trabajar con datos que no siguen el modelo clásico de tablas. Su prioridad es la flexibilidad y la escalabilidad en entornos modernos.

Diferencias conceptuales clave
1️Modelo de datos

SQL: estructuras rígidas basadas en tablas, columnas y filas

NoSQL: permite documentos, grafos, colecciones, clave–valor, etc.

2️Escalabilidad

SQL: escala verticalmente (máquinas más potentes).

NoSQL: escala horizontalmente (más nodos trabajando en paralelo).

2. ¿Qué papel cumple MongoDB dentro del mundo NoSQL?

MongoDB es una base de datos orientada a documentos, donde cada elemento se almacena usando JSON/BSON. Esto lo vuelve muy natural para aplicaciones modernas.

Ventajas para manejar JSON/BSON

BSON está optimizado para lectura/escritura en máquina.

Permite documentos con datos anidados.

No requiere definir un esquema fijo.

3. Base de datos, colección y documento en MongoDB

MongoDB se organiza así:

Base de datos

Conjunto completo de colecciones.

Colección

Grupo de documentos relacionados.

Documento

Registro individual en formato JSON/BSON.

Ejemplo de documento JSON
{
  "nombre": "Diana",
  "edad": 20,
  "cursos": ["Bases de Datos", "Programación"],
  "activo": true
}

4. Ventajas del esquema flexible en MongoDB
✔ Ventajas

Admite evolución rápida: puedes agregar o quitar campos sin migraciones complejas.

Documentos heterogéneos: todos no necesitan tener la misma forma.

Riesgo

Si no hay validaciones, puede aparecer inconsistencia entre documentos.

5. ¿Qué es Redis y por qué se le llama “data structure server”?

Redis es un motor en memoria, ultra rápido, capaz de manejar estructuras complejas más allá del típico almacenamiento clave–valor.

Tipos de estructuras que soporta Redis

Strings

Hashes

Lists

Sets

Sorted Sets

(y otros más avanzados como streams, bitmaps y hyperloglogs)

6. Tipos de datos de Redis: uso y ejemplos
A) Lists
¿Cómo funcionan?

Son listas ordenadas donde los elementos se agregan al inicio o final.

🛠 Comandos importantes
LPUSH lista valor
RPUSH lista valor
LPOP lista
LRANGE lista 0 -1

Caso de uso

Ideal para implementar colas de tareas o guardar un historial de eventos.

B) Sorted Sets
¿Cómo funcionan?

Cada elemento tiene un score que define su orden.

Comandos importantes
ZADD ranking 50 "Ana"
ZINCRBY ranking 10 "Ana"
ZRANGE ranking 0 -1 WITHSCORES

Caso de uso

Perfecto para rankings, como el puntaje de jugadores.

7. ¿Qué se guarda en el laboratorio de Turnos (MongoDB + Redis)?
MongoDB almacena información persistente

Usuarios

Turnos históricos

Datos que deben sobrevivir reinicios

Redis acelera información temporal

Contador del turno actual

Próximo turno

Consultas repetitivas de alto tráfico

8. Proyecto Tamagochi: ¿qué va en cada motor?
MongoDB guarda datos estables

Nombre

Configuración

Fecha de creación

Historial importante

Redis maneja estados dinámicos

Hambre

Energía

Felicidad

Timers

Actualizaciones constantes

9. Diseño propio: criterios para dividir entre MongoDB y Redis
Decisión clave

MongoDB: todo lo que debe guardarse a largo plazo.

Redis: lo que cambia todo el tiempo o debe responder en milisegundos.

Ejemplo de dato que va en MongoDB
{
  "usuario": "Laura",
  "email": "laura@example.com",
  "fecha_registro": "2025-12-02"
}

Ejemplo de dato que va en Redis
INCR contador_visitas_home

10. Reflexión final
¿Cuándo usar MongoDB como base principal?

Cuando necesito:

Datos persistentes

Documentos complejos

Flexibilidad en la estructura

Ejemplo: turnos guardados o datos del tamagochi.

¿Cuándo usar Redis como apoyo?

Cuando necesito:

Cache

Sesiones

Colas

Rankins

Contadores rápidos

Ejemplo:
Turno actual en el sistema o estados del tamagochi que cambian por segundos.