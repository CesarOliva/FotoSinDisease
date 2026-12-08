<p align="center">
  <img src="docs/readme/banner.jpg" alt="FotoSinDisease: tu planta sana, desde una foto" width="100%">
</p>

# FotoSinDisease

**Tu planta sana, desde una foto.** Aplicación web para identificar plantas, revisar su salud y organizar el riego con inteligencia artificial.

![Estado](https://img.shields.io/badge/estado-MVP%20local-orange)
![Next.js](https://img.shields.io/badge/Next.js-16-black)
![React](https://img.shields.io/badge/React-19-61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688)
![Licencia](https://img.shields.io/badge/licencia-MIT-blue)

FotoSinDisease (proyecto FloraSense) es una aplicación web que convierte una fotografía en una ficha de cuidados. A partir de una o varias fotos identifica la especie, revisa la salud visible de la planta, propone un diagnóstico con recomendaciones contextualizadas y calcula cuánta agua y cada cuánto regarla. Las plantas que el usuario guarda se conservan en el dispositivo y alimentan recordatorios de riego ordenados por urgencia.

> **Propósito:** identificar, diagnosticar y recordar el riego en un solo flujo, sin cuentas ni fricción: las plantas viven en el navegador del usuario.

El frontend se organiza en rutas por herramienta (inicio, identificar, diagnosticar, calculadora de agua, recordatorios y detalle) y en un flujo de diagnóstico de cuatro pasos: fotos, especie, entorno y resultados. El backend expone una API en FastAPI que orquesta Pl@ntNet para la identificación y un modelo local (Ollama) para redactar las fichas de cuidados. En desarrollo, el frontend incluye un modo de datos simulados que reproduce cada respuesta y permite trabajar sin backend ni claves de API.

## Capturas

| Inicio | Identificar |
| :---: | :---: |
| [![Inicio](docs/readme/inicio.jpg)](docs/readme/inicio.jpg) | [![Identificar](docs/readme/identificar.jpg)](docs/readme/identificar.jpg) |
| Hero con el lema, las cuatro herramientas y el consejo del día. | Especie candidata con similitud, fotos y acceso a la ficha. |

| Ficha de cuidados | Diagnosticar |
| :---: | :---: |
| [![Ficha de cuidados](docs/readme/ficha.jpg)](docs/readme/ficha.jpg) | [![Diagnosticar](docs/readme/diagnosticar.jpg)](docs/readme/diagnosticar.jpg) |
| Luz, riego, temperatura, sustrato y problemas comunes. | Resultado del diagnóstico con salud y datos del entorno. |

| Recomendaciones | Calculadora de agua |
| :---: | :---: |
| [![Recomendaciones](docs/readme/recomendaciones.jpg)](docs/readme/recomendaciones.jpg) | [![Calculadora de agua](docs/readme/agua.jpg)](docs/readme/agua.jpg) |
| Acciones priorizadas y vista de la planta analizada. | Cantidad y frecuencia estimadas según maceta y entorno. |

| Recordatorios | Mis plantas |
| :---: | :---: |
| [![Recordatorios](docs/readme/recordatorios.jpg)](docs/readme/recordatorios.jpg) | [![Mis plantas](docs/readme/mis-plantas.jpg)](docs/readme/mis-plantas.jpg) |
| Plantas ordenadas por urgencia de riego. | Las plantas guardadas aparecen también en el inicio. |

Las capturas se tomaron ejecutando el proyecto en local (`localhost:3000`) con el modo de datos simulados activado; no existe un despliegue público estable. La foto de planta usada en los flujos es de demostración (Wikimedia Commons, *Monstera deliciosa*).

## Qué incluye

- **Identificar:** hasta 3 fotos; especies candidatas con porcentaje de similitud y ficha de cuidados.
- **Diagnosticar:** flujo de 4 pasos que combina fotos, especie confirmada y entorno para evaluar la salud.
- **Estado de salud:** síntomas visibles, severidad, posibles causas y aviso de que no es un diagnóstico botánico.
- **Recomendaciones:** acciones priorizadas por ubicación, luz, riego, sustrato, drenaje, humedad y seguimiento.
- **Calculadora de agua:** estima cantidad (ml) y frecuencia (días) según maceta, luz, estación y drenaje.
- **Recordatorios:** lista de plantas ordenada por urgencia, con barra de riego y ajuste de frecuencia.
- **Mis plantas:** guarda plantas y miniaturas en `localStorage`, sin cuentas ni servidor.
- **Modo demo:** respuestas simuladas (mocks) para desarrollar sin backend ni claves de API.

## Cómo funciona

1. **Identifica.** Toma una o varias fotos; la app muestra especies candidatas con su nivel de coincidencia.
2. **Diagnostica.** Confirma la especie, describe el entorno y revisa la salud, las causas probables y las recomendaciones.
3. **Cuida.** Calcula el riego, guarda la planta en Mis plantas y consulta los recordatorios ordenados por urgencia.

## Stack tecnológico

| Capa | Tecnología | Uso |
| --- | --- | --- |
| Frontend | Next.js 16.4 · React 19.3 · TypeScript 5 | App Router, componentes de servidor y cliente. |
| Estilos | Tailwind CSS 4 · shadcn/ui (Radix) | Sistema visual botánico y componentes accesibles. |
| Estado | localStorage · useSyncExternalStore | Mis plantas, riego y miniaturas sin cuentas. |
| Backend | FastAPI · Pydantic · Python 3.10+ | API REST que orquesta identificación y fichas. |
| Identificación | Pl@ntNet API | Especies candidatas con puntuación de similitud. |
| Fichas | Ollama · llama3.2:1b | Cuidados generados en local y catálogo cacheado. |
| Segmentación | Grounding DINO + SAM 2 | Recorte opcional de la planta (experimental; el MVP usa mocks). |
| Estado del proyecto | MVP local | Demo con mocks; deploy en Vercel + hosting Python previsto. |

## Requisitos

- Node.js 22 o posterior y npm.
- Python 3.10 o posterior para el backend.
- Opcional: Ollama para generar fichas de cuidados.
- Opcional: una clave de Pl@ntNet para identificación real.

Para probar la interfaz no necesitas backend, MySQL ni claves: el modo demo viene activado por defecto.

## Puesta en marcha

### Modo demo, sin backend

```powershell
cd frontend
npm install
npm run dev
```

Abre `http://localhost:3000`. Sin archivo `.env.local`, el frontend usa respuestas simuladas. Si copiaste `frontend/.env.example`, pon `NEXT_PUBLIC_USE_MOCKS=true` para mantener la demo.

### Aplicación completa

En una terminal, prepara el backend:

```powershell
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
Copy-Item .env.example .env
uvicorn main:app --reload --port 8000
```

En macOS o Linux, activa el entorno con `source .venv/bin/activate`.

En otra terminal, arranca el frontend apuntando a la API local:

```powershell
cd frontend
Copy-Item .env.example .env.local
```

Edita `frontend/.env.local`:

```dotenv
NEXT_PUBLIC_API_BASE_URL=http://localhost:8000
NEXT_PUBLIC_USE_MOCKS=false
```

Después:

```powershell
npm install
npm run dev
```

Ajusta también `FRONTEND_ORIGINS=http://localhost:3000` en `backend/.env` si copiaste la plantilla, para que CORS acepte el frontend local.

### Variables principales

| Archivo | Variable | Uso |
| --- | --- | --- |
| `frontend/.env.local` | `NEXT_PUBLIC_API_BASE_URL` | URL del backend (`http://localhost:8000`). |
| `frontend/.env.local` | `NEXT_PUBLIC_USE_MOCKS` | `true` para demo; `false` para API real. |
| `frontend/.env.local` | `NEXT_PUBLIC_MAX_UPLOAD_SIZE_MB` | Tamaño máximo por foto (5 MB por defecto). |
| `backend/.env` | `PLANTNET_API_KEY` | Clave de Pl@ntNet para identificación real. |
| `backend/.env` | `FRONTEND_ORIGINS` | Orígenes permitidos por CORS, separados por coma. |
| `backend/.env` | `OLLAMA_BASE_URL` | URL de Ollama (`http://localhost:11434`). |
| `backend/.env` | `OLLAMA_MODEL` | Modelo de fichas (`llama3.2:1b` por defecto). |
| `backend/.env` | `MAX_UPLOAD_SIZE_MB` | Límite de subida en el backend. |
| `backend/.env` | `MAX_IMAGES_PER_REQUEST` | Fotos por solicitud (3 por defecto). |

Las claves de API viven solo en el backend. No las pongas en variables `NEXT_PUBLIC_*`.

## IA local y catálogo

Instala Ollama y descarga el modelo:

```powershell
ollama pull llama3.2:1b
ollama serve
```

Con Ollama en marcha, el backend genera fichas de cuidados a partir del nombre científico. Las fichas se cachean y el catálogo de `backend/data/plants.json` tiene prioridad, de modo que las especies incluidas se sirven al instante sin llamar al modelo. Para generar o completar el catálogo:

```powershell
cd backend
python scripts/build_catalog.py               # solo las especies que faltan
python scripts/build_catalog.py --only "Ficus lyrata"
python scripts/build_catalog.py --force       # regenera las no revisadas
```

Las entradas con `reviewed: true` nunca se sobrescriben. Todas las fichas se muestran con un aviso de que son generadas por IA y no verificadas con una fuente externa.

## API

| Método | Ruta | Uso |
| --- | --- | --- |
| `GET` | `/health` | Estado del servicio. |
| `POST` | `/api/identify` | Identificación de especies con Pl@ntNet (multipart, 1–3 imágenes). |
| `GET` | `/api/plants/profile` | Ficha de cuidados por nombre científico (catálogo u Ollama). |

El contrato del flujo de diagnóstico incluye además `POST /api/analyze` (salud y recomendaciones) y `POST /api/segment` (recorte con Grounding DINO + SAM 2). En este MVP el frontend resuelve ambas con mocks; el contrato completo está en el plan de implementación.

Límites de entrada: JPG o PNG, hasta 3 fotos por solicitud y 5 MB por imagen.

## Rutas del frontend

| Ruta | Herramienta |
| --- | --- |
| `/` | Inicio, cuatro herramientas y Mis plantas. |
| `/identificar` | Identificación por foto y ficha de cuidados. |
| `/diagnosticar` | Flujo de fotos, especie, entorno y resultados. |
| `/calculadora-agua` | Estimación de cantidad y frecuencia de riego. |
| `/recordatorios` | Próximo riego de cada planta guardada. |
| `/recordatorios/[id]` | Detalle de una planta y su recordatorio. |

## Estructura del proyecto

```text
frontend/          # Next.js + TypeScript + Tailwind + shadcn/ui (App Router)
backend/           # FastAPI + Pydantic
├── api/           # Routers (/health, /api/identify, /api/plants/profile)
├── services/      # catálogo y caché de fichas
├── data/          # plants.json y fixtures
└── scripts/       # generación del catálogo
docs/              # plan de implementación, identidad de marca y deuda técnica
scripts/           # arranque local, Caddy y utilidades PowerShell
```

## Estado

MVP local en desarrollo. La aplicación está pensada para ejecutarse en local (`http://localhost:3000`); no hay una demo pública estable. No usa base de datos ni autenticación: las plantas y el riego se guardan en `localStorage`, y las imágenes enviadas al backend son temporales.

## Documentación

- [Plan de implementación](docs/FloraSense_Plan_Implementacion_8_Dias.md)
- [Identidad de marca](docs/identidad-marca.md)
- [Deuda técnica](docs/DEUDA_TECNICA.md)
- [README del frontend](frontend/README.md)
- [Licencia](LICENSE)

## Seguridad

- Las claves de API solo van en `backend/.env`.
- Git ignora `.env` y `.env.local`.
- Las imágenes se procesan como archivos temporales y no se persisten.
- Restringe `FRONTEND_ORIGINS` a los orígenes que realmente usan la API.

## Licencia

Este proyecto se distribuye bajo la [licencia MIT](LICENSE).
