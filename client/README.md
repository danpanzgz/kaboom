# client

Frontend web de Kaboom: interfaz animada con elementos 3D, accesible desde navegador de ordenador y móvil.

## Estructura

- `public/`: Archivos estáticos servidos tal cual (index.html, favicon, manifest).
- `src/assets/models-3d/`: Modelos 3D de la interfaz (glTF/GLB).
- `src/assets/images/`: Imágenes, iconos y logo de Kaboom.
- `src/assets/sounds/`: Efectos de sonido y música de las partidas.
- `src/components/`: Componentes de interfaz reutilizables (botones, tarjetas de pregunta, temporizador...).
- `src/pages/`: Pantallas: inicio, unirse a sala, lobby, partida, resultados, perfil, creador de temarios.
- `src/scenes3d/`: Escenas y animaciones 3D.
- `src/services/`: Comunicación con el servidor (cliente Socket.IO, API REST, autenticación).
- `src/powers/`: Efectos visuales de los poderes (dislexia, congelar tiempo, espejismo...).
- `src/styles/`: Hojas de estilo y variables de diseño.
- `src/utils/`: Funciones auxiliares del cliente.
- `tests/`: Pruebas del cliente.
