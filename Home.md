Welcome to the Electopy wiki!

Un resumen del RoadMap/Estrucutura

# Mapa Electoral

El primer objeto ha de ser el Mapa Electoral de esas elecciones. Para ello se necesita la siguiente informacion

1. Circunscripciones - Listado del nombre/codigo de todas las circunscripciones en juego en esas elecciones
2. Partidos - Listado del nombre de todos los partidos independientes en juego en esas elecciones
3. Reparto - El reparto de escaños en juego en cada circunscripcion en cada eleccion

# Elecciones

Unas **Elecciones**, dado un **Mapa Electoral**, deberia de tener la siguiente informacion

1. **Mapa Electoral**
2. Numero de Votos por *Circunscripcion* y *Partido*

# Resultado

Una vez tenemos unas Elecciones podemos calcular el diferentes metodos de resultado. Haria falta informacion como

1. **Mapa Electoral**
2. **Elecciones**

y los metodos darian informacion como

1. Reparto de Escaños por Circunscripcion
2. Partido mas votado por Circunscripcion
3. Composicion del Congreso de Diputados

Cada metodo puede tener una metodos de visualizacion diferente

# Transformacion

Un transformacion tomaria unas elecciones base, usaria unos parametros para transformar ese resultado y daria de vuelta unas elecciones nuevas. Los input son 

1. **Elecciones**
2. Porcentaje de votos que se trasvasan de Partido A a Partido B

# Comparacion

Metodos para comparar los **Resultados** de dos elecciones con el mismo **Mapa Electoral**. Hace falta

1. **Elecciones** 1
2. **Elecciones** 2

La comparacion tendria unos metodos para ver las diferencias de **Resultado** con visualizacion