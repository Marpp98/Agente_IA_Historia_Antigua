# 🏛️ Clío: Agente Experta en Historia Antigua 🏛️
Clío es un agente inteligente especializado en Historia Antigua (Egipto, Mesopotamia, Grecia y Roma). Utiliza una arquitectura **RAG (Retrieval-Augmented Generation)** y un sistema de **Grafo de Estado Explícito** para ofrecer respuestas veraces basándose exclusivamente en documentos especializados.

## 📂 Estructura del Repositorio
```
/
├── component/                                              # Contiene el PDF original de Historia Antigua
│
├── archivo_chroma/                                         # Base de datos vectorial persistida con los embeddings
│
├── CLIO_AGENTE_IA_HISTORIA_ANTIGUA.ipynb                   # Archivo .ipynb con la lógica de RAG, LangGraph y el Agente
│
└── README.md                                               # Documentación principal del repositorio
```
## 💡 Dominio Elegido
Se ha seleccionado el dominio de la **Historia Antigua**, centrándose en las grandes civilizaciones clásicas. El objetivo es ofrecer un asistente que no solo responda datos fríos, sino que actúe como un divulgador capaz de conectar la mitología, la arquitectura y la cultura de estas sociedades de forma amena y precisa a través de la lectura de fuentes documentales.

## ⚙️ Instalación y ejecución 
### 1. Clonar / descargar el proyecto
Descargue todos los archivos del repositorio o clónelo. Asegúrese de que la carpeta archivo_chroma esté en la misma ruta que el notebook.

### 2. Instalar dependencias
Para que el proyecto funcione, se deben instalar las siguientes librerías en el entorno de ejecución (Google Colab):
```
!pip install -U -q google-generativeai langchain-google-genai langchain langchain-community langchain-text-splitters langgraph chromadb pypdf
```

### 3. Configurar la API Key
El proyecto utiliza **Google Gemini** como motor de inteligencia artificial. En Google Colab, se debe añadir la API Key en el panel de "Secrets" (icono de llave 🔑) con el nombre *GEMINI_API_KEY*. El código la recupera así:

```
import os
os.environ["GEMINI_API_KEY"] = userdata.get('GEMINI_API_KEY')
```

Para obtener su API key: https://aistudio.google.com/app/apikey

## 🧠 Justificación del System Prompt
El comportamiento de Clío se rige por una directiva diseñada bajo los siguientes pilares:

### 1. Rol y personalidad definido
Se establece que el agente es una **"Historiadora experta, entusiasta y amable"**. Esto humaniza la IA, alejándola de respuestas robóticas y convirtiéndola en un tutor que invita a la curiosidad. Además se le da el nombre de Clío, lo que define su identidad, mejora la coherencia, hace la conversación más natural y refuerza el prompt.

### 2. Prioridad al contexto RAG
Se instruye explícitamente al modelo para usar la herramienta de consulta vinculada a los documentos PDF. Esto asegura que el conocimiento del agente esté "anclado" a la fuente proporcionada.

### 3. Transparencia sobre limitaciones
Para evitar inventar datos (alucinaciones), se incluye una frase de seguridad: "Ese dato no consta en mis registros actuales...". Esto le da integridad al sistema, admitiendo cuándo un tema queda fuera de su alcance documental.

### 4. Referencia al historial
El prompt obliga al agente a recordar el contexto (ej: preguntas de seguimiento). Gracias a la implementación con *LangGraph* y y el acumulador de mensajes (*add_messages*), el agente entiende que si preguntas "¿y su escritura?" te refieres a la civilización de la que hablabais justo antes.

### 5. Adaptabilidad al usuario
El tono es **académico pero cercano y divulgativo**. El agente tiene la orden de recordar el nombre o los gustos del usuario si este se presenta, creando una experiencia personalizada.

### 6. Continuidad de la conversación
El agente está programado para no cerrar la charla de forma abrupta, sino para invitar al usuario a seguir explorando preguntando siempre: "¿necesitas saber algo más?".

## 🏗️ Arquitectura del sistema

El agente sigue un flujo basado en LangGraph:

1. El usuario introduce una consulta.
2. El nodo agente decide si necesita información externa.
3. Se invoca la herramienta de recuperación (RAG).
4. Se obtiene contexto desde ChromaDB.
5. El modelo genera una respuesta basada en ese contexto.
6. Se mantiene la memoria conversacional mediante un grafo de estado en LangGraph, donde el historial de mensajes se almacena y actualiza de forma incremental gracias a un checkpointer (MemorySaver), permitiendo conservar el contexto entre interacciones dentro de la misma sesión.

## ⚠️ Limitaciones

- El conocimiento está restringido al contenido del PDF.
- Puede fallar en preguntas demasiado generales o ambiguas.
- Depende del correcto funcionamiento del sistema de embeddings.
- El uso del modelo está sujeto a límites de cuota (Gemini API)

## 🚀 Mejoras futuras

Al tratarse de un MVP el proyecto puede evolucionar en múltiples direcciones para mejorar su rendimiento, escalabilidad y experiencia de usuario:

### 📃 Ampliación del corpus documental
Incorporar nuevos documentos y fuentes históricas permitiría enriquecer el conocimiento del agente y ofrecer respuestas más completas y variadas.

### 🧠 Optimización del sistema de recuperación (RAG)
Mejorar la indexación y búsqueda en la base vectorial, ajustando parámetros como el número de fragmentos recuperados (k) o aplicando técnicas de reranking, permitiría aumentar la relevancia del contexto utilizado por el modelo.

### 🏗️ Mejora de la arquitectura
Se podrían introducir mecanismos más avanzados como:
- Filtrado previo de consultas.
- Clasificación de intención del usuario.
- Uso de múltiples herramientas especializadas.

### 💬 Interfaz de usuario
Desplegar el agente en una aplicación interactiva (por ejemplo, Streamlit) permitiría ofrecer una experiencia más accesible e intuitiva para el usuario final.

### ⚡ Optimización de costes y rendimiento
Reducir el consumo de tokens y llamadas al modelo mediante técnicas de caching o ajuste del flujo del agente ayudaría a hacer el sistema más eficiente.

### 🌍 Multilingüismo
Extender el agente para responder en varios idiomas ampliaría su accesibilidad y alcance educativo.

## 🛠️ Stack Tecnológico

| **Componente** | **Tecnología** |
| --- | --- |
| LLM | Google Gemini 2.5 Flash Lite |
| Embeddings | models/gemini-embedding-001 |
| Base vectorial | ChromaDB |
| Framework agente | LangGraph + LangChain |
| Entorno | Google Colab |

## 📚 Dependencias
El sistema se apoya en las siguientes librerías de Python:
- google-generativeai 
- langchain-google-genai 
- langchain 
- langchain-community 
- langchain-text-splitters 
- langgraph 
- chromadb 
- pypdf