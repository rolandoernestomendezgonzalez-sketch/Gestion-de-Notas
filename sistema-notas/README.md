# 📚 Sistema de Notas Escolar

Plataforma web para gestión de calificaciones escolares — proyecto pequeño y funcional.

**Stack:** HTML + CSS + JS (frontend) · Python + Flask (backend) · SQLite (base de datos)

---

## 📁 Estructura del proyecto

```
sistema-notas/
├── backend/
│   ├── app.py            ← Servidor Flask + rutas API + lógica de límites
│   ├── models.py         ← Modelos SQLAlchemy (Usuario, Materia, Periodo, Nota)
│   └── requirements.txt  ← Dependencias Python
└── frontend/
    ├── index.html                  ← Landing + Login
    ├── dashboard-estudiante.html   ← Vista del alumno
    ├── dashboard-maestro.html      ← Vista del maestro
    ├── dashboard-admin.html        ← Panel de administración
    ├── css/styles.css
    └── js/app.js
```

---

## 🚀 Instalación y uso

### 1. Requisitos previos
- Python 3.9 o superior
- Cualquier navegador moderno

### 2. Instalar dependencias

```bash
cd backend
pip install -r requirements.txt
```

### 3. Iniciar el servidor

```bash
python app.py
```

Al iniciarse por primera vez crea automáticamente `escuela.db` y el usuario administrador inicial.  
El servidor queda en `http://localhost:5000`

> ⚠️ No necesitas ejecutar ningún seed — la BD arranca vacía y lista para llenarse.

### 4. Abrir el frontend

Abre `frontend/index.html` en tu navegador.  
Si el navegador bloquea peticiones CORS, usa **Live Server** en VS Code.

---

## 🔑 Credencial inicial

| Rol           | Código     | Contraseña |
|---------------|------------|------------|
| Administrador | `ADMIN-001`| `admin123` |

> El administrador crea los demás usuarios desde el panel de administración.

---

## 👥 Roles y capacidades

| Acción                        | Estudiante | Maestro | Administrador |
|-------------------------------|:----------:|:-------:|:-------------:|
| Ver mis propias notas         | ✅         | —       | —             |
| Ingresar / editar notas       | ❌         | ✅      | ✅            |
| Ver todos los estudiantes     | ❌         | ✅      | ✅            |
| Gestionar usuarios            | ❌         | ❌      | ✅            |
| Crear / eliminar materias     | ❌         | ❌      | ✅            |
| Abrir / cerrar periodos       | ❌         | ❌      | ✅            |
| Ver panel de progreso         | ❌         | ❌      | ✅            |

---

## 🔒 Límites del sistema

| Límite           | Valor |
|------------------|-------|
| Estudiantes      | 10    |
| Total de usuarios| 25    |

Los límites se validan en el backend (`app.py`) y se muestran visualmente en el panel de administración con barras de capacidad.

---

## 🗄️ Base de datos

La BD se crea automáticamente en `backend/escuela.db` al primer inicio.  
Tablas: `usuarios`, `materias`, `periodos`, `notas`.

Para reiniciar desde cero: elimina `escuela.db` y reinicia el servidor.

---

## 🌐 Despliegue (opcional)

- **Frontend** → GitHub Pages (subir carpeta `frontend/`)
- **Backend** → Render.com (subir carpeta `backend/`, añadir `gunicorn` a requirements)
  ```
  gunicorn app:app
  ```
  Actualiza la variable `API` en `frontend/js/app.js` con la URL de Render.
