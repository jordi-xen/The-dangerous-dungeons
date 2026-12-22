# The dangerous dungeons — Mazmorras Cuac

Plataformas de mazmorras en pixel art protagonizado por un pato explorador.
Coge la llave de cada sala, esquiva las trampas y llega a la puerta.

Abre `index.html` en el navegador: no necesita instalación ni conexión.

## Controles
| Acción | Teclado | Móvil |
|---|---|---|
| Moverse | Flechas / A D | ◀ ▶ |
| Saltar | Espacio / Z (o ↑ si no hay escalera) | ▲ |
| Escaleras y cadenas | ↑ ↓ | ▲ ▼ |
| Reiniciar nivel | R | menú de pausa |
| Pausa / sonido | Esc o P / M | botón ❚❚ |

## Menús
- Portada animada: el pato y los patitos huyen de los cuatro jefes por turnos, y el título, los
  botones y el escenario cambian con cada mundo. Se maneja con ratón, teclado o toque; el pato y el
  jefe reaccionan si los pulsas.
- Ajustes (en la portada y en la pausa): sonido, volumen de música y de efectos, temblor de pantalla y resumen
  de controles. Se guardan en el navegador.
- Pausa: continuar, reiniciar, ajustes, menú de niveles y menú principal.
- Cada nivel se abre al superar el anterior. En los ajustes de la portada se puede borrar el progreso.
- Selección de niveles: cada nivel es una puerta (con cadenas si está bloqueada, iluminada si está
  superada, con ojos si dentro hay un jefe) y el pato salta a la que elijas.

## Contenido
- 4 mundos × 3 niveles: Cripta Musgosa, Templo del Sol, Caverna Helada y Forja Ardiente.
- El Templo del Sol (mundo 2) es vertical: torres de salas apiladas que se suben con saltos
  en zigzag, escaleras, cadenas y plataformas móviles. En el 2-3 el escarabajo del sol duerme bajo el
  suelo y, al despertar, sube arrasando los pisos que dejas atrás.
- Llaves y puertas, cajas empujables, botones, palancas y rejas, bloques que se derrumban,
  hielo resbaladizo, plataformas móviles, cadenas y lava.
- Cada nivel normal es una sala compacta de 2-3 pantallas (la cámara enseña unas 24×14
  casillas) con su propia idea:
  - 1-1 La entrada: la llave tiene patas y huye de ti por la sala.
  - 1-2 Cripta a oscuras: solo te alumbra tu propia luz; lanzaflechas en la oscuridad.
  - 2-1 Losas del sol y la luna: cada salto cambia qué losas son sólidas.
  - 2-2 Torre de muelles: muelles que te lanzan, aplastadores y cintas transportadoras.
  - 3-1 Ventisca: ráfagas de viento sobre hielo; escóndete tras los pilares. Al coger la
    llave el hielo se agrieta.
  - 3-2 La gruta de las sierras: sierras en raíles y plataformas móviles; el suelo de arriba
    se hunde al coger la llave.
  - 4-1 La forja inundada: al coger la llave, la lava empieza a subir.
  - 4-2 La sala de máquinas: rayos, cintas, aplastadores, llamaradas y flechas a la vez.
- Los niveles de jefe son mapas largos de persecución, con la misma vista (zoom ×1) que los demás. El 2-3
  coloca al pato en la parte baja de la pantalla para ver el camino hacia arriba.
- Dificultad por mundos, marcada con el color del número: 1 verde (fácil), 2 naranja (medio),
  3 morado (difícil), 4 rojo (muy difícil). El tercer nivel de cada mundo es el del jefe.
- Un jefe gigante por mundo, en pixel art y cada uno con su silueta: el Rey Seta es un titán de piedra
  enterrado hasta el pecho que se arrastra en una ola de tierra; el Escarabajo del Sol, alado y con el sol entre las patas, trepa desde abajo sobre una ola de arena que marca la línea mortal; la Gran Morsa se desliza de
  perfil sobre un témpano; y la Locomotora Infernal tiende su propia vía sobre el vacío. Cada uno
  duerme hasta que te mueves, luego te persigue destruyendo a tu espalda
  el suelo, las plataformas y las trampas (en 1-3, 3-3 y 4-3 el techo, la pared del fondo y las antorchas se quedan), golpea con el puño y (mundos 2-4) dispara proyectiles que hay que saltar.
- El pato tiene vida propia: bocadillos ("¡OH NO! ¡VIENE LA GRAN MORSA!"), parpadea,
  se estira y aplasta al saltar, mira alrededor si te quedas quieto…
- Enemigos: babosas y ranas (puedes saltarles encima), murciélagos, bolas de pinchos,
  llamaradas, bolas de lava, rocas rodantes y carámbanos.
- Las gemas son opcionales (los niveles actuales no tienen). Se guarda el progreso y el
  mejor tiempo de cada nivel en el navegador.

`old/cuacmorras-topdown.html` es la versión anterior del proyecto (vista cenital).
