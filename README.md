```text
==========================================================================================
REEFISH
Versión 1.0.0 (MVP) · Diciembre de 2026
==========================================================================================

Reefish es un juego de pesca y gestión low-poly para un solo jugador, desarrollado en Unity.
El jugador maneja una pequeña embarcación por un atolón, pesca en las zonas de burbujas,
vende sus capturas en el muelle, invierte en mejoras y, ciclo a ciclo, hace prestigio para
descubrir qué esconden las bitácoras del capitán.

Proyecto desarrollado como Trabajo de Fin de Grado del Grado en Ingeniería Informática de la UOC.


------------------------------------------------------------------------------------------
AUTORÍA
------------------------------------------------------------------------------------------

Autor:    Francisco José Ortega Falcón
Coautor:  Jonathan Gómez


------------------------------------------------------------------------------------------
DESCARGA E INICIO
------------------------------------------------------------------------------------------

1. Descarga el archivo .zip de la última versión desde la sección Releases del repositorio.
2. Haz clic derecho sobre el .zip y elige "Extraer todo" (es importante extraerlo completo:
   el juego no funciona desde dentro del .zip).
3. Abre la carpeta extraída y ejecuta el archivo del juego (Reefish.exe).

Requisitos: Windows 10/11 de 64 bits, teclado y ratón.


------------------------------------------------------------------------------------------
FUNCIONALIDADES
------------------------------------------------------------------------------------------

- Navegación: el barco se maneja con W/S (avanzar y marcha atrás) y A/D (girar), con inercia
  y estela en el agua, por un atolón con faro, pueblo y la entrada a una misteriosa cueva.

- Zonas de pesca: aparecen zonas de burbujas por el mapa; al acercarse se pulsa F y el barco
  se coloca solo en el centro para empezar a pescar.

- Minijuego de pesca: mantener Espacio o el clic para tirar del sedal y llevar la barra de
  tensión dentro de la zona verde mientras se llena el progreso de captura.

- Contrapesos: durante la pesca el pez tira hacia un lado y hay que reaccionar a tiempo con
  A o D; si no, el progreso se frena. Cada especie tiene su propia dificultad, frecuencia de
  contrapesos y tiempo de reacción.

- Especies: sardina, pargo, dorado y rape abisal, además de alguna captura especial.
  Si la captura falla, se pesca un alga.

- Tutorial: las dos primeras capturas explican la mecánica de pesca paso a paso, con mensajes
  de ayuda al empezar la partida.

- Bodega: el barco guarda un número limitado de capturas; con la bodega llena no se puede
  seguir pescando y el juego avisa de volver al muelle.

- Muelle y venta: al acercarse al muelle se atraca con E. Desde ahí se venden las capturas,
  con un ticket de venta que detalla cada pez y su precio, y se zarpa de nuevo con Esc.

- Monedas: el dinero se ve siempre en pantalla, junto a una barra de progreso hacia la
  siguiente meta.

- Árbol de mejoras: 13 mejoras en 3 categorías:
    * Barco: Bodega I-III y Motor I-II (más capacidad y velocidad).
    * Capitán: Cartas I-III (desbloquean especies y aceleran las anteriores) y
      Negociante I-II (mejor precio de venta).
    * Herramientas: Sedal I-II y Carrete I-II (zona verde más amplia, capturas más rápidas y
      nuevos modelos de caña).

- Prestigio: al alcanzar la meta de monedas y tener Cartas III, se desbloquea un encargo de
  peces en el muelle. Al entregarlo se puede hacer prestigio: se pierden las monedas, las
  mejoras y la bodega a cambio de una recompensa permanente y de una economía que crece en
  cada ciclo. El primer prestigio regala una nueva embarcación y más zonas de pesca
  simultáneas. Hay 5 prestigios en total y el último cierra la historia.

- Historia: diálogos de la bitácora del capitán y de la tienda de prestigio, diferentes en
  cada ciclo, que van desvelando el misterio del atolón.

- Guardado: 3 ranuras de partida, botón Continuar en el título, guardar y cargar desde el
  menú de pausa y aviso al salir sin guardar.

- Borrado de partidas: cada ranura se puede borrar desde el menú de selección de partida,
  con confirmación previa.

- Menú de pausa (Esc): disponible en cualquier momento, incluso pescando. Da acceso a
  guardar/cargar, ajustes, estadísticas y salida al título o al escritorio.

- Estadísticas: resumen de cada partida: tiempo jugado, prestigios, peces capturados y
  escapados, mejor racha, capturas por especie, hallazgos raros, monedas ganadas y gastadas,
  mejoras compradas y distancia recorrida.

- Ajustes: volumen general y por categorías, opciones de accesibilidad (tamaño del HUD y del
  texto) y una pestaña de consulta de los controles.

- Audio: música propia para el título, la partida, la tienda de prestigio y los créditos, y
  más de 25 efectos de sonido.

- Transiciones: fundidos a negro y transiciones circulares entre escenas.


------------------------------------------------------------------------------------------
ESCENAS
------------------------------------------------------------------------------------------

TitleScreen
  Pantalla de título con el logo de Reefish. Permite continuar la última partida, elegir una
  de las 3 ranuras de guardado, abrir los ajustes, ver los créditos o salir del juego.

Main Scene
  Escena principal de juego: el atolón, el muelle, las zonas de pesca y todos los menús de
  partida (muelle, venta, mejoras, encargos, pausa, estadísticas y ajustes).

PrestigeShop
  Tienda de prestigio a la que se llega tras hacer prestigio. Muestra los diálogos del ciclo
  y la recompensa obtenida antes de volver a zarpar. Tras el último prestigio, da paso a los
  créditos.

Credits
  Créditos finales con música propia, que se pueden ver desde el título o al terminar la
  historia, y que regresan a la pantalla de título.


------------------------------------------------------------------------------------------
MODO DESARROLLADOR
------------------------------------------------------------------------------------------

Modo oculto pensado para pruebas y demostraciones: activa unos trucos de teclado que
permiten avanzar rápido por la partida (dinero, mejoras, bodega y prestigios).
Funciona también en la build publicada.

Activar / desactivar:
  1. Abre el menú de Ajustes (desde la pantalla de título o desde el menú de pausa con Esc).
  2. Haz 7 clics seguidos y rápidos sobre el título "AJUSTES" de la ventana
     (menos de 0,8 segundos entre un clic y el siguiente).
  3. Al activarse aparece en dorado el texto "MODO DESARROLLADOR" en la cabecera de Ajustes.
     Al desactivarse se muestra durante unos segundos "Modo desarrollador desactivado".

  - Desactivado por defecto.
  - Es un ajuste del juego, no de la partida: se guarda y sigue activo al cerrar y volver a
    abrir el juego, en cualquier ranura. Repite los 7 clics para apagarlo.

Trucos (solo con el modo activo, dentro de la partida):
  M   Suma 1.000 monedas.
  U   Da todas las mejoras del árbol, sin coste ni requisitos.
  B   Llena los huecos libres de la bodega con peces al azar (según las especies desbloqueadas).
  P   Completa la barra de prestigio hasta la meta de monedas del ciclo.
      (Sigue haciendo falta la mejora Cartas III para desbloquear el prestigio.)
  L   Mete en la bodega los peces del encargo que faltan por entregar (si caben).
  O   Da o quita la recompensa del primer prestigio (nueva embarcación), para ver sus efectos.
  K   Salta al ciclo del último prestigio: recarga la partida con los prestigios anteriores
      hechos y sus recompensas, para probar el final y los créditos.

  Notas:
  - B y L no hacen nada mientras se está pescando (la captura se perdería).
  - K guarda el salto en la ranura actual: mejor usarlo en una partida de prueba.

Recorridos rápidos:
  Hacer un prestigio:
    U -> P -> L -> volver al muelle (E) -> Prestigio -> Entregar -> Hacer prestigio

  Ver el final del juego y los créditos:
    K -> (tras recargar) U -> P -> L -> muelle -> Entregar -> Hacer prestigio


------------------------------------------------------------------------------------------
TRABAJO FUTURO
------------------------------------------------------------------------------------------

Algunas ideas que se han quedado fuera del MVP y que me gustaría añadir más adelante:

[ ] Ciclo de día y noche.
[ ] Más y mejores opciones de accesibilidad.
[ ] Eventos aleatorios en el mar: tormentas, otros barcos o la aparición de animales marinos.
[ ] Una segunda zona, accesible a través de la cueva, con un enfrentamiento contra un boss.
[ ] Recompensas propias para cada prestigio, más allá del primero. 
    Incluyendo una tienda de puntos de prestigio en PrestigeShop.


------------------------------------------------------------------------------------------
RECURSOS DE TERCEROS
------------------------------------------------------------------------------------------

El juego utiliza modelos, música y efectos de sonido de terceros (Unity Asset Store,
Sketchfab, Pixabay y The Sounds Resource, entre otros). La atribución completa se encuentra
en la pantalla de créditos del juego y en la memoria del TFG.


------------------------------------------------------------------------------------------
AGRADECIMIENTOS
------------------------------------------------------------------------------------------

- A mi tutor, Jonathan Gómez, por su ayuda, sus consejos y su apoyo durante todo el
  desarrollo del proyecto.
- A la Universitat Oberta de Catalunya (UOC), por la formación recibida y la oportunidad de
  llevar a cabo este proyecto.
- A los testers (Nimega, Vladi, Campos, LucasDos, Iago y Hugo), cuyo feedback ha permitido
  la publicación de esta versión final del MVP. 


¡Gracias por jugar!

```

