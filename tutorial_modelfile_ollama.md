# Tutorial: Creación de Modelfiles y Modelos Personalizados con Ollama

> Basado en la documentación oficial de [Ollama](https://ollama.readthedocs.io/en/modelfile/)

---

## Índice

1. [¿Qué es un Modelfile en Ollama?](#qué-es-un-modelfile-en-ollama)
2. [Estructura básica de un Modelfile](#estructura-básica-de-un-modelfile)
3. [Comandos y opciones comunes](#comandos-y-opciones-comunes)
4. [Ejemplo de Modelfile sencillo](#ejemplo-de-modelfile-sencillo)
5. [Construcción de un modelo personalizado](#construcción-de-un-modelo-personalizado)
6. [Uso de tu modelo en Ollama](#uso-de-tu-modelo-en-ollama)
7. [Consejos y buenas prácticas](#consejos-y-buenas-prácticas)
8. [Recursos adicionales](#recursos-adicionales)

---

## ¿Qué es un Modelfile en Ollama?

Un **Modelfile** en Ollama es un archivo de texto que define cómo construir un modelo de lenguaje personalizado, partiendo de modelos base y modificando su comportamiento.  
Es similar a un `Dockerfile`, pero para modelos de IA: describe los pasos para personalizar, adaptar y ajustar modelos.

---

## Estructura básica de un Modelfile

Un Modelfile consiste en líneas de instrucciones. Las más habituales son:

- Declaración del modelo base (`FROM`)
- Definición del prompt del sistema (`SYSTEM`)
- Parámetros de funcionamiento (`PARAMETER`)
- Inclusión de adaptadores (`ADAPTER`)
- Otros comandos opcionales

**Ejemplo básico:**
```dockerfile
FROM llama3
SYSTEM "Eres un asistente que responde en español de forma educada."
```

---

## Comandos y opciones comunes

### `FROM`
Define el modelo base sobre el cual se construye el nuevo modelo.

```dockerfile
FROM llama3
```

### `SYSTEM`
Establece el mensaje de sistema (prompt) que condiciona las respuestas del modelo.

```dockerfile
SYSTEM "Responde siempre en español y sé muy conciso."
```

### `PARAMETER`
Ajusta parámetros del modelo como temperatura, top-p, etc.

```dockerfile
PARAMETER temperature 0.7
PARAMETER top_p 0.8
```

### `ADAPTER`
Carga pesos adicionales (por ejemplo, adaptadores LoRA).

```dockerfile
ADAPTER ./mi-adapter
```

### `LICENSE`
Incluye información de licencia personalizada.

```dockerfile
LICENSE "./LICENSE"
```

### `TEMPLATE`
Personaliza la estructura de los mensajes de prompt.

```dockerfile
TEMPLATE "{system}\nUsuario: {prompt}\nAsistente:"
```

---

## Ejemplo de Modelfile sencillo

Supón que quieres un modelo basado en Llama 3, que siempre responda en español y de forma amable:

```dockerfile
FROM llama3
SYSTEM "Eres un asistente IA especializado en responder en español, de manera clara, amigable y profesional."
PARAMETER temperature 0.2
```

Guarda esto como `Modelfile` en un directorio.

---

## Construcción de un modelo personalizado

Para construir tu modelo a partir del Modelfile:

1. Abre una terminal y navega al directorio donde está tu `Modelfile`:
   ```bash
   cd /ruta/al/directorio
   ```

2. Ejecuta el comando de construcción de Ollama (sustituye `mi-modelo` por el nombre que desees):
   ```bash
   ollama create mi-modelo -f Modelfile
   ```

   Esto descargará el modelo base (si es necesario), aplicará las instrucciones y generará tu modelo personalizado.

---

## Uso de tu modelo en Ollama

Una vez creado, puedes usar tu modelo igual que cualquier otro en Ollama:

- Para chatear en la terminal:
  ```bash
  ollama run mi-modelo
  ```

- Para utilizarlo desde una API o integración:
  Usa el nombre de tu modelo (`mi-modelo`) en las llamadas a la API de Ollama.

---

## Consejos y buenas prácticas

- **Haz pequeños cambios y prueba**: Así entenderás el efecto de cada instrucción.
- **Versiona tus Modelfiles**: Guarda los experimentos que funcionen bien.
- **Lee la documentación del modelo base**: Algunos modelos admiten parámetros o comandos adicionales.
- **Aprovecha los adaptadores (adapters)**: Permiten especializar modelos fácilmente.
- **Personaliza el prompt de sistema para tu caso de uso.**

---

## Recursos adicionales

- [Documentación oficial de Modelfile en Ollama](https://ollama.readthedocs.io/en/modelfile/)
- [Modelos disponibles en Ollama](https://ollama.com/library)
- [Repositorio de Ollama en GitHub](https://github.com/jmorganca/ollama)

---

## Ejemplo práctico completo

Supón que quieres un modelo llamado `asistente-es` que responda siempre en español y sea cortés:

**Crea un archivo llamado `Modelfile`:**
```dockerfile
FROM llama3
SYSTEM "Eres un asistente conversacional que responde exclusivamente en español, siempre con cortesía y claridad."
PARAMETER temperature 0.3
```

**En la terminal:**
```bash
ollama create asistente-es -f Modelfile
```

**Para probarlo:**
```bash
ollama run asistente-es
```

---

¡Listo! Ahora puedes crear tus propios modelos personalizados en Ollama usando Modelfiles 🚀
