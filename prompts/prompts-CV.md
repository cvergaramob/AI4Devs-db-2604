# Detalle de prompts utilizados para resolver el ejercicio

---

## PROMPT 1 (Cursor - Agent Auto)

```text
Actúa como arquitecto de datos senior especializado en PostgreSQL y Prisma.

Analiza:
1. El modelo actual de Prisma: @backend/prisma/schema.prisma
2. El ERD objetivo: @backend/docs/bdLTI-ERD.md

Analiza detalladamente el modelo actual y el modelo del ERD. Genera una lista de los cambios necesarios en el modelo actual para incorporar los nuevos objetos definidos en el modelo objetivo.

RESTRICCIONES:
No generes código todavía.
Limitate a cumplir estrictamente con el ERD sin redefinir nada.
No se eliminan objetos existentes en el modelo actual, se analiza lo que falta incorporar sin eliminar lo existente.
```

---

## PROMPT 2 (Cursor - Agent Auto)

```text
Actúa como un arquitecto de datos senior especializado en Prisma ORM y PostgreSQL.

Genera las modificaciones enumeradas sobre el archivo schema.prisma aplicando buenas prácticas Prisma/PostgreSQL.

Restricciones:
- No diseñes nada nuevo, implementa exactamente lo que ya analizamos.
- No ejecutes la migración, sólo limítate a modificar schema.prisma.
```

---

## PROMPT 3 (Cursor - Agent Auto)

```text
Apruebo los cambios en schema.prisma, ahora genera la migración de Prisma correspondiente a los cambios realizados.
No ejecutes la migración hasta que yo la revise y te de el ok para avanzar.
```

---

## PROMPT 4 (Cursor - Agent Auto)

```text
Ejecuta la migración add-recruitment-domain.
```
