# 🚀 ¡A Ejecutar la API!

Una vez configurado el entorno virtual y las dependencias, ¡es hora de poner en marcha la API!

1.  **Navegar al Directorio de la API (Si no estás allí):**
    ```bash
    cd API/
    ```

2.  **Activar el Entorno Virtual:**
    ```bash
    source venv/bin/activate
    ```

3.  **Ejecutar la API con Uvicorn:**
    ```bash
    uvicorn app:app --reload
    ```
    *(Esto iniciará el servidor Uvicorn, ¡y verás la API en funcionamiento! El flag `--reload` permite que el servidor se reinicie automáticamente al detectar cambios en el código, muy útil durante el desarrollo. 🔄)*

4.  **Acceder a los Endpoints de la API:**
    Con la aplicación en ejecución, puedes interactuar con los siguientes endpoints a través de tu navegador o herramientas como `curl`:
    * `/familia`: 👨‍👩‍👧‍👦 Retorna una lista de nombres de familia.
    * `/superheroesDC`: 🦸‍♂️ Retorna una lista de superhéroes de DC Comics.
    * `/superheroesMarvel`: 🕷️ Retorna una lista de superhéroes de Marvel Comics.
    * `/cursosPlatzi`: 📚 Retorna una lista de cursos de Platzi.

    *(Por ejemplo, para ver la lista de familia, abre tu navegador en: `http://127.0.0.1:8000/familia`)*

5.  **Detener la API:**
    En la terminal donde Uvicorn está corriendo, presiona `Ctrl + C`.

6.  **Desactivar el Entorno Virtual (Opcional):**
    ```bash
    deactivate
    ```