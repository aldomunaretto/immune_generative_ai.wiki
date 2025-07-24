# Tutorial: Consumo de LLMs con Ollama usando el SDK de Python

> Basado en la documentación oficial de [ollama/ollama-python](https://github.com/ollama/ollama-python)

---

## Índice

1. [Introducción](#introducción)
2. [Requisitos previos](#requisitos-previos)
3. [Instalación del SDK](#instalación-del-sdk)
4. [Primeros pasos: Generar texto](#primeros-pasos-generar-texto)
5. [Chat (conversación multi-turno)](#chat-conversación-multi-turno)
6. [Listar modelos disponibles](#listar-modelos-disponibles)
7. [Descargar (pull) modelos](#descargar-pull-modelos)
8. [Eliminar modelos](#eliminar-modelos)
9. [Opciones avanzadas y personalización](#opciones-avanzadas-y-personalización)
10. [Recursos adicionales](#recursos-adicionales)

---

## Introducción

El SDK de Python para Ollama facilita la interacción con los modelos LLM gestionados localmente por Ollama, permitiendo generar texto, realizar chats, listar, descargar y eliminar modelos de forma muy sencilla y pythonic.

---

## Requisitos previos

- Tener **Ollama** instalado y ejecutándose localmente.
- Tener **Python 3.8 o superior** instalado.
- Tener al menos un modelo descargado en Ollama (ej: `llama3`, `mistral`, etc.).

---

## Instalación del SDK

Instala el SDK oficial ejecutando:

```bash
pip install ollama
```

---

## Primeros pasos: Generar texto

Puedes generar texto con cualquier modelo descargado.  
Ejemplo básico con el modelo `llama3`:

```python
import ollama

respuesta = ollama.generate(
    model='llama3',
    prompt='¿Quién fue Ada Lovelace?'
)
print(respuesta['response'])
```

- El método `generate` devuelve un diccionario con la respuesta y metadatos.
- Cambia el nombre del modelo según los que tengas instalados (`ollama.list()` para verlos).

---

## Chat (conversación multi-turno)

Para mantener el contexto en una conversación, utiliza el método `chat`, pasando una lista de mensajes con roles (`system`, `user`, `assistant`):

```python
import ollama

mensajes = [
    {"role": "system", "content": "Eres un experto en historia de la computación."},
    {"role": "user", "content": "¿Quién fue Ada Lovelace?"},
    {"role": "assistant", "content": "Ada Lovelace fue una pionera de la computación..."},
    {"role": "user", "content": "¿Y qué hizo Charles Babbage?"}
]

respuesta = ollama.chat(
    model='llama3',
    messages=mensajes
)
print(respuesta['message']['content'])
```

---

## Listar modelos disponibles

Para obtener los modelos que tienes descargados localmente:

```python
import ollama

modelos = ollama.list()
for modelo in modelos['models']:
    print(modelo['name'])
```

---

## Descargar (pull) modelos

Para descargar un modelo nuevo desde el repositorio oficial de Ollama:

```python
import ollama

ollama.pull('llama3')  # Descarga el modelo 'llama3'
ollama.pull('mistral') # Otro ejemplo
```

---

## Eliminar modelos

Para eliminar un modelo descargado localmente:

```python
import ollama

ollama.delete('llama3')
```

---

## Opciones avanzadas y personalización

Puedes personalizar las peticiones usando argumentos adicionales en `generate` y `chat`, como temperatura, máximo de tokens, etc.

**Ejemplo:**

```python
respuesta = ollama.generate(
    model='llama3',
    prompt='Dame un resumen sobre Alan Turing.',
    options={
        'temperature': 0.2,
        'top_p': 0.9
    }
)
print(respuesta['response'])
```

**Para streaming de tokens:**

```python
for chunk in ollama.generate(
    model='llama3',
    prompt='Explica la teoría de la computabilidad.',
    stream=True
):
    print(chunk['response'], end='', flush=True)
```

---

## Recursos adicionales

- [Repositorio oficial y documentación de ollama-python](https://github.com/ollama/ollama-python)
- [API HTTP de Ollama](https://ollama.readthedocs.io/en/api/)
- [Comunidad y soporte](https://ollama.com/community)

---

¡Listo! Ahora puedes interactuar fácilmente con modelos LLM usando Python y Ollama 🚀
