# Tarea 1 - Réplica de Sitio Web

**Estudiante:** María Félix Cabezas Espinoza


## Concepto CSS Explicado: Especificidad vs Cascada

En el archivo `styles.css` se incluye un comentario demostrativo que explica cómo la **especificidad prevalece sobre el orden (cascada)**:

```css
/* Demostración de especificidad en CSS:
   
   El selector ".card h3" tiene una especificidad MAYOR (2 puntos: 1 por clase + 1 por elemento)
   comparado con el selector "h3" que tiene especificidad MENOR (1 punto: solo elemento).
   
   Resultado: Aunque el h3 { } está definido al final, los h3 dentro de .card
   mantienen "color: white" porque la especificidad más alta siempre gana,
   sin importar el orden en que aparecen en el código CSS (cascada).
   
   Esto demuestra que la ESPECIFICIDAD es más importante que el ORDEN. */
```


## Capturas de Pantalla

### Original vs Resultado

#### Sitio Original

![Sitio original](./src/img/PaginaOriginal.jpg)

#### Resultado Final

![Replica final](./src/img/ResultadoFinal.png)


