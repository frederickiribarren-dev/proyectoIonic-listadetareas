# TaskReminder

> **Tu gestor de tareas inteligente y recordatorios móviles en un solo lugar.**

TaskReminder es una aplicación móvil híbrida diseñada para ayudar a los usuarios a organizar su día a día de manera eficiente. Permite gestionar tareas con estados dinámicos, visualizar eventos en un calendario integrado y capturar momentos importantes mediante funciones nativas de la cámara, beneficiando a profesionales y estudiantes que buscan optimizar su productividad.

---

## Badges sugeridos

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Coverage](https://img.shields.io/badge/coverage-85%25-yellowgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-0.0.1-orange)

---

## Tabla de contenidos

- [1. Encabezado](#1-encabezado)
- [2. Badges](#2-badges)
- [3. Tabla de contenidos](#3-tabla-de-contenidos)
- [4. Instalación y configuración](#4-instalación-y-configuración)
- [5. Uso](#5-uso)
- [6. API y Endpoints](#6-api-y-endpoints)
- [7. Desarrollo y pruebas](#7-desarrollo-y-pruebas)
- [8. Docker](#8-docker)
- [9. Despliegue y CI](#9-despliegue-y-ci)
- [10. Contribuir](#10-contribuir)
- [11. Seguridad y buenas prácticas](#11-seguridad-y-buenas-prácticas)
- [12. Licencia y contacto](#12-licencia-y-contacto)
- [13. Extras](#13-extras)

---

## 4. Instalación y configuración

### Requisitos previos

- **Node.js**: v18.x o superior
- **npm**: v9.x o superior
- **Ionic CLI**: `npm install -g @ionic/cli`
- **Android Studio** (para despliegue en Android)
- **Xcode** (para despliegue en iOS - requiere macOS)

### Clonar repositorio

```bash
git clone https://github.com/Frederickiribarren/ionicProyecto.git
cd ionicProyecto
```

### Variables de entorno

Crea un archivo `.env` en la raíz (o configura `src/environments/environment.ts`) con las siguientes claves:

```env
# Configuración de Firebase
FIREBASE_API_KEY=tu_api_key_aqui
FIREBASE_AUTH_DOMAIN=tu_proyecto.firebaseapp.com
FIREBASE_PROJECT_ID=tu_proyecto_id
FIREBASE_STORAGE_BUCKET=tu_proyecto.appspot.com
FIREBASE_MESSAGING_SENDER_ID=tu_sender_id
FIREBASE_APP_ID=tu_app_id

# Configuración de Servidor (opcional)
BACKEND_URL=http://localhost:8100
DEBUG=true
```

### Instalación de dependencias

```bash
npm install
```

### Migraciones y seeders

Este proyecto utiliza **Firebase Firestore**. Para inicializar la estructura base:

1. Crea un proyecto en la [Consola de Firebase](https://console.firebase.google.com/).
2. Habilita Firestore Database.
3. Habilita Authentication (Email/Password).
4. (Opcional) Ejecuta el script de seeding si está disponible:

```bash
npm run seed
```

### Iniciar en desarrollo

Para levantar el entorno de desarrollo en el navegador:

```bash
ionic serve
```

El servidor estará disponible en: `http://localhost:8100`

---

## 5. Uso

### Cómo ejecutar

- **Web**: `ionic serve`
- **Android**: `ionic build && npx cap sync android && npx cap open android`
- **iOS**: `ionic build && npx cap sync ios && npx cap open ios`

### Ejemplos de uso

Flujo principal de la aplicación:

1. **Registro/Login**: El usuario accede con sus credenciales.
2. **Gestión de Tareas**: Crear una tarea desde el Dashboard.
   ```http
   POST /tasks
   Content-Type: application/json
   {
     "title": "Completar README",
     "status": "Pendiente",
     "priority": "Alta"
   }
   ```
3. **Uso de Cámara**: Acceder al perfil y capturar una foto para el avatar.

### Credenciales de prueba

- **Usuario**: `admin@test.com`
- **Contraseña**: `password123`

---

## 6. API y Endpoints

Al usar Firebase SDK, las interacciones son directas, pero aquí se describen los esquemas principales:

| Método   | Ruta (Collection) | Descripción                   | Parámetros                              |
| :------- | :---------------- | :---------------------------- | :-------------------------------------- |
| `GET`    | `/users/{uid}`    | Obtener perfil de usuario     | `uid` (string)                          |
| `POST`   | `/tasks`          | Crear nueva tarea             | `title`, `status`, `userId`             |
| `PUT`    | `/tasks/{id}`     | Actualizar estado de tarea    | `status` (Pendiente/Proceso/Finalizada) |
| `DELETE` | `/tasks/{id}`     | Eliminar una tarea            | `id` (string)                           |
| `GET`    | `/events`         | Listar eventos del calendario | `month`, `year`                         |

**Ejemplo de respuesta JSON (Tasks):**

```json
{
  "id": "T001",
  "title": "Reunión de equipo",
  "status": "Finalizada",
  "createdAt": "2024-05-15T10:00:00Z",
  "userId": "U99"
}
```

---

## 7. Desarrollo y pruebas

### Scripts útiles

- `npm start`: Inicia `ng serve` (alias de ionic serve).
- `npm run build`: Compila el proyecto para producción.
- `npm test`: Ejecuta tests unitarios con Karma.
- `npm run lint`: Ejecuta el linter (ESLint) para verificar calidad de código.

### Tests

```bash
# Ejecutar tests unitarios
npm test

# Ejecutar con reporte de cobertura
npm run test:ci
```

### Linters y Formateadores

Se recomienda usar **ESLint** y **Prettier**. El proyecto incluye reglas específicas para Angular y TypeScript en `.eslintrc.json`.

---

## 8. Docker

Puedes levantar un entorno de desarrollo aislado usando Docker:

**docker-compose.yml**

```yaml
version: "3.8"
services:
  app:
    build: .
    ports:
      - "8100:8100"
      - "4200:4200"
    volumes:
      - .:/app
      - /app/node_modules
    environment:
      - NODE_ENV=development
    command: npm start
```

---

## 9. Despliegue y CI

### Despliegue

1. Generar build: `npm run build --prod`
2. Firebase Hosting: `firebase deploy`

### Ejemplo de CI (GitHub Actions)

`.github/workflows/ci.yml`

```yaml
name: CI Pipeline

on: [push, pull_request]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: "18"
      - run: npm install
      - run: npm run lint
      - run: npm test -- --watch=false --browsers=ChromeHeadless
      - run: npm run build
```

---

## 10. Contribuir

1. Haz un **Fork** del proyecto.
2. Crea una rama para tu característica: `git checkout -b feature/NuevaMejora`.
3. Haz tus **Commits**: `git commit -m 'Añade nueva funcionalidad'`.
4. Haz un **Push** a la rama: `git push origin feature/NuevaMejora`.
5. Abre un **Pull Request**.

---

## 11. Seguridad y buenas prácticas

- **Jamás subas el archivo `.env`** al control de versiones. Asegúrate de que esté en `.gitignore`.
- **Manejo de Secretos**: Usa GitHub Secrets o servicios similares para producción.
- **Backups**: Realiza exportaciones periódicas de tu base de datos Firestore.
- **SSL**: Asegúrate de que el hosting (Firebase) tenga SSL habilitado (por defecto lo tiene).

---

## 12. Licencia y contacto

Este proyecto está bajo la Licencia **MIT**.

**Autor**: Frederick Iribarren
**Email**: frederickiribarren@gmail.com
**GitHub**: [Frederickiribarren-dev](https://github.com/frederickiribarren-dev)

---

## 13. Extras

### Estructura de carpetas sugerida

```text
src/
├── app/
│   ├── components/    # Componentes reutilizables
│   ├── pages/         # Vistas principales (login, dashboard, etc.)
│   ├── services/      # Lógica de negocio y Firebase
│   └── theme/         # Variables de diseño (global.scss)
├── assets/            # Imágenes y recursos estáticos
└── environments/      # Configuración por entorno
```
