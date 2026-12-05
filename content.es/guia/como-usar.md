---
title: "Cómo usar el curso"
weight: 10
---

# Cómo usar el curso

## Cómo es cada unidad

| Página | Qué hay | Cómo usarla |
|---|---|---|
| **Aprende** | La explicación, con dibujos, comparaciones con cosas cotidianas y cajas **Pruébalo** | Lee con la terminal abierta. Cada **Pruébalo** se hace en el momento: son dos o tres órdenes |
| **Practica** | Ejercicios de menos a más, con la **solución escondida** y un reto final | Haz el ejercicio, comprueba con la lista y solo entonces abre la solución |

Y en cada página de **Aprende**:

- **Lo que vas a aprender** al principio, para saber adónde vas.
- **Errores típicos** con el mensaje exacto que verás y cómo se arregla.
- **Resumen en cinco líneas** y un **test** de autoevaluación que se corrige solo.

## Un método que funciona

```mermaid
flowchart LR
    L[Lee la idea] --> P[Pruébalo<br/>en la terminal]
    P --> C{¿Sale lo<br/>esperado?}
    C -- sí --> R[Rómpelo a propósito:<br/>cambia algo y mira qué pasa]
    C -- no --> E[Lee el error<br/>y la tabla de errores típicos]
    E --> P
    R --> S[Sigue]
```

> [!TIP]
> **Rómpelo a propósito.** Cuando algo funcione, cambia un detalle (otro puerto, un nombre mal escrito, borra el contenedor) y observa el resultado. Los errores que provocas tú a propósito son los que luego reconoces al instante.

## Las cajas de colores

> [!NOTE]
> **Nota.** Un detalle que amplía la explicación.

> [!TIP]
> **Pruébalo / Consejo.** Algo para hacer ahora o una forma mejor de hacerlo.

> [!IMPORTANT]
> **Clave.** Si solo te quedas con una idea de la sección, que sea esta.

> [!WARNING]
> **Atención.** Un error frecuente.

> [!CAUTION]
> **Peligro.** Esta orden borra datos o expone un servicio.

## Si te atascas

1. **Lee el mensaje de error entero**, especialmente la última línea.
2. Busca el mensaje en la tabla de **errores típicos** de la unidad.
3. Mira los registros: `docker logs nombre-del-contenedor`.
4. Empieza de cero sin miedo: borrar un contenedor y crearlo otra vez es normal en Docker.
