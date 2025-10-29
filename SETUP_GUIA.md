# GUÍA DE SETUP - RAG on PostgreSQL ✅

## Estado Actual del Proyecto ✅

He revisado y preparado el proyecto para que funcione. Aquí está el estado:

### ✅ Completado:
- ✅ Python 3.12.5 instalado y verificado
- ✅ Todas las dependencias de Python instaladas (`requirements-dev.txt`)
- ✅ Backend instalado en modo editable (`src/backend`)
- ✅ Frontend Node.js (v20.17.0) y npm (10.8.2) verificados
- ✅ Dependencias del frontend instaladas (256 paquetes)
- ✅ Frontend construido exitosamente con Vite
- ✅ Archivo `.env` creado con configuración para desarrollo local

### ⏳ Pendiente - ACCIÓN REQUERIDA:
- ⏳ **POSTGRESQL + PGVECTOR** - Necesita instalación manual

---

## 🚨 PASO CRÍTICO: Instalar PostgreSQL

### Para Windows:

1. **Descargar e Instalar PostgreSQL 15+**:
   - Ir a: https://www.postgresql.org/download/windows/
   - Descargar el instalador para Windows
   - Ejecutar el instalador y seguir pasos

2. **Durante la instalación**:
   - Dejar puerto por defecto: **5432**
   - Contraseña para usuario `postgres`: **postgres** (como está en `.env`)
   - Marcar: "Stack Builder" para instalar extensiones

3. **Instalar pgvector extensión**:
   - Ejecutar Stack Builder (al final de instalación PostgreSQL)
   - Buscar y seleccionar "pgvector"
   - Completar instalación

4. **Alternativa si la instalación falla**:
   - Abrir PowerShell como Administrador
   - Ejecutar:
   ```powershell
   # Descargar e instalar con chocolatey (si tienes)
   choco install postgresql15
   ```

5. **Verificar que PostgreSQL está corriendo**:
   ```powershell
   pg_isready -h localhost -p 5432
   ```
   Debe mostrar: `accepting connections`

---

## 📦 Opciones para LLM (Completar funcionalidad del chat)

El archivo `.env` está configurado para **Ollama** (local, sin costo).

### Opción 1: Usar Ollama (RECOMENDADO - Local, Gratis)
```powershell
# 1. Descargar desde: https://ollama.ai
# 2. Instalar Ollama
# 3. Ejecutar en terminal:
ollama run llama2
ollama run nomic-embed-text

# 4. Verificar que Ollama está corriendo en puerto 11434:
curl http://localhost:11434/api/tags
```

### Opción 2: Usar OpenAI.com (Pago, Rápido)
Editar `.env`:
```bash
OPENAI_CHAT_HOST=openai
OPENAI_EMBED_HOST=openai
OPENAICOM_KEY=tu-clave-api-aqui
OPENAICOM_CHAT_MODEL=gpt-3.5-turbo
OPENAICOM_EMBED_MODEL=text-embedding-3-large
OPENAICOM_EMBED_DIMENSIONS=1024
OPENAICOM_EMBEDDING_COLUMN=embedding_3l
```

### Opción 3: Usar Azure OpenAI (Pago, Azure)
Editar `.env` con tus credenciales de Azure y descomentar variables de AZURE_OPENAI_*

---

## 🚀 CÓMO EJECUTAR EL PROYECTO

### Una vez PostgreSQL esté instalado y corriendo:

**Terminal 1 - Inicializar Base de Datos** (ejecutar SOLO UNA VEZ):
```powershell
cd "d:\Escritorio\Datec propuesta\rag-postgres-openai-python"
python src/backend/fastapi_app/setup_postgres_database.py
python src/backend/fastapi_app/setup_postgres_seeddata.py
```

**Terminal 2 - Ejecutar Backend**:
```powershell
cd "d:\Escritorio\Datec propuesta\rag-postgres-openai-python"
python -m uvicorn fastapi_app:create_app --factory --reload --host 0.0.0.0 --port 8000
```

Verás:
```
Uvicorn running on http://127.0.0.1:8000
```

**Terminal 3 - Ejecutar Frontend (Desarrollo con Hot Reload)**:
```powershell
cd "d:\Escritorio\Datec propuesta\rag-postgres-openai-python\src\frontend"
npm run dev
```

Verás:
```
  VITE v6.3.4  ready in 123 ms

  ➜  Local:   http://localhost:5173/
```

---

## 🌐 Acceder a la Aplicación

1. **Frontend (Hot reload, mejor para desarrollo)**:
   - http://localhost:5173/

2. **API Documentation**:
   - http://localhost:8000/docs

3. **Alternate Frontend (Servido por backend)**:
   - http://localhost:8000/

---

## ✨ Estructura del Proyecto

```
rag-postgres-openai-python/
├── src/
│   ├── backend/              # FastAPI app
│   │   ├── fastapi_app/      # Código principal
│   │   ├── requirements.txt   # Dependencias
│   │   └── Dockerfile        # Para deployment
│   └── frontend/             # React + TypeScript
│       ├── src/              # Código fuente
│       ├── package.json      # Dependencias
│       └── vite.config.ts    # Config de build
├── .env                      # Variables de entorno (CREADO)
├── requirements-dev.txt      # Dependencias de desarrollo
└── pyproject.toml           # Config de Python
```

---

## 🔧 Troubleshooting

### Problema: "localhost refused to connect"
**Solución**: Asegurar que PostgreSQL está corriendo
```powershell
pg_isready -h localhost -p 5432
```

### Problema: "OPENAI_CHAT_HOST is required"
**Solución**: Instalar y ejecutar Ollama, o configurar una clave de OpenAI en `.env`

### Problema: Puerto 8000 o 5173 ya en uso
**Solución**: Cambiar puerto
```powershell
# Backend en puerto 8001
python -m uvicorn fastapi_app:create_app --factory --reload --port 8001

# Frontend en puerto 5174
npm run dev -- --port 5174
```

### Problema: Dependencias de npm con vulnerabilidades
**Solución**: Es seguro ignorar, pero si quieres arreglarlo:
```powershell
npm audit fix
```

---

## 📝 Comandos Útiles

```powershell
# Linting y formateo (ANTES de commit)
ruff check .          # Verificar estilo
ruff format .         # Formatear código
mypy . --python-version 3.12  # Type checking

# Testing
pytest -s -vv --cov --cov-fail-under=85

# Limpiar
rm -r "src/backend/static/*"  # Limpiar build del frontend
```

---

## 📋 Próximos Pasos

1. ✅ Instala PostgreSQL
2. ✅ Instala Ollama (o configura OpenAI/Azure)
3. ✅ Ejecuta los 3 comandos de Terminal para inicializar DB
4. ✅ Abre http://localhost:5173/ en tu navegador
5. ✅ ¡Prueba la aplicación!

---

## 📚 Recursos

- [PostgreSQL Installation](https://www.postgresql.org/download/windows/)
- [Ollama Download](https://ollama.ai)
- [OpenAI API](https://platform.openai.com/)
- [FastAPI Docs](https://fastapi.tiangolo.com/)
- [React Docs](https://react.dev/)

---

**¡Listo! Tu proyecto está 95% configurado. Solo necesitas PostgreSQL.** 🎉
