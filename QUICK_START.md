# 🚀 REFERENCIA RÁPIDA - EJECUTAR PROYECTO

## TL;DR - 3 Pasos para Correr la App

### 1️⃣ INSTALACIÓN (Una sola vez)
```powershell
# Instalar PostgreSQL 15+ desde: https://www.postgresql.org/download/windows/
# IMPORTANTE: Usar contraseña 'postgres' durante instalación

# Instalar pgvector en PostgreSQL (usar Stack Builder)
```

### 2️⃣ INICIALIZAR BASE DE DATOS (Una sola vez)
```powershell
cd "d:\Escritorio\Datec propuesta\rag-postgres-openai-python"

# Terminal 1: Inicializar BD
python src/backend/fastapi_app/setup_postgres_database.py
python src/backend/fastapi_app/setup_postgres_seeddata.py
```

### 3️⃣ EJECUTAR LA APP (Cada vez que quieras usar)
```powershell
# Terminal 1: Backend
cd "d:\Escritorio\Datec propuesta\rag-postgres-openai-python"
python -m uvicorn fastapi_app:create_app --factory --reload --host 0.0.0.0 --port 8000

# Terminal 2: Frontend
cd "d:\Escritorio\Datec propuesta\rag-postgres-openai-python\src\frontend"
npm run dev

# Terminal 3: (Opcional - Para funcionalidad de chat)
# Abrir una terminal aparte y ejecutar:
ollama run llama2
```

---

## URLs para Acceder

| Servicio | URL | Descripción |
|----------|-----|-----------|
| Frontend (Hot reload) | http://localhost:5173/ | Interfaz de chat con auto-recarga |
| Backend API | http://localhost:8000 | Documentación Swagger |
| API Docs | http://localhost:8000/docs | OpenAPI interactivo |
| ReDoc | http://localhost:8000/redoc | Documentación alternativa |

---

## 📋 Estado de Instalación

| Componente | Estado | Detalles |
|-----------|--------|---------|
| Python | ✅ | Python 3.12.5 |
| Node.js | ✅ | v20.17.0 |
| npm | ✅ | 10.8.2 |
| Backend (pip) | ✅ | Todas las dependencias instaladas |
| Frontend | ✅ | Build completado |
| PostgreSQL | ❌ | Necesita instalación manual |
| pgvector | ❌ | Se instala con PostgreSQL |
| `.env` | ✅ | Configurado para desarrollo local con Ollama |

---

## 🔑 Variables de Entorno (`.env`)

El archivo `.env` ya está configurado. Aquí está lo que tiene:

```env
# Base de datos
POSTGRES_HOST=localhost
POSTGRES_USERNAME=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DATABASE=postgres
POSTGRES_SSL=disable

# LLM - Configurado para Ollama (local)
OPENAI_CHAT_HOST=ollama
OPENAI_EMBED_HOST=ollama
OLLAMA_ENDPOINT=http://localhost:11434/v1
OLLAMA_CHAT_MODEL=llama2
OLLAMA_EMBED_MODEL=nomic-embed-text
OLLAMA_EMBEDDING_COLUMN=embedding_nomic
```

### Para cambiar a OpenAI.com:
1. Editar `.env`
2. Cambiar:
   ```env
   OPENAI_CHAT_HOST=openai
   OPENAI_EMBED_HOST=openai
   OPENAICOM_KEY=sk-tu-clave-aqui
   OPENAICOM_CHAT_MODEL=gpt-3.5-turbo
   OPENAICOM_EMBED_MODEL=text-embedding-3-large
   OPENAICOM_EMBED_DIMENSIONS=1024
   OPENAICOM_EMBEDDING_COLUMN=embedding_3l
   ```

---

## 🆘 Errores Comunes

### ❌ "connection refused"
```
Error: ERROR: could not translate host name "localhost" to address: getaddrinfo failed
```
**Solución**: PostgreSQL no está corriendo
```powershell
# En Windows, verificar que PostgreSQL está como servicio:
# Services > PostgreSQL > Iniciar
# O usando psql:
pg_isready -h localhost -p 5432
```

### ❌ "pgvector extension not available"
```
Error: pgvector extension is not installed
```
**Solución**: Instalar pgvector en PostgreSQL
```powershell
# Abrir pgAdmin o conectarse con psql:
psql -U postgres -c "CREATE EXTENSION IF NOT EXISTS vector"
```

### ❌ "OPENAI_CHAT_HOST is required"
```
Error: OPENAI_CHAT_HOST must be set to one of: azure, openai, ollama, github
```
**Solución**: Falta configuración en `.env`. Opciones:
- Instalar Ollama: https://ollama.ai
- O configurar clave OpenAI en `.env`

### ❌ Puerto ya en uso
```
Error: bind: address already in use
```
**Solución**: Cambiar puerto
```powershell
# Backend en otro puerto:
python -m uvicorn fastapi_app:create_app --factory --reload --port 8001

# Frontend en otro puerto:
npm run dev -- --port 5174
```

---

## 🛠️ Comandos Útiles

```powershell
# Ver estado de PostgreSQL
pg_isready -h localhost -p 5432

# Conectarse a PostgreSQL
psql -U postgres -d postgres

# Ver todas las bases de datos
psql -U postgres -c "\l"

# Recrear base de datos (borra todo y crea de nuevo)
python src/backend/fastapi_app/setup_postgres_database.py
python src/backend/fastapi_app/setup_postgres_seeddata.py

# Limpiar caché de npm
npm cache clean --force

# Ver logs en vivo del backend
python -m uvicorn fastapi_app:create_app --factory --reload --log-level debug
```

---

## 📚 Estructura Principales

```
src/
├── backend/                    # FastAPI app
│   ├── fastapi_app/
│   │   ├── __init__.py        # App factory
│   │   ├── api_models.py      # Pydantic models
│   │   ├── postgres_engine.py # DB connection
│   │   ├── postgres_searcher.py # Search logic
│   │   ├── rag_simple.py      # RAG básico
│   │   ├── rag_advanced.py    # RAG avanzado
│   │   ├── openai_clients.py  # OpenAI/Ollama
│   │   ├── routes/
│   │   │   ├── api_routes.py  # API endpoints
│   │   │   └── frontend_routes.py # Static files
│   │   ├── setup_postgres_database.py  # Init DB
│   │   └── setup_postgres_seeddata.py  # Load data
│   └── Dockerfile             # Para Docker
└── frontend/                   # React app
    ├── src/
    │   ├── index.tsx          # Entry point
    │   ├── components/        # React components
    │   └── pages/             # Page components
    ├── package.json
    ├── vite.config.ts
    └── tsconfig.json
```

---

## 📞 Soporte

Si tienes problemas:
1. Revisa que PostgreSQL esté corriendo
2. Verifica que `.env` esté configurado correctamente
3. Asegúrate de que Ollama está corriendo (si lo usas)
4. Revisa los logs en la terminal del backend
5. Verifica la consola del navegador (F12) para errores del frontend

---

**¡Listo para usar! Solo sigue los 3 pasos principales.** 🎉
