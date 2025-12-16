# Actividad Final Integradora: Todo List Fullstack con Despliegue en la Nube y CI/CD

---

## 1. Nombre de la actividad

**Actividad Final Integradora: “Todo List Fullstack con Despliegue en la Nube y CI/CD”**

---

## 2. Descripción general

Este proyecto consiste en el desarrollo y despliegue de una **aplicación Todo List fullstack** que permite gestionar tareas mediante operaciones CRUD (crear, listar, actualizar y eliminar).

La aplicación está construida con un **frontend en React**, un **backend en Express (Node.js) o FastAPI (Python)** y una **base de datos en MySQL o MongoDB**, desplegados en servicios de nube modernos.

El objetivo es simular un **escenario real de desarrollo profesional**, incluyendo diseño, implementación, pruebas, despliegue, automatización CI/CD y documentación técnica.

---

## 3. Objetivos de aprendizaje

Al finalizar esta actividad, se logra:

* Diseñar e implementar una aplicación web fullstack.
* Consumir una API REST desde un frontend en React.
* Configurar y conectar un backend con una base de datos en Railway.
* Desplegar aplicaciones en la nube (Vercel, Render y Railway).
* Implementar un pipeline de CI/CD con GitHub Actions.
* Elaborar documentación técnica clara y estructurada.

---

## 4. Requerimientos funcionales de la aplicación Todo List

### Gestión de tareas

La aplicación permite:

* Crear una tarea con:

  * Título (obligatorio)
  * Descripción (opcional)
  * Estado (pendiente / completada)
  * Fecha de creación
* Listar tareas.
* Editar o actualizar una tarea.
* Marcar tareas como completadas o pendientes.
* Eliminar tareas.

### Validaciones

* No se permite crear tareas sin título.
* Manejo básico de errores (por ejemplo, tarea no encontrada).

---

## 5. Requerimientos técnicos

### 5.1 Frontend (React)

* Proyecto creado con Vite.
* Uso de componentes funcionales y hooks (`useState`, `useEffect`).
* Arquitectura mínima:

  * `/src/components`
  * `/src/pages`
  * `/src/services`
* Manejo de estados de carga y error.
* Configuración del endpoint del backend mediante variable de entorno (`VITE_API_URL`).

### 5.2 Backend (Express o FastAPI)

Implementación de una API REST con los siguientes endpoints mínimos:

* `GET /api/todos` – Listar tareas
* `POST /api/todos` – Crear tarea
* `PUT /api/todos/:id` – Actualizar tarea
* `DELETE /api/todos/:id` – Eliminar tarea

Uso de variables de entorno para:

* Conexión a la base de datos.
* Puerto del servidor.
* Otros secretos necesarios.

### 5.3 Base de datos (Railway)

* Base de datos MySQL o MongoDB alojada en Railway.
* Estructura de tareas con campos como:

  * `id`
  * `title`
  * `description`
  * `status`
  * `created_at`

---

## 6. Despliegue

### 6.1 Frontend en Vercel

* Repositorio conectado a Vercel.
* Comando de build: `npm run build`.
* Directorio de salida: `dist`.
* Variable de entorno: `VITE_API_URL`.

### 6.2 Backend en Render

* Despliegue como Web Service.
* Configuración de comando de inicio.
* Variables de entorno configuradas desde Render.
* CORS habilitado para permitir peticiones desde Vercel.

### 6.3 Base de datos en Railway

* Instancia creada en Railway.
* Conexión mediante variable `DATABASE_URL`.

---

## 7. CI/CD con GitHub Actions

El proyecto incluye un workflow de GitHub Actions que:

* Se ejecuta en cada `push` y `pull_request`.
* Instala dependencias del frontend.
* Ejecuta el build del proyecto.
* Falla si el build no es exitoso.

---

## 8. Documentación y arquitectura

El proyecto cuenta con la siguiente documentación:

* **README.md**: descripción general del proyecto.
* **ARQUITECTURA.md**: diagrama de arquitectura (Usuario → Frontend → Backend → DB) y descripción de componentes.
* **API.md**: documentación de endpoints, métodos HTTP, body esperado y respuestas.

---

## 9. Organización del repositorio

```bash
/
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       └── services/
├── backend/
│   └── src/ o app/
├── .github/
│   └── workflows/
│       └── ci.yml
├── README.md
├── ARQUITECTURA.md
└── API.md
```

---

## 10. Licencia

Este proyecto está bajo la licencia **MIT**.

```
MIT License

Copyright (c) 2025 Laura

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction.
```

---

## Autora

**Laura**
Proyecto académico – Todo List Fullstack
