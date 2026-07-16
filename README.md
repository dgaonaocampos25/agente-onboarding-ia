🤖 Agente de Onboarding con IA (Arquitectura RAG)

¡Bienvenido a mi proyecto! Este repositorio contiene el código de un Agente de Inteligencia Artificial diseñado para ayudar a los nuevos empleados a resolver sus dudas leyendo automáticamente un documento PDF (como un Manual de Onboarding).

📖 ¿Qué hace este proyecto?

Este proyecto implementa un sistema de Generación Aumentada por Recuperación (RAG). En lugar de depender de lo que la IA "recuerda" de su entrenamiento general, el agente lee un documento PDF específico y utiliza el modelo Google Gemini para responder preguntas del usuario basándose únicamente en ese documento. Esto evita que la IA invente información (alucinaciones).

🛠️ Tecnologías Utilizadas

Lenguaje: Python

Entorno: Google Colab / Jupyter Notebook

Orquestador: LangChain

Base de Datos Vectorial: ChromaDB

Embeddings: HuggingFace (sentence-transformers)

Modelo de Lenguaje (LLM): Google Gemini (gemini-3.5-flash)

⚙️ ¿Cómo funciona? (El flujo de trabajo)

Extracción y División: Lee el documento PDF y divide el texto en fragmentos más pequeños (chunks).

Vectorización: Convierte esos fragmentos de texto en representaciones matemáticas (embeddings) y los guarda en una base de datos vectorial.

Búsqueda: Cuando el usuario hace una pregunta, el sistema busca los fragmentos del documento original que más se parecen a la pregunta.

Respuesta: Le pasa esos fragmentos relevantes a Gemini junto con la pregunta, ordenándole que redacte una respuesta amigable usando solo esa información.

🚀 Cómo usar o probar este proyecto

Si quieres ejecutar este código por ti mismo:

Abre el archivo .ipynb en Google Colab.

Obtén una API Key gratuita en Google AI Studio.

Sube un archivo PDF llamado [manual_onboarding.pdf](https://github.com/user-attachments/files/30096897/manual_onboarding.pdf) a la raíz de tu entorno de Colab (o cambia el nombre en el código para que coincida con el tuyo).

Ejecuta las celdas en orden. Cuando te lo pida, ingresa tu API Key.

¡Ve al final del cuaderno y comienza a chatear con el agente!

📸 Demostración en Acción

Aquí puedes ver cómo el agente responde a las preguntas del usuario basándose exclusivamente en el documento proporcionado:

* Captura de la pantalla principal al ejecutar el agente:
  <img width="1351" height="719" alt="{70658BFF-B5D6-4BA5-A24F-514E3CADD95D}" src="https://github.com/user-attachments/assets/83e5b155-4ef4-4cc5-8184-6b7de1cc9485" />



Ej. Pregunta sobre vacaciones)


(Espacio para tu captura de pantalla 2 - Ej. Cuando el agente no sabe algo porque no está en el PDF)



