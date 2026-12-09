# server

Backend de Kaboom: Node.js + Socket.IO para el tiempo real y servicios de autenticación, almacenamiento e IA.

## Estructura

- `src/config/`: Configuración (variables de entorno, conexión a Supabase/PostgreSQL, CORS).
- `src/routes/`: Rutas HTTP REST (usuarios, temarios, subida de archivos).
- `src/controllers/`: Controladores de las rutas REST.
- `src/sockets/`: Eventos de Socket.IO: salas, partidas, respuestas y poderes en tiempo real.
- `src/game/`: Lógica de partida: estado de la sala, puntuación, turnos y temporizador.
- `src/powers/`: Implementación de los poderes (tiempo doble, dislexia, congelar tiempo, elegir tema, espejismo, escudo, espía).
- `src/services/ai/`: Generación de preguntas con IA a partir de foto o PDF y banco de preguntas generadas.
- `src/services/auth/`: Inicio de sesión con Google y Apple, y verificación de sesiones.
- `src/services/storage/`: Subida y lectura de PDF y fotos (Supabase Storage).
- `src/services/plans/`: Límites del plan gratuito y del plan Pro.
- `src/models/`: Acceso a datos: usuarios, temarios, preguntas, partidas.
- `src/middlewares/`: Middlewares (autenticación, límites, gestión de errores).
- `src/utils/`: Funciones auxiliares del servidor (generador de códigos de sala de 8 dígitos, QR...).
- `tests/`: Pruebas del servidor.
