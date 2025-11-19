# 🏔️ Sistema de Traducción Quechua-Español

<div align="center">

![React](https://img.shields.io/badge/React-19.1.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-5.4.21-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-4.1.11-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

**Sistema web de traducción bidireccional Quechua ↔ Español con IA**

[Demo](#) • [Documentación](#características) • [Instalación](#instalación)

</div>

---

## 📋 Información del Proyecto
```
UNIVERSIDAD ESTATAL DE MILAGRO
DESARROLLO WEB - COMPONENTE PRÁCTICO
AUTOR: RUBEN ANDRADE
```

---

## 📖 Descripción

Sistema web de traducción bidireccional entre Quechua (Runa Simi) y Español, desarrollado como componente práctico de la asignatura Desarrollo Web. Utiliza un modelo de inteligencia artificial basado en BERT para procesamiento de lenguaje natural, proporcionando traducciones de alta calidad con feedback de confianza.

La aplicación está construida como una SPA (Single Page Application) moderna con React 19, ofreciendo una experiencia de usuario fluida y responsive que se adapta desde dispositivos móviles hasta pantallas de escritorio.

---

## ✨ Características

- 🔄 **Traducción Bidireccional** - Quechua ↔ Español con un clic
- 🤖 **Modelo BERT** - Procesamiento con inteligencia artificial
- 📊 **Feedback de Confianza** - Indicador visual de precisión (0-100%)
- 💾 **Historial Persistente** - Guarda traducciones en localStorage
- ⭐ **Sistema de Favoritos** - Marca y gestiona traducciones importantes
- 🔍 **Búsqueda en Tiempo Real** - Filtra historial instantáneamente
- 📱 **Diseño Responsive** - Adaptable a móviles, tablets y desktop
- 🎨 **UI Moderna** - Interfaz limpia con TailwindCSS
- ⚡ **Carga Rápida** - Optimizado con Vite y SWC

---

## 🛠️ Stack Tecnológico

### Frontend
- **React 19** - Librería UI con componentes reactivos
- **Vite 5.4** - Build tool ultra-rápido con HMR
- **TailwindCSS v4** - Framework CSS utility-first
- **Axios** - Cliente HTTP con interceptores
- **Zustand** - Gestión de estado global ligera
- **Lucide React** - Iconos SVG optimizados

### Backend
- **Node.js + Express** - API REST
- **BERT (Transformers)** - Modelo de IA para traducción
- **Python** - Motor de procesamiento
- **Diccionario personalizado** - Base de datos lingüística

---

## 📁 Estructura del Proyecto
```
quechua-translation-frontend/
│
├── src/
│   ├── components/          # Componentes React
│   │   ├── features/        # Componentes de funcionalidad
│   │   │   └── translator/  # Módulo de traducción
│   │   ├── layout/          # Estructura (Header, Footer)
│   │   └── ui/              # Componentes base reutilizables
│   │
│   ├── hooks/               # Custom React Hooks
│   │   ├── useTranslation.js    # Lógica de traducción
│   │   └── useApi.js            # Peticiones HTTP genéricas
│   │
│   ├── services/            # Servicios de comunicación
│   │   ├── api.js               # Cliente Axios configurado
│   │   └── translationService.js # API calls de traducción
│   │
│   ├── stores/              # Estado global (Zustand)
│   │   └── translationStore.js  # Store con persistencia
│   │
│   ├── utils/               # Utilidades
│   │   └── constants.js         # Constantes de la app
│   │
│   ├── App.jsx              # Componente raíz
│   └── main.jsx             # Punto de entrada
│
├── public/                  # Archivos estáticos
├── index.html               # HTML base
├── vite.config.js           # Configuración de Vite
├── tailwind.config.js       # Configuración de Tailwind
└── package.json             # Dependencias
```

---

## 🚀 Instalación

### Prerrequisitos
- Node.js 18+ 
- npm o yarn

### Pasos
```bash
# 1. Clonar repositorio
git clone https://github.com/levi1519/-S15-COMPONENTE-PR-CTICO_2.git

# 2. Navegar a la carpeta
cd -S15-COMPONENTE-PR-CTICO_2

# 3. Instalar dependencias
npm install

# 4. Ejecutar en desarrollo
npm run dev

# 5. Abrir en navegador
# http://localhost:5173
```

### Build para Producción
```bash
npm run build
npm run preview
```

---

## 🔌 API Endpoints

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST` | `/api/v1/translate` | Traducir texto |
| `GET` | `/api/v1/model-info` | Información del modelo BERT |
| `GET` | `/api/v1/health` | Estado del servidor |

### Ejemplo de Request
```javascript
POST /api/v1/translate
Content-Type: application/json

{
  "text": "Napaykullayki",
  "sourceLanguage": "qu",
  "targetLanguage": "es"
}
```

### Ejemplo de Response
```javascript
{
  "success": true,
  "data": {
    "translatedText": "Hola",
    "confidence": 0.95,
    "method": "BERT",
    "processingTime": 234,
    "tokenCount": 3
  }
}
```

---

## 🏗️ Arquitectura
```
┌─────────────────────────────────────────────┐
│          Frontend (React + Vite)            │
│  • Componentes UI                           │
│  • Gestión de estado (Zustand)             │
│  • Persistencia (localStorage)             │
└──────────────────┬──────────────────────────┘
                   │ HTTP/REST
                   ▼
┌─────────────────────────────────────────────┐
│       Backend API (Node.js + Express)       │
│  • Endpoints REST                           │
│  • Validación de datos                      │
│  • Manejo de errores                        │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│      Motor de IA (Python + BERT)            │
│  • Modelo de transformers                   │
│  • Diccionario Quechua-Español             │
│  • Cálculo de confianza                     │
└─────────────────────────────────────────────┘
```

---

## 🎯 Roadmap

- [ ] Soporte para más variantes del Quechua (Cusco, Ayacucho, Ancash)
- [ ] Síntesis de voz (Text-to-Speech)
- [ ] Reconocimiento de voz (Speech-to-Text)
- [ ] Modo offline con Service Workers
- [ ] Aplicación móvil nativa (React Native)
- [ ] API pública documentada con Swagger
- [ ] Traducción de documentos PDF/DOCX

---

## 📸 Screenshots

_Próximamente: Capturas de pantalla de la interfaz_

---

## 🤝 Créditos

- **Universidad Estatal de Milagro** - Institución académica
- **Docentes del curso** - Guía y supervisión
- **Comunidad Quechua** - Preservación del idioma

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver `LICENSE` para más detalles.

---

## 📞 Contacto

**Ruben Andrade**  
GitHub: [@levi1519](https://github.com/levi1519)

---

<div align="center">

**Hecho con ❤️ para la preservación del Quechua**

⭐ Si te gusta este proyecto, dale una estrella en GitHub

</div>
