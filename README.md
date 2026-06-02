

## 🚀 Guía de Instalación Paso a Paso

Sigue estas instrucciones para descargar y levantar el proyecto completo en tu entorno local.

### Paso 1: Clonar el Repositorio
Abre tu terminal y clona el proyecto de GitHub, luego ingresa a la carpeta del proyecto:
```bash
git clone <URL_DEL_REPOSITORIO>
cd proy_taller_final
```

---

### Paso 2: Configuración de la Base de Datos (PostgreSQL)
1. Abre tu herramienta gestora de base de datos (por ejemplo, **pgAdmin** o la consola `psql`).
2. Conéctate a tu servidor local de PostgreSQL.
3. Crea una nueva base de datos llamada exactamente: **`icpc_uagrm`**.

---

### Paso 3: Configurar y Levantar el Backend (Django)

1. Ingresa a la carpeta del backend:
   ```bash
   cd backend
   ```

2. Crea un entorno virtual para aislar las dependencias:
   ```bash
   python -m venv venv
   ```

3. Activa el entorno virtual:
   * **En Windows (Command Prompt / CMD)**:
     ```cmd
     venv\Scripts\activate
     ```
   * **En Windows (PowerShell)**:
     ```powershell
     .\venv\Scripts\activate
     ```
   * **En Linux / macOS**:
     ```bash
     source venv/bin/activate
     ```

4. Instala todas las dependencias requeridas del archivo `requirements.txt`:
   ```bash
   pip install -r requirements.txt
   ```

5. Configura el archivo de variables de entorno `.env`:
   Verifica que exista un archivo llamado **`.env`** en la raíz de la carpeta `backend` (al lado de `manage.py`). Si no existe, créalo y añade el siguiente contenido (asegúrate de que `DB_PASSWORD` coincida con la contraseña de tu PostgreSQL en pgAdmin):
   ```env
   SECRET_KEY=django-insecure-uagrm-icpc-platform-dev-key-2024
   DEBUG=True
   ALLOWED_HOSTS=localhost,127.0.0.1
   
   # Base de Datos PostgreSQL
   DB_NAME=icpc_uagrm
   DB_USER=postgres
   DB_PASSWORD=*******
   DB_HOST=localhost
   DB_PORT=5432
   
   # CORS
   CORS_ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:5173
   ```

6. Ejecuta las migraciones de Django para estructurar las tablas en tu PostgreSQL:
   ```bash
   python manage.py migrate
   ```

7. **Cargar Datos Iniciales y de Demostración** (Comandos personalizados):
   * **Paso A**: Crea los roles de usuario por defecto (`admin`, `coach`, `student`) y el superusuario administrador inicial:
     ```bash
     python manage.py setup_initial_data
     ```
     *(Este comando creará la cuenta administradora: **Usuario:** `admin` | **Contraseña:** `admin123`)*.
     
   * **Paso B**: Pobla la base de datos con problemas de prueba oficiales, casos de evaluación del juez, equipos, competencias y planes de entrenamiento listos para testear:
     ```bash
     python manage.py setup_demo_data
     ```

8. Inicia el servidor de desarrollo del backend:
   ```bash
   python manage.py runserver 8000
   ```
   *(El backend estará disponible escuchando en: `http://localhost:8000/`)*.

---

### Paso 4: Configurar y Levantar el Frontend (React + Vite)

1. Abre una **nueva terminal** (mantén el servidor del backend corriendo en la anterior) y navega a la carpeta del frontend:
   ```bash
   cd frontend
   ```

2. Instala todos los paquetes de Node.js y dependencias del proyecto:
   ```bash
   npm install
   ```

3. Inicia el servidor de desarrollo de Vite:
   ```bash
   npm run dev
   ```
   *(El frontend se compilará y se levantará en: `http://localhost:5173/`)*.

---

## 👥 Credenciales de Prueba Creadas

Una vez que completes los comandos de población de datos (`setup_initial_data` y `setup_demo_data`), podrás ingresar de inmediato a la plataforma web con cualquiera de los siguientes roles:

| Usuario | Contraseña | Rol en la plataforma | Permisos clave |
|---------|-----------|----------------------|----------------|
| `admin` | `admin123` | **Administrador** | Acceso total al panel de control, problemas, competencias, usuarios y estadísticas globales. |
| `entrenador1` | `12345678A@` | **Coach / Entrenador** | Creación y gestión de equipos y competencias/torneos. |
| `estudiante1` | `Test1234!` | **Estudiante / Competidor** | Visualización de equipos, competencias inscritas, resolución de problemas y envío de códigos al juez. |

---

## 💻 Desarrollo y Compilación de Producción

Si deseas validar o compilar el frontend para producción, puedes usar los siguientes comandos dentro de la carpeta `frontend`:

* **Verificar Tipado y Sintaxis**: `npm run build` (valida la compilación estricta de TypeScript y genera el empaquetado optimizado en la carpeta `dist/`).
* **Ejecutar Pruebas**: Puedes ejecutar las pruebas del backend usando `pytest` desde la raíz del backend con el entorno virtual activo.
