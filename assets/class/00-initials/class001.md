### STEPS

- Instalar AWS CLI
- Corremos docker compose up -d --build
- En una terminal ejecutamos el entorno:

```txt
$env:AWS_ACCESS_KEY_ID="test"
$env:AWS_SECRET_ACCESS_KEY="test"
$env:AWS_DEFAULT_REGION="us-east-1"
```

- Luego cada comando de el CLI debe ser asi:

```
aws --endpoint-url http://localhost:4566 s3 mb s3://mi-primer-bucket
```

Con este creamos el primer bucket. Te aparecera en la carpeta data que se genera automaticamente.

Para dejar el alias configurado de forma permanente, el proceso cambia según el sistema operativo 💻. Lo que hacemos en cada caso es guardar la función en el archivo de configuración que la terminal lee automáticamente cada vez que se abre.

Para evitar poner siempre aws --endpoint-url http://localhost:4566 hagamos lo siguiente:

---

### 🪟 Windows (PowerShell)

En Windows, debemos guardar la función dentro de tu perfil de PowerShell.

1. **Abre PowerShell** y ejecuta el siguiente comando para verificar si ya existe un archivo de perfil (si no existe, lo creará):

```powershell
if (!(Test-Path $PROFILE)) { New-Item -Type File -Path $PROFILE -Force }

```

2. **Abre el archivo de perfil** en el Bloc de notas para editarlo:

```powershell
notepad $PROFILE

```

3. **Pega la función** al final del archivo de texto que se acaba de abrir:

```powershell
function flocci { aws --endpoint-url http://localhost:4566 @args }

```

4. **Guarda el archivo** y cierra el Bloc de notas.
5. **Reinicia la terminal** o ejecuta este comando para aplicar los cambios de inmediato:

```powershell
. $PROFILE

```

---

### 🐧 Linux & 🍏 macOS (Bash / Zsh)

En sistemas basados en Unix, el concepto es idéntico, pero en lugar de una función de PowerShell, usamos un `alias` nativo en el archivo `.bashrc` o `.zshrc`.

1. **Identifica tu terminal:** Abre la terminal y escribe `echo $SHELL`. Si el resultado termina en `zsh`, editarás `.zshrc`. Si termina en `bash`, editarás `.bashrc`.
2. **Abre el archivo de configuración** con un editor de texto en la terminal (por ejemplo, `nano`):

- _Para Zsh:_ `nano ~/.zshrc`
- _Para Bash:_ `nano ~/.bashrc`

3. **Agrega el alias** al final del archivo:

```bash
alias flocci="aws --endpoint-url http://localhost:4566"

```

4. **Guarda los cambios:** En `nano`, presiona `Ctrl + O`, luego `Enter` para guardar, y `Ctrl + X` para salir.
5. **Recarga la configuración** para activar el alias sin reiniciar:

- _Para Zsh:_ `source ~/.zshrc`
- _Para Bash:_ `source ~/.bashrc`
