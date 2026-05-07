# 🏛️ Agente especializado Historia_Antigua 🏛️
Este proyecto consiste en un agente inteligente experto en Historia Antigua (Egipto, Mesopotamia, Grecia y Roma) que utiliza una arquitectura **RAG (Retrieval-Augmented Generation)** para responder preguntas basadas exclusivamente en documentos especializados, garantizando veracidad y evitando alucinaciones.

## 📂 Estructura del Repositorio
```
/
├── component/                  # Contiene el PDF original de Historia Antigua
│
├── archivo_chroma/             # Base de datos vectorial persistida con los embeddings
│
├── notebook                    # Archivo .ipynb con el código de carga, grafo y agente
│
└── README.md                   # Documentación principal del repositorio
```
## 💡Dominio Elegido
Se ha seleccionado el dominio de la **Historia Antigua**, centrándose en las grandes civilizaciones clásicas. El objetivo es ofrecer un asistente que no solo responda datos fríos, sino que actúe como un divulgador capaz de conectar la mitología, la arquitectura y la cultura de estas sociedades de forma amena y precisa a través de la lectura de fuentes documentales.

## ⚙️ Instalación y ejecución 
### 1. Clonar / descargar el proyecto
Descargue todos los archivos del repositorio. Asegúrese de que la carpeta archivo_chroma esté en la misma ruta que el notebook.

### 2. Instalar dependencias
Para que el proyecto funcione, se deben instalar las siguientes librerías en el entorno de ejecución (Google Colab):
```
!pip install -U -q google-generativeai langchain-google-genai langchain langchain-community langchain-text-splitters langgraph chromadb pypdf
```

### 3. Configurar la API Key de Gemini
El proyecto utiliza **Google Gemini** como motor de inteligencia artificial. En Google Colab, se debe añadir la API Key en el panel de "Secrets" (icono de llave 🔑) con el nombre *GEMINI_API_KEY*. El código la recupera así:

```
import os
os.environ["GEMINI_API_KEY"] = userdata.get('GEMINI_API_KEY')
```

Para obtener su api: https://aistudio.google.com/app/apikey

## 🧠 Justificaión del System Prompt
El comportamiento del agente está regido por un *SystemMessage* diseñado bajo los siguientes pilares:

### 1. Rol y personalidad definido
Se establece que el agente es un **"Historiador experto, entusiasta y amable"**. Esto humaniza la IA, alejándola de respuestas robóticas y convirtiéndola en un tutor que invita a la curiosidad.

### 2. Prioridad al contexto RAG
Se instruye explícitamente al modelo para usar la herramienta de consulta vinculada a los documentos PDF. Esto asegura que el conocimiento del agente esté "anclado" a la fuente proporcionada.

### 3. Transparencia sobre limitaciones
Para evitar inventar datos (alucinaciones), se incluye una frase de seguridad: "Ese dato no consta en mis registros actuales...". Esto le da integridad al sistema, admitiendo cuándo un tema queda fuera de su alcance documental.

### 4. Referencia al historial
El prompt obliga al agente a recordar el contexto (ej: preguntas de seguimiento). Gracias a la implementación con *LangGraph* y *operator.add*, el agente entiende que si preguntas "¿y su escritura?" te refieres a la civilización de la que hablabais justo antes.

### 5. Adaptabilidad al usuario
El tono es **académico pero cercano y divulgativo**. El agente tiene la orden de recordar el nombre o los gustos del usuario si este se presenta, creando una experiencia personalizada.

### 6. Continuidad de la conversación
El agente está programado para no cerrar la charla de forma abrupta, sino para invitar al usuario a seguir explorando preguntando siempre: "¿necesitas saber algo más?".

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