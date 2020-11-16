# Zion Escape - Hito 2

La presente página describe los requisitos necesarios para el satisfactorio cumplimiento del **Hito 2** del Trabajo Final del curso de **Programación II** (CC67), a cargo del profesor **Ricardo Eugenio Gonzales Valenzuela**.

## Integrantes del equipo

- Diego Albitres Blondet - (U202015652 - [GitHub](https://github.com/dalbitresb12))
- Ángel Omar Meneses Torres - (U202010349 - [GitHub](https://github.com/amenes12))
- Yamile del Rocio Izaguirre Braul - (U202016866 - [GitHub](https://github.com/IzaYam))
- Franco Galindo Alvarez - (U202010807 - [GitHub](https://github.com/FrowsyFrog))

## Compilación y ejecución del proyecto

Para una compilación exitosa, se requiere de preferencia **Visual Studio 2019**. Asimismo, debe estar instalado el paquete de .NET Framework v4.8, ya que el proyecto necesita de las librerías en aquella versión de .NET Framework.

Asimismo, se brinda también en _GitHub Releases_ ejecutables precompilados para ambas arquitecturas (32bits y 64bits). _Ver más en [GitHub Releases](https://github.com/dalbitresb12/zion-escape/releases/tag/v1.0.0)._

## Movimiento de los personajes

Hemos implementado la lógica correspondiente para movilizar por la pantalla al personaje principal según las teclas presionadas <kbd>W</kbd><kbd>A</kbd><kbd>S</kbd><kbd>D</kbd>. Además, el movimiento de los NPC (_Non-playable character_), quienes automáticamente siguen bien al jugador o a otro _NPC_. Para ello, utilizamos lógicas del algoritmo A* (_pathfinding_). Este fue desarrollado primero en una versión de prueba utilizando como lenguaje C#. El repositorio de demostración se puede encontrar [aquí](https://github.com/dalbitresb12/pathfinder-cs/).

<details>
<summary>Click para ver GIFs</summary>

### Demo del _Pathfinder_

![Pathfinder Demo 1](https://github.com/dalbitresb12/pathfinder-cs/blob/main/.github/demo.gif?raw=true)

### _Pathfinder_ aplicado a nuestro juego

![Pathfinder Demo 2](https://github.com/dalbitresb12/zion-escape/blob/main/.github/IMGS/demo-hito2.gif?raw=true)

</details>

## Generación del mapa/laberinto [WIP]

El trabajo de la generación de mapas consiste en una generación basada en mazmorras o _dungeons_. El trabajo ha sido realizado en conjunto durante la semana, solo falta acoplar esta lógica al sistema de movimientos. El trabajo pendiente se puede observar en el _Pull Request_ [#7](https://github.com/dalbitresb12/zion-escape/pull/7).

A continuación, se muestra varios _renders_ de mapas generados en diferentes momentos.

<details>
<summary>Click para ver la imagen</summary>

![Map Generation Demo](https://github.com/dalbitresb12/zion-escape/blob/main/.github/IMGS/map-generation-demo.jpg?raw=true)

</details>

## Diagrama de Clases

El diagrama de clases fue diseñado utilizando la herramienta [YUML](https://yuml.me/dalbitresb12/preview/progra-diagrama) _(sujeto a cambios durante la implementación del programa)_:

_[Ver más en la página de la Wiki](https://github.com/dalbitresb12/zion-escape/wiki/Diagrama-de-Clases)._