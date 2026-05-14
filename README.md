Aquí tienes el contenido formateado en Markdown:

```markdown
# README - Mini aplicación Flask con MySQL usando XAMPP y phpMyAdmin

## 1. Objetivo

Este proyecto es una mini aplicación web creada con Flask.

La aplicación permite:

- Mostrar una página web.
- Conectarse a una base de datos MySQL.
- Consultar usuarios.
- Crear usuarios.
- Devolver respuestas JSON.

Tecnologías utilizadas:

- Python
- Flask
- PyMySQL
- XAMPP
- phpMyAdmin
- HTML
- Jinja

---

## 2. Programas necesarios

Antes de empezar se debe instalar:

### Python

Descargar desde: [https://www.python.org/downloads/](https://www.python.org/downloads/)

**IMPORTANTE:**  
Durante la instalación marcar:

```text
Add Python to PATH
```

Para comprobar que funciona:  
Abrir PowerShell y escribir:

```bash
python --version
```

### XAMPP

Descargar desde: [https://www.apachefriends.org/](https://www.apachefriends.org/)

Durante la instalación dejar activado:

- Apache
- MySQL
- phpMyAdmin

---

## 3. Crear la carpeta del proyecto

Crear una carpeta llamada:

```text
flask_manual
```

La estructura final será:

```text
flask_manual/
│
├── app.py
│
├── venv/
│
└── templates/
    ├── base.html
    ├── home.html
    └── footer.html
```

---

## 4. Abrir el proyecto en VS Code

1. Abrir Visual Studio Code.
2. Ir a: `File -> Open Folder`
3. Seleccionar la carpeta: `flask_manual`

---

## 5. Crear entorno virtual

Abrir la terminal de VS Code: `Terminal -> New Terminal`

Escribir:

```bash
python -m venv venv
```

---

## 6. Activar entorno virtual

En Windows PowerShell:

```powershell
.\venv\Scripts\Activate
```

Si funciona aparecerá `(venv)`.  
Ejemplo:

```text
(venv) PS E:\lenguaje de marcas\flask_manual>
```

---

## 7. Instalar Flask y PyMySQL

Con el entorno virtual activado ejecutar:

```bash
pip install flask pymysql
```

Para comprobar que se instalaron correctamente:

```bash
pip list
```

Deben aparecer:

```text
Flask
PyMySQL
```

---

## 8. Configurar VS Code correctamente

Si aparecen errores como:

```text
ModuleNotFoundError: No module named 'flask'
```

O líneas rojas debajo de:

```python
from flask import Flask
import pymysql
```

Hay que seleccionar el intérprete correcto.

### Pasos

Pulsar `Ctrl + Shift + P`, buscar `Python: Select Interpreter` y seleccionar `venv\Scripts\python.exe`.

---

## 9. Iniciar MySQL en XAMPP

1. Abrir XAMPP.
2. Pulsar **Start** en `MySQL`.  
   Cuando esté iniciado aparecerá en verde.

---

## 10. Abrir phpMyAdmin

Abrir el navegador y entrar en: [http://localhost/phpmyadmin](http://localhost/phpmyadmin)

---

## 11. Crear la base de datos

En phpMyAdmin:

1. Ir a la pestaña **SQL**.
2. Ejecutar:

```sql
CREATE DATABASE testddbb;
```

Después ejecutar:

```sql
USE testddbb;
```

---

## 12. Crear la tabla usuario

Ejecutar este SQL:

```sql
CREATE TABLE usuario (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL
);
```

---

## 13. Insertar datos de prueba

Ejecutar:

```sql
INSERT INTO usuario (nombre, email) VALUES
('Ana', 'ana@example.com'),
('Pepe', 'pepe@example.com');
```

Para comprobar los datos:

```sql
SELECT * FROM usuario;
```

Resultado esperado:

```text
1 | Ana  | ana@example.com
2 | Pepe | pepe@example.com
```

---

## 14. Código de app.py

Crear el archivo `app.py` y pegar:

```python
from flask import Flask, jsonify, redirect, render_template, request, url_for
import pymysql

# Crear aplicación Flask
app = Flask(__name__)

# Conexión con MySQL
def get_connection():
    connection = pymysql.connect(
        host="127.0.0.1",
        user="root",
        password="",
        database="testddbb",
        cursorclass=pymysql.cursors.DictCursor
    )
    return connection

# Página principal
@app.route("/")
def home():
    return render_template("home.html")

# Comprobar conexión con la base de datos
@app.route("/db")
def db_status():
    try:
        connection = get_connection()
        connection.close()

        return jsonify({
            "ok": True,
            "mensaje": "Conexión correcta con la base de datos"
        })

    except Exception as error:
        return jsonify({
            "ok": False,
            "error": str(error)
        }), 500

# Ver todos los usuarios
@app.route("/usuarios")
def list_users():
    try:
        connection = get_connection()
        cursor = connection.cursor()

        cursor.execute("SELECT * FROM usuario ORDER BY id")

        usuarios = cursor.fetchall()

        cursor.close()
        connection.close()

        return jsonify(usuarios)

    except Exception as error:
        return jsonify({
            "ok": False,
            "error": str(error)
        }), 500

# Ver usuario por ID
@app.route("/usuarios/<int:user_id>")
def get_user(user_id):

    try:
        connection = get_connection()
        cursor = connection.cursor()

        cursor.execute(
            "SELECT * FROM usuario WHERE id = %s",
            (user_id,)
        )

        usuario = cursor.fetchone()

        cursor.close()
        connection.close()

        if usuario is None:
            return jsonify({
                "error": "Usuario no encontrado"
            }), 404

        return jsonify(usuario)

    except Exception as error:
        return jsonify({
            "ok": False,
            "error": str(error)
        }), 500

# Crear usuario
@app.route("/usuarios", methods=["POST"])
def create_user():

    nombre = request.form.get("nombre")
    email = request.form.get("email")

    if not nombre or not email:
        return jsonify({
            "error": "Faltan nombre o email"
        }), 400

    try:
        connection = get_connection()
        cursor = connection.cursor()

        cursor.execute(
            "INSERT INTO usuario (nombre, email) VALUES (%s, %s)",
            (nombre, email)
        )

        connection.commit()

        new_id = cursor.lastrowid

        cursor.close()
        connection.close()

        return redirect(url_for("get_user", user_id=new_id))

    except Exception as error:
        return jsonify({
            "ok": False,
            "error": str(error)
        }), 500

if __name__ == "__main__":
    app.run(debug=True)
```

---

## 15. Crear carpeta templates

Dentro del proyecto crear la carpeta `templates`.

---

## 16. Crear base.html

Archivo: `templates/base.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mini aplicación Flask</title>
</head>
<body>

    <header>
        <h1>Mini aplicación Flask</h1>
        <hr>
    </header>

    {% block content %}{% endblock %}

    {% include "footer.html" %}

</body>
</html>
```

---

## 17. Crear home.html

Archivo: `templates/home.html`

```html
{% extends "base.html" %}

{% block content %}

<section>
    <h2>Página principal</h2>

    <p>Bienvenido a la aplicación Flask.</p>

    <h3>Crear usuario</h3>

    <form action="/usuarios" method="post">

        <label>Nombre:</label>
        <input type="text" name="nombre">

        <br><br>

        <label>Email:</label>
        <input type="email" name="email">

        <br><br>

        <button type="submit">Crear usuario</button>

    </form>

</section>

{% endblock %}
```

---

## 18. Crear footer.html

Archivo: `templates/footer.html`

```html
<footer>
    <hr>
    <p>0376 - Implantació d'Aplicacions Web</p>
</footer>
```

---

## 19. Ejecutar la aplicación

Desde la terminal:

```bash
python app.py
```

Si todo funciona aparecerá:

```text
Running on http://127.0.0.1:5000
```

---

## 20. Probar las rutas

### Página principal

```text
http://127.0.0.1:5000/
```

### Comprobar conexión con MySQL

```text
http://127.0.0.1:5000/db
```

### Ver todos los usuarios

```text
http://127.0.0.1:5000/usuarios
```

### Ver un usuario concreto

```text
http://127.0.0.1:5000/usuarios/1
```

---

## 21. Problemas frecuentes

### Error: No module named 'flask'

**Causa:** Flask no está instalado.

**Solución:**

```bash
pip install flask pymysql
```

### Error: Can't connect to MySQL server

**Causa:** MySQL no está iniciado en XAMPP.

**Solución:** Abrir XAMPP y arrancar MySQL.

### Error: Unknown database 'testddbb'

**Causa:** La base de datos no existe.

**Solución:**

```sql
CREATE DATABASE testddbb;
```

### Error: Table 'usuario' doesn't exist

**Causa:** No se ha creado la tabla.

**Solución:** Ejecutar el `CREATE TABLE`.

### Error: TemplateNotFound

**Causa:** Los archivos HTML no están dentro de `templates`.  
La estructura correcta es:

```text
flask_manual/
│
├── app.py
│
└── templates/
    ├── base.html
    ├── home.html
    └── footer.html
```

---

## 22. Funcionamiento general de la aplicación

El funcionamiento es:

```text
Navegador -> Flask -> MySQL -> Flask -> Navegador
```

1. El navegador hace una petición.
2. Flask recibe la petición.
3. Python ejecuta una función.
4. Flask consulta MySQL.
5. Flask devuelve HTML o JSON.
6. El navegador muestra el resultado.

---

## 23. Autor

Proyecto educativo realizado con Flask, XAMPP y phpMyAdmin para aprender:

- Rutas HTTP
- JSON
- Plantillas HTML
- Formularios
- MySQL
- Conexión entre backend y base de datos
```
