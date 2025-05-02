# 🧪 ¡A Probar el Código!

Aquí te mostramos cómo podrías abordar la creación y ejecución de pruebas para asegurar la calidad de tu API:

1.  **Instalar Librerías de Prueba:**
    ```bash
    cd API/                        # Navegar al directorio de la API
    source venv/bin/activate      # Activar el entorno virtual
    pip install pytest httpx  # Instala pytest para ejecutar pruebas y httpx como dependencia de FastAPI TestClient
    ```
    *(Asegúrate de que el entorno virtual esté activo para instalar estas librerías dentro de él. 📦)*

2.  **Crear un Archivo de Pruebas (Ejemplo: `API/test_app.py`):**
    ```python
    from fastapi.testclient import TestClient
    from .app import app  # Importa la instancia de la aplicación

    client = TestClient(app)

    def test_get_familia():
        response = client.get("/familia")
        assert response.status_code == 200
        assert response.json() == ["Amin", "Marce", "Miranda"]

    def test_get_superheroes_dc():
        response = client.get("/superheroesDC")
        assert response.status_code == 200
        assert "Superman" in response.json()

    def test_get_superheroes_marvel():
        response = client.get("/superheroesMarvel")
        assert response.status_code == 200
        assert response.json() == ["Spiderman", "Iron man", "Hulk", "Wolverine", "Ghost rider", "Namor", "Black Panther", "Daredevil"]

    def test_get_cursos_platzi():
        response = client.get("/cursosPlatzi")
        assert response.status_code == 200
        assert response.json() == ["Docker", "Bash", "Linux", "Inglés", "Python", "Javascript", "Azure", "DevOps"]
    ```

3.  **Ejecutar las Pruebas:**
    Navega al directorio raíz del proyecto y ejecuta:
    ```bash
    pytest API/
    ```
    *(Pytest buscará y ejecutará automáticamente los archivos de prueba (`test_*.py` o `*_test.py`) dentro del directorio `API`. ✅)*