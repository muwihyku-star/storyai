# StoryAI — Diseño de Interfaz Móvil

## Concepto Visual

Una aplicación para escritores creativos que combina la elegancia de un cuaderno literario con la potencia de la inteligencia artificial. El diseño evoca la sensación de un manuscrito moderno: tipografía cuidada, colores cálidos y espacios generosos para la escritura.

---

## Paleta de Colores

| Token | Luz (Light) | Oscuro (Dark) | Uso |
|-------|-------------|---------------|-----|
| `primary` | `#7C3AED` (violeta) | `#9D5FF5` | Acciones principales, IA |
| `background` | `#FAFAF8` (crema) | `#0F0E14` | Fondo de pantalla |
| `surface` | `#F3F0EB` (pergamino) | `#1A1825` | Tarjetas, paneles |
| `foreground` | `#1C1917` (tinta) | `#F5F3F0` | Texto principal |
| `muted` | `#78716C` | `#A8A29E` | Texto secundario |
| `border` | `#E7E5E4` | `#2D2B3A` | Bordes sutiles |
| `accent` | `#D97706` (ámbar) | `#F59E0B` | Destacados, etiquetas |

---

## Lista de Pantallas

### 1. Home — Inicio
- Saludo personalizado con hora del día
- Tarjeta de "Continuar escribiendo" (última historia activa)
- Accesos rápidos: Nueva Historia, Mis Historias, Herramientas IA
- Estadísticas del escritor: palabras escritas, historias, racha de días
- Sugerencia diaria de escritura generada por IA

### 2. Mis Historias — Biblioteca
- Lista de historias del usuario (FlatList con tarjetas)
- Cada tarjeta muestra: título, género, palabras, fecha de edición, progreso
- Filtros por género (Fantasía, Romance, Thriller, Sci-Fi, etc.)
- Botón flotante para crear nueva historia
- Búsqueda por título

### 3. Editor — Escritura
- Área de texto principal limpia y minimalista (modo escritura inmersiva)
- Barra superior: título editable, contador de palabras, guardar
- Barra inferior flotante con herramientas IA:
  - Continuar historia
  - Sugerir diálogo
  - Describir escena
  - Revisar párrafo
- Panel lateral deslizable con estructura de capítulos
- Modo oscuro automático para escritura nocturna

### 4. Asistente IA — Chat
- Interfaz de chat conversacional con el asistente
- Contexto de la historia activa cargado automáticamente
- Herramientas especializadas en tarjetas:
  - Desarrollar personaje
  - Crear trama
  - Generar conflicto
  - Describir mundo
  - Superar bloqueo creativo
- Historial de conversación persistente por historia
- Respuestas con formato markdown renderizado

### 5. Personajes — Galería
- Lista de personajes de la historia activa
- Ficha de personaje: nombre, rol, descripción, rasgos, arco narrativo
- Generación de personaje completo con IA
- Relaciones entre personajes (mapa visual simple)

### 6. Configuración — Ajustes
- Preferencias de escritura (fuente, tamaño, espaciado)
- Modo de escritura (enfoque, estándar)
- Tema visual (claro/oscuro/automático)
- Idioma del asistente IA
- Exportar historia (texto plano, Markdown)

---

## Flujos Principales de Usuario

### Flujo 1: Crear nueva historia
1. Home → tap "Nueva Historia"
2. Modal: ingresar título, seleccionar género, descripción breve
3. Opción: "Generar premisa con IA" → IA propone sinopsis
4. Confirmar → abre Editor con primer capítulo en blanco
5. Editor listo para escribir

### Flujo 2: Continuar historia con IA
1. Editor → escribir texto → tap "Continuar"
2. IA analiza el contexto y genera continuación propuesta
3. Texto aparece en panel de sugerencia (no insertado aún)
4. Usuario acepta (inserta), edita o descarta
5. Continúa escribiendo

### Flujo 3: Desarrollar personaje con IA
1. Pantalla Personajes → tap "+" o desde Asistente IA
2. Ingresar nombre y rol básico
3. IA genera descripción completa, rasgos, motivaciones, voz
4. Usuario edita y guarda en la historia
5. Personaje disponible como contexto para el asistente

### Flujo 4: Chat con Asistente IA
1. Tab Asistente → contexto de historia cargado
2. Usuario escribe pregunta o usa herramienta rápida
3. IA responde con formato rico (markdown)
4. Usuario puede insertar fragmento directamente al editor
5. Historial guardado para referencia futura

---

## Componentes Clave

- `StoryCard` — tarjeta de historia con portada generativa, título, género, progreso
- `WritingEditor` — área de texto con autoguardado y contador
- `AIToolbar` — barra flotante con acciones de IA contextuales
- `CharacterCard` — ficha visual de personaje
- `ChatBubble` — burbuja de chat con soporte markdown
- `GenreTag` — etiqueta de género con color por categoría
- `WordCounter` — contador animado de palabras
- `SuggestionPanel` — panel deslizable con sugerencia de IA

---

## Tipografía

- **Títulos**: System font bold (SF Pro Display / Roboto)
- **Cuerpo de texto del editor**: Monospace o serif para sensación de escritura
- **UI general**: System font regular
- **Tamaño base**: 16px, escala 1.25

---

## Iconografía

- Estilo: SF Symbols (iOS) / Material Icons (Android)
- Tab bar: book.fill, pencil, sparkles, person.fill, gear
- Acciones IA: siempre acompañadas de ícono "sparkles" (✨) para distinguirlas
