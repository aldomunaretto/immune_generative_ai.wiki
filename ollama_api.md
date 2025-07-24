# Tutorial: Consumo de LLMs usando Ollama API

> Basado en la documentación oficial de [Ollama API](https://ollama.readthedocs.io/en/api/)

---

## Índice

1. [Introducción](#introducción)
2. [Requisitos previos](#requisitos-previos)
3. [¿Cómo funciona la API de Ollama?](#cómo-funciona-la-api-de-ollama)
4. [Consultar los modelos disponibles](#consultar-los-modelos-disponibles)
5. [Generar texto con un modelo](#generar-texto-con-un-modelo)
6. [Chatear (conversación multi-turno)](#chatear-conversación-multi-turno)
7. [Eliminar modelos](#eliminar-modelos)
8. [Ejemplo de uso en Python](#ejemplo-de-uso-en-python)
9. [Recursos adicionales](#recursos-adicionales)

---

## Introducción

Ollama proporciona una API HTTP local muy sencilla para consumir modelos LLM (como Llama, Mistral, etc.) desde cualquier lenguaje de programación o desde la terminal, permitiendo generar texto, mantener conversaciones, listar y eliminar modelos, y más.

---

## Requisitos previos

- Tener **Ollama** instalado y en ejecución en tu equipo.
- Disponer de al menos un modelo descargado en Ollama (ejemplo: `llama3`, `mistral`, etc.).
- Saber cómo realizar peticiones HTTP (usando `curl`, Postman, Python, etc.).

Por defecto, la API está disponible en:  
```
http://localhost:11434
```

---

## ¿Cómo funciona la API de Ollama?

Ollama expone distintos endpoints (rutas) para interactuar con los modelos.  
Las principales acciones son:

- Listar modelos (`GET /api/tags`)
- Generar texto (`POST /api/generate`)
- Mantener conversaciones multi-turno (`POST /api/chat`)
- Eliminar modelos (`DELETE /api/delete`)
- Descargar nuevos modelos (`POST /api/pull`)

---

## Consultar los modelos disponibles

Para listar los modelos descargados en tu Ollama:

```bash
curl http://localhost:11434/api/tags
```

La respuesta será un JSON con los modelos instalados, por ejemplo:
```json
{
  "models": [
    {
      "name": "llama3",
      "modified_at": "2024-07-24T14:25:06.782Z",
      "size": 14368218312
    }
  ]
}
```

---

## Generar texto con un modelo

El endpoint principal es `/api/generate`.  
Puedes enviar un prompt y obtener una respuesta generada por el modelo.

**Ejemplo usando `curl`:**

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3",
  "prompt": "¿Quién fue Ada Lovelace?",
  "stream": false
}'
```

- `"model"`: nombre del modelo que tienes descargado.
- `"prompt"`: el texto o pregunta para el modelo.
- `"stream"`: si es `true`, las respuestas se envían como flujo (streaming); si es `false`, la respuesta llega toda junta.

**Respuesta esperada:**

```json
{
  "model": "llama3",
  "created_at": "...",
  "response": "Ada Lovelace fue una matemática y escritora británica considerada la primera programadora de computadoras...",
  "done": true,
  ...
}
```

---

## Chatear (conversación multi-turno)

Para mantener una conversación donde el modelo recuerde el contexto, usa `/api/chat`  
Debes enviar una lista de mensajes (role: user, assistant, system).

**Ejemplo de payload:**

```json
{
  "model": "llama3",
  "messages": [
    { "role": "system", "content": "Eres un asistente experto en historia de la tecnología." },
    { "role": "user", "content": "¿Quién fue Ada Lovelace?" },
    { "role": "assistant", "content": "Ada Lovelace fue una pionera de la computación..." },
    { "role": "user", "content": "¿Y qué hizo Charles Babbage?" }
  ],
  "stream": false
}
```

**Ejemplo usando `curl`:**

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "llama3",
  "messages": [
    { "role": "system", "content": "Eres un asistente experto en historia de la tecnología." },
    { "role": "user", "content": "¿Quién fue Ada Lovelace?" },
    { "role": "assistant", "content": "Ada Lovelace fue una pionera de la computación..." },
    { "role": "user", "content": "¿Y qué hizo Charles Babbage?" }
  ],
  "stream": false
}'
```

---

## Eliminar modelos

Para borrar un modelo descargado:

```bash
curl -X DELETE http://localhost:11434/api/delete -d '{
  "name": "llama3"
}'
```

---

## Ejemplo de uso en Python

Puedes consumir la API de Ollama fácilmente usando `requests` en Python:

```python
import requests

url = "http://localhost:11434/api/generate"
payload = {
    "model": "llama3",
    "prompt": "Resume la historia de Alan Turing en una frase.",
    "stream": False
}

response = requests.post(url, json=payload)
print(response.json()["response"])
```

**Para una conversación (multi-turno):**

```python
import requests

url = "http://localhost:11434/api/chat"
payload = {
    "model": "llama3",
    "messages": [
        {"role": "system", "content": "Eres un asistente educativo."},
        {"role": "user", "content": "Explícame la máquina de Turing."}
    ],
    "stream": False
}

response = requests.post(url, json=payload)
print(response.json()["message"]["content"])
```

---

## Recursos adicionales

- [Documentación oficial de la API de Ollama](https://ollama.readthedocs.io/en/api/)
- [Repositorio de Ollama en GitHub](https://github.com/jmorganca/ollama)
- [Comunidad y soporte](https://ollama.com/community)

---

¡Listo! Ahora puedes consumir LLMs en local usando Ollama y su API HTTP desde cualquier lenguaje o entorno 🚀
