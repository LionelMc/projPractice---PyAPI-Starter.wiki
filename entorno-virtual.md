# ⚙️ Configuración del Entorno Virtual

Para asegurar un entorno de desarrollo limpio y sin conflictos:

1.  **Navegar al Directorio de la API:**
    ```bash
    cd API/
    ```

2.  **Crear un Entorno Virtual (Si aún no existe):**
    ```bash
    python3 -m venv venv
    ```

3.  **Activar el Entorno Virtual:**
    ```bash
    source venv/bin/activate
    ```
    *(Observa el `(venv)` al inicio de tu terminal, ¡eso indica que está activo!)*

4.  **Instalar las Dependencias:**
    ```bash
    pip install -r requirements.txt
    ```
    *(Este paso descarga e instala todas las librerías necesarias listadas en el archivo `requirements.txt`)*

5.  **Desactivar el Entorno Virtual (Cuando termines):**
    ```bash
    deactivate
    ```
    *(Tu terminal volverá a su estado normal)*