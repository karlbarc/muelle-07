# Muelle 07

[Jugar en GitHub Pages](https://karlbarc.github.io/muelle-07/)

FPS en Three.js para navegador de escritorio con WebGL 2, teclado y ratón. El mapa cubre 972 m² e incluye dos plantas, un patio y dos rutas de acceso.

- **Individual**. Despeja el recinto de 16 hostiles.
- **Cooperativo**. Entre 2 y 4 jugadores contra 16 hostiles. Sin fuego amigo.
- **Todos contra todos**. Gana quien consiga 10 bajas.

## Jugar con amigos

Entra en **Multijugador**, elige un nombre y crea una sala. Comparte la invitación con tu grupo. Los invitados pulsan **Estoy listo** y quien creó la sala inicia la partida. Haz clic en la vista de juego para capturar el ratón.

El anfitrión ejecuta la simulación en su navegador. Debe mantener la pestaña abierta y activa. Cuando sale, la sala se cierra. Esta edición usa [PeerJS](https://peerjs.com/) para establecer las conexiones WebRTC. Algunas redes pueden impedir las conexiones directas. Comparte las invitaciones solo con personas de confianza.

| Acción | Control |
| --- | --- |
| Desplazarse | WASD |
| Mirar | Ratón |
| Disparar y apuntar | Clic izquierdo y derecho |
| Correr y agacharse | Mayús y C |
| Recargar | R |
| Marcador en red | Tab |
| Menú | Esc o P |
| Sonido y pantalla completa | M y F |

El menú no detiene las partidas en red. La versión publicada incluye el juego y los recursos en un único archivo HTML. Los créditos de los recursos y las licencias están al final del archivo.
