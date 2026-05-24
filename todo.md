# StoryAI — TODO

## Configuración y Branding
- [x] Generar logo de la app (ícono de pluma/libro con estilo IA)
- [x] Configurar paleta de colores literaria en theme.config.js
- [x] Actualizar app.config.ts con nombre y branding
- [x] Actualizar icon-symbol.tsx con íconos necesarios

## Estructura de Navegación
- [x] Configurar 5 tabs: Inicio, Historias, Escribir, Asistente, Personajes
- [x] Crear layout raíz con navegación entre pantallas y tRPC/QueryClient

## Pantalla Home (Inicio)
- [x] Saludo personalizado con hora del día
- [x] Tarjeta "Continuar escribiendo" (última historia activa)
- [x] Accesos rápidos a funciones principales
- [x] Estadísticas del escritor (palabras, historias, racha)
- [x] Consejo del día de escritura

## Pantalla Mis Historias (Biblioteca)
- [x] Lista de historias con FlatList y tarjetas visuales
- [x] Filtros por género literario
- [x] Búsqueda por título
- [x] Botón flotante para nueva historia
- [x] Modal de creación de nueva historia con campos básicos
- [x] Opción de generar premisa con IA al crear historia

## Pantalla Editor (Escribir)
- [x] Área de texto limpia y minimalista
- [x] Barra superior con título editable y contador de palabras
- [x] Autoguardado con AsyncStorage
- [x] Barra de herramientas IA flotante (Continuar, Diálogo, Escena, Revisar)
- [x] Panel de sugerencia IA como modal deslizable
- [x] Estado vacío cuando no hay historia activa

## Pantalla Asistente IA (Chat)
- [x] Interfaz de chat conversacional
- [x] Tarjetas de herramientas rápidas (Personaje, Trama, Conflicto, Mundo, Desbloquear)
- [x] Historial de conversación persistente por historia
- [x] Botón para limpiar conversación
- [x] Estado vacío con instrucciones

## Pantalla Personajes
- [x] Lista de personajes de la historia activa
- [x] Ficha detallada de personaje (modal)
- [x] Generación de personaje completo con IA
- [x] Formulario de creación/edición manual

## Backend y IA
- [x] Endpoint tRPC para continuar historia con IA
- [x] Endpoint tRPC para generar diálogo con IA
- [x] Endpoint tRPC para describir escena con IA
- [x] Endpoint tRPC para revisar párrafo con IA
- [x] Endpoint tRPC para chat general con asistente
- [x] Endpoint tRPC para generar personaje con IA
- [x] Endpoint tRPC para generar premisa de historia con IA
- [x] Tests unitarios para todos los endpoints de IA

## Almacenamiento Local
- [x] Contexto global de historia activa (StoriesProvider)
- [x] Persistencia de historias con AsyncStorage
- [x] Persistencia de personajes por historia
- [x] Persistencia de historial de chat por historia
- [x] Estadísticas del escritor persistentes

## Componentes Reutilizables
- [x] GenreBadge - etiqueta de género
- [x] LoadingOverlay - overlay de carga
- [x] StoryCard - tarjeta de historia
- [x] ChatBubble - burbuja de chat
- [x] CharacterDetailModal - ficha de personaje

## Pulido y Entrega
- [x] Modo oscuro verificado en todas las pantallas
- [x] Estados de carga para llamadas IA
- [x] Manejo de errores en llamadas IA
- [x] Checkpoint final y entrega al usuario

## Mejoras: Escritura Larga con IA
- [x] Endpoint backend para generar capítulo completo (1000-3000 palabras)
- [x] Endpoint backend para expandir un párrafo en escena larga
- [x] Endpoint backend para generar escena completa desde descripción
- [x] Endpoint backend para desarrollar arco narrativo completo
- [x] Endpoint backend para generar backstory de personaje extendido
- [x] Endpoint backend para análisis narrativo de la historia
- [x] Rediseñar editor con panel lateral de herramientas IA avanzadas
- [x] Modo "Escritura Colaborativa": IA escribe, usuario edita en tiempo real
- [x] Generación de capítulo completo desde el editor
- [x] Panel de expansión de texto (seleccionar fragmento y expandir)
- [x] Rediseñar asistente con herramientas narrativas profundas
- [x] Herramienta: Planificador de trama (estructura en 3 actos)
- [x] Herramienta: Generador de escena completa
- [x] Herramienta: Desarrollador de backstory de personaje
- [x] Herramienta: Analizador de coherencia narrativa
- [x] Herramienta: Generador de capítulo completo desde sinopsis
- [x] Historial de generaciones guardado por historia

## Integración Proveedores Gratuitos
- [x] Crear sistema de configuración de proveedores en AsyncStorage
- [x] Backend: soporte multi-proveedor LLM (Gemini Flash, Groq, OpenRouter, Manus)
- [x] Backend: generación de imágenes con Pollinations.ai (gratis con key)
- [x] Backend: generación de imágenes con Hugging Face FLUX (gratis con key)
- [x] Backend: generación de música con MusicGen via Hugging Face (gratis con key)
- [x] Backend: generación de música con Pollinations audio (gratis con key)
- [x] Pantalla de Configuración con selector de proveedor de texto
- [x] Pantalla de Configuración con entrada de API keys segura
- [x] Pantalla de Configuración con selector de proveedor de imágenes
- [x] Pantalla de Configuración con selector de proveedor de música
- [x] Guía de registro en cada servicio gratuito dentro de la app
- [x] Pantalla de Imágenes: generar portada/ilustración para la historia
- [x] Pantalla de Música: generar música ambiental para escribir
- [x] Test de conexión para verificar que la API key funciona

## Migración Sin Servidor (100% independiente)
- [ ] Crear cliente directo de IA (lib/ai-client.ts) sin servidor
- [ ] Soporte Gemini Flash directo desde dispositivo
- [ ] Soporte Groq directo desde dispositivo
- [ ] Soporte OpenRouter directo desde dispositivo
- [ ] Soporte Pollinations imagen directo desde dispositivo
- [ ] Soporte HuggingFace imagen directo desde dispositivo
- [ ] Soporte MusicGen/Pollinations audio directo desde dispositivo
- [ ] Migrar pantalla Escribir a cliente directo
- [ ] Migrar pantalla Asistente a cliente directo
- [ ] Migrar pantalla Historias (premisa) a cliente directo
- [ ] Migrar pantalla Personajes a cliente directo
- [ ] Migrar pantalla Imágenes a cliente directo
- [ ] Migrar pantalla Música a cliente directo
- [ ] Eliminar dependencia de tRPC en pantallas principales
- [ ] Verificar compatibilidad web (PC) y móvil

## Exportación e Importación
- [x] Crear lib/export-import.ts con lógica de exportación/importación
- [x] Exportar historia como .storyai (JSON completo: historia + personajes + chat)
- [x] Importar historia desde archivo .storyai (restaura todo)
- [x] Exportar historia como PDF (texto formateado para leer/imprimir)
- [x] Exportar historia como TXT (texto plano)
- [x] Modal de opciones de exportación en pantalla de historias
- [x] Botón de importar historia en pantalla de historias

## Sincronización Google Drive
- [ ] Crear lib/google-drive.ts con OAuth2 y Drive API
- [ ] Guardar/cargar Google access token en SecureStore
- [ ] Subir backup completo (.storyai) a carpeta StoryAI en Drive
- [ ] Descargar y fusionar historias desde Drive
- [ ] Detectar conflictos (misma historia modificada en dos dispositivos)
- [ ] Pantalla de sincronización con estado y progreso
- [ ] Botón de sincronizar en pantalla principal
- [ ] Configuración de Google Client ID en Ajustes
- [ ] Sincronización automática al abrir la app (opcional)
