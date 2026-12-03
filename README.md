# 🎓 Trainee API — T1_pyfastAPI

API REST para gestionar **aprendices (trainees)**, construida con **FastAPI** 🐍 y **MongoDB Atlas** 🍃. Implementa un CRUD completo y está desplegada en **Render** ☁️.

![Python](https://img.shields.io/badge/Python-3.11+-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.143-009688?logo=fastapi&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-v2-E92063?logo=pydantic&logoColor=white)
![Render](https://img.shields.io/badge/Deploy-Render-46E3B7?logo=render&logoColor=white)

🌐 **API en producción:** https://t1-pyfastapii.onrender.com
📖 **Documentación interactiva:** https://t1-pyfastapii.onrender.com/docs

> ⏳ En el plan gratuito de Render la API se "duerme" tras un rato sin uso; la primera petición puede tardar unos segundos.

---

## ✨ Características

- ⚡ CRUD completo de aprendices (crear, listar, consultar, editar y eliminar)
- ✅ Validación automática de datos con **Pydantic** (incluye validación de correo con `EmailStr`)
- 🍃 Persistencia en **MongoDB Atlas** con `pymongo`
- 📚 Documentación Swagger y ReDoc generada automáticamente
- 🧩 Código organizado por capas: modelos, controladores y vistas
- 🚨 Respuestas `404` claras cuando el aprendiz no existe
- ☁️ Despliegue continuo en **Render**

---

## 🛠️ Tecnologías

| Capa | Tecnología |
|------|-----------|
| 🐍 Backend | Python, FastAPI, Uvicorn |
| 🍃 Base de datos | MongoDB Atlas, PyMongo |
| ✅ Validación | Pydantic v2, email-validator |
| ☁️ Despliegue | Render |
| ⚛️ Frontend (en preparación) | React Router DOM |

---

## 📂 Estructura del proyecto

```
T1_pyfastAPI/
├── 📁 data/
├── 📁 src/
│   ├── 📁 models/
│   │   ├── database.py      # 🍃 Conexión a MongoDB (db: dataap, colección: trainee)
│   │   └── model.py         # 🧾 Modelos Pydantic (TraineeModel, TraineeUpdateModel)
│   ├── 📁 templates/
│   │   └── controllers.py   # 🧠 Lógica CRUD sobre la colección
│   └── 📁 views/
│       ├── main.py          # 🚪 App FastAPI y endpoints
│       └── view.py          # 🔗 BASE_URL de la API desplegada
├── 📁 test/
│   └── test_main.py         # 🧪 Prueba manual de conexión a MongoDB
├── 📄 requirements.txt      # Dependencias de Python
├── 📄 structure.sh          # Script que crea la estructura base
└── 📄 README.md
```

---

## ⚙️ Requisitos previos

- 🐍 **Python 3.11+** (el proyecto se ha usado con 3.14)
- 🍃 Un cluster en **MongoDB Atlas** (con tu IP permitida en *Network Access*)
- 🔧 **Git**
- 🟢 **Node.js 20+** *(solo si vas a trabajar el frontend)*

---

## 📥 Instalación

```bash
# 1️⃣ Clonar el repositorio
git clone https://github.com/bq2203/T1_pyfastAPII.git
cd T1_pyfastAPII

# 2️⃣ Crear y activar el entorno virtual
python -m venv venv
source venv/bin/activate        # 🐧 Linux / 🍎 macOS
venv\Scripts\activate           # 🪟 Windows

# 3️⃣ Instalar dependencias
pip install -r requirements.txt

# 4️⃣ (Opcional) Dependencias del frontend
npm install
```

| 🔗 Recurso | URL |
|-----------|-----|
| API | http://127.0.0.1:8000 |
| Swagger UI | http://127.0.0.1:8000/docs |
| ReDoc | http://127.0.0.1:8000/redoc |


## 👤 Autor

Hecho por **Braian Quintero**

📦 Repositorio: [bq2203/T1_pyfastAPII](https://github.com/bq2203/T1_pyfastAPII)


