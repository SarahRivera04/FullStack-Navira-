Navira: Plataforma de Estudio en Línea
Sarah A. Rivera Ruiz
Proyecto Final: Desarrollo de una Aplicación Web Full-Stack
COMP2053 - Desarrollo Web Integrador

Objetivo:
  Desarrollar una plataforma web de estudio que permita a los usuarios registrarse, administrar sus actividades académicas y acceder a herramientas de aprendizaje como flashcards, ejercicios de     práctica, un temporizador Pomodoro y un tutor de inteligencia artificial (Polaris).

Funcionalidades
- Registro e inicio de sesión de usuarios
- Rutas protegidas y aviso cuando la sesión expira
- Crear, leer, actualizar y eliminar tareas
- Filtrar tareas por estado y fecha de vencimiento
- Decks y flashcards
- Ejercicios de práctica: selección múltiple, cierto o falso y pareo
- Temporizador Pomodoro
- Tutor virtual Polaris con Google Gemini
- Perfil de usuario con foto y portada
- Solicitudes y lista de amigos
- Seguimiento del progreso: racha, actividad semanal y resumen mensual
- Página de inicio con calendario de tareas
- Validación de datos
- Manejo de errores con respuestas en JSON
- En desarrollo: Notebook y el modo de práctica Explain It.

Endpoints
Autenticación
- POST /api/auth/register -> crear una nueva cuenta
- POST /api/auth/login -> iniciar sesión
Tareas
- POST /api/tasks -> crear una tarea
- GET /api/tasks -> leer todas las tareas del usuario
- GET /api/tasks/:id -> leer una tarea específica
- PUT /api/tasks/:id -> modificar una tarea
- DELETE /api/tasks/:id -> borrar una tarea
Perfil y progreso
- GET /api/profile -> ver el perfil
- PUT /api/profile -> actualizar el perfil
- POST /api/profile/upload-profile-picture -> subir foto de perfil
- POST /api/profile/upload-banner -> subir portada
- GET /api/profile/progress -> ver el progreso de estudio
- POST /api/profile/sessions -> guardar una sesión de estudio
Amigos
- POST /api/friends/request -> enviar una solicitud
- GET /api/friends/requests -> ver solicitudes pendientes
- GET /api/friends/request-count -> contar solicitudes pendientes
- POST /api/friends/accept/:id -> aceptar una solicitud
- POST /api/friends/decline/:id -> rechazar una solicitud
Otros módulos
- /api/decks -> decks de estudio
- /api/flashcards -> flashcards
- /api/ai -> tutor Polaris
- GET /api/health -> verificar que el servidor funciona

Tecnologías Utilizadas
- HTML, CSS, JavaScript y Bootstrap
- Node.js
- Express.js
- MySQL
- JWT (JSON Web Tokens)
- bcryptjs
- Multer
- Google Gemini API

How to Run
1. Clone the repository in vs code 
2. Install dependencies (in terminal)
    - npm install 
3. Add you .env file
4. Run the server (in terminal)
    - cd backend
    - node src/server.js
5. Run live server
