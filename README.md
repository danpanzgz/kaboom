# Kaboom

Plataforma web de juegos de preguntas en tiempo real, con interfaz animada y en 3D, poderes que alteran la partida y temarios generados con IA. Proyecto intermodular de 2.º DAW.

**Equipo:** Dan Bolocan, Daniel Gracia y David Lopez.

## Tecnologías previstas

Node.js, Socket.IO, PostgreSQL y Supabase. Todo con servicios gratuitos.

## Estructura del repositorio

```
kaboom/
├── client/      Frontend web (interfaz, escenas 3D, poderes visuales)
├── server/      Backend (salas y partidas en tiempo real, poderes, IA, autenticación)
├── database/    Migraciones, datos iniciales y diagramas
├── docs/        Memoria por tareas, requisitos, diseño, sprints, legal, manuales, presentación
├── scripts/     Utilidades de desarrollo y despliegue
├── .env.example Variables de entorno necesarias
└── README.md
```

Cada carpeta principal incluye su propio `README.md` con el detalle de sus subcarpetas.
