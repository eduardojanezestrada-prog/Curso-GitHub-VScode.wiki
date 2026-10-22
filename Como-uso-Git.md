###  🤔 Como uso Git
Esta es una pequeña wiki sobre como trabajo con git, algunos comandos, como lo instalé y demás.
***
###  😎 Instalación

👉 Primero que todo instalamos **Git** desde su [página oficial](https://git-scm.com/install/windows).  
👉 Nosotros hemos descargado la última versión, así lo tenemos lo más actualizado posible. En este caso la _2.56_.  
👉 Después, elegimos la carpeta donde se va a instalar así como el editor principal, en mi caso _Visual Studio Code_. El resto de opciones las podemos dejar por defecto.  
***
###  🧐 Configuración
Usamos los siguientes comandos _gitconfig_:
> **--global user.name** para definir nuestro nombre.  
> **--global user.email** para introducir nuestro correo.  
> **--global code.editor** para determinar nuestro editor de texto. En este caso introducimos _"code --wait"_ para que nuestro editor se quede
esperando hasta que nosotros cerremos el editor de texto.  
***
### 💻 Comandos usados

| Comando | Descripción |
| --- | --- |
| `git init` | Inicializa un nuevo repositorio Git en el directorio actual. |
| `git clone <url>` | Descarga y clona un repositorio remoto en tu equipo local. |
| `git status` | Muestra el estado del directorio de trabajo y del área de preparación (*staging*). |
| `git add <archivo>` | Añade los cambios de uno o varios archivos al área de preparación (*staging*). |
| `git commit -m "mensaje"` | Guarda los cambios preparados en el historial con un mensaje descriptivo. |
| `git branch` | Permite listar, crear o eliminar ramas dentro del repositorio. |
| `git checkout <rama>` | Cambia a la rama especificada o restaura archivos del directorio de trabajo. |
| `git pull` | Descarga e integra los cambios del repositorio remoto en la rama local activa. |
| `git push` | Envía las confirmaciones (*commits*) de tu rama local al repositorio remoto. |
| `git merge <rama>` | Fusiona el historial de la rama especificada con la rama en la que te encuentras actualmente. |
***
### 👷‍♂️ Ejemplo de flujo de trabajo

1. **Clonar proyecto:** `git clone <url>`
2. **Crear rama de trabajo:** `git checkout -b mi-rama`
3. **Guardar cambios:**
   ```bash
   git add .
   git commit -m "Descripción de los cambios"
   ```
4. **Enviar cambios:** `git push origin mi-rama`
***
### 😵‍💫 Problemas
Al principio es fácil encontrar bastantes problemas. Desde una simple inicialización hasta un _push_ que no se sube o guardar la carpeta del _pull_ dentro de otra carpeta con el mismo nombre.