# Práctica de animaciónes interfaces

## PARTE 3: El Almacén de Curvas Bézier

### 1. La cadena exacta de tu función cubic-bezier() para el botón elástico.

La curva que he utilizado para el botón del play que es svg en vez de un icono es está:

`transition: transform 0.4s cubic-bezier(0.34, 1.8, 0.64, 1);`

y justamente esta en la clase  .medio en la propiedad de transition:

`.medio {
  padding: 10px;
  background-color: var(--rosa);
  border-radius: 50%;
  transition: transform 0.4s cubic-bezier(0.34, 1.8, 0.64, 1);
}`

### 2. Explica matemáticamente qué significan los puntos que pusiste que superan el valor 1.0 o bajan de 0.0, y cómo se traduce eso visualmente en la pantalla del navegador.

Tiene cuatro numeros que son los que forman la animación del muelle.Los valores X tiene que estar entre el 0 y 1 y son los que controlan como va avanado la animación los Y controlan como se va moviendo la animación , en mi caso yo pongo el valor 1.8 que al ser mayor que 1 lo que hace es que la animación pueda crear el efecto muelle que se pide es decir que cambia de tamaño y despues rebota.Cuando pasa el ratón por encima por el hover que pusimos crece de forma gradual y cuando termina vuelva a la forma inicial que tenía.