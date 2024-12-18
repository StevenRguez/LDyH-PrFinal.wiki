# TizónTools
![TizonToolsColor](https://github.com/user-attachments/assets/9eb8cb74-f364-4bf3-bec0-7a6bf6432c78)
## Introducción
Este documento está enfocado para explicar el proyecto **TizónTools** en el cual explicaremos con grandes detalles los principales detalles de la práctica en la cual implementamos el popular juego de cartas del "UNO" en la que desde terminal, al lanzar el ejecutable se creará una pantalla nueva.

Enlace al código principal de donde se seleccionó el código: [https://github.com/danielmai/Bingo.git](https://github.com/danielmai/Bingo.git)

**Miembros del equipo**
- Pablo García Pérez alu0101496139@ull.edu.es 
- Steven Rodríguez Morales alu0101477381@ull.edu.es
- María Ferrándiz Díaz alu0101475899@ull.edu.es

En esta se mostrarán dos jugadores en la cual cada uno de ellos tendrá una mano de cartas diferentes de forma aleatoria. A partir de este momento cada jugador tendrá un turno en el que podrá jugar una carta o robar en caso de no tener ninguna posible jugada.

Entre los posibles movimientos que podrá hacer son:
- Tirar una carta del mismo color que la que está presente en el tablero
- Tirar una carta con el mismo número que la que está presente en el tablero
- Tirar una carta con habilidad especial
- Coger carta (si no se tiene ninguna de las anteriores) y pasar turno

El juego se considerará cuando uno de los jugadores le quede una carta y seleccione el botón "UNO" y posteriormente la juegue para quedarse sin cartas. Ganando de esta forma la partida
---
## Secciones Principales
### 1. Cambios solicitados en la implementación del código:
- Implementación de contador de movimientos
- Implementación de tiempo de partida

### 2. Compilación del código
Para poder compilar el código se tienen dos formas principales. En caso de querer ejecutarlo directamente desde un IDE se puede hacer dándole al botón de play desde el main. En caso de querer hacerlo desde comando se tiene que ejecutar unos comandos en específico el cual es el siguiente:
java -cp .\target\LABgrupal-1.0-SNAPSHOT.jar .\src\main\java\UnoApp.java

### Implementación de contador de movimientos y tiempo
Para esta implementación creamos una clase nueva "GameUI" en la cual creamos a parte una ventana nueva en la cual vamos mostrando en tiempo real los movimientos realizados por cada uno de los jugadores por separado. Además cuando termine el juego, se mostrará el tiempo final que se ha tomado durante la partida. Aquí se puede ver un ejemplo de como se vería

![image](https://github.com/user-attachments/assets/b4523605-cb2b-411c-8590-26f5646e7a9f)
  
_____
En esta se puede ver como se va mostrando los movimientos de cada jugador de forma independiente además del tiempo que tomó terminar la partida
