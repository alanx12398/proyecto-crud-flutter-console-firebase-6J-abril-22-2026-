Para integrar Firebase con Flutter de forma moderna, el **Firebase CLI** es esencial porque automatiza la configuración de archivos como `firebase_options.dart`.

Aquí tienes la hoja de ruta técnica para dejar tu entorno listo en Windows.

---

## 1. Software necesario (Node.js y npm)

Para instalar el Firebase CLI de forma global, necesitas **Node.js**, que incluye automáticamente **npm** (el gestor de paquetes).

* **Software:** Instalador oficial de Node.js (.msi).
* **Versión recomendada:** **LTS (Long Term Support)**. Es la más estable para desarrollo profesional.
* **Arquitectura:** x64 (para la mayoría de las computadoras modernas).

---

## 2. Verificación e Instalación de Node.js

### Cómo verificar si ya lo tienes
Abre una terminal (PowerShell o CMD) y escribe:
* `node -v`
* `npm -v`

> **¿Qué versión utilizar?** Actualmente, busca cualquier versión **v20.x o superior**. Si el comando no se reconoce, sigue estos pasos:

### Instalación paso a paso en Windows
1.  **Descarga:** Ve a [nodejs.org](https://nodejs.org/) y descarga el instalador **LTS**.
2.  **Ejecución:** Abre el archivo `.msi`.
3.  **Configuración clave:** Durante la instalación, asegúrate de que la opción **"Add to PATH"** esté seleccionada (viene marcada por defecto). Esto permite que los comandos funcionen en cualquier carpeta.
4.  **Herramientas adicionales:** Si te pregunta por "Tools for Native Modules" (Chocolatey), puedes omitirlo a menos que planees hacer desarrollo de backend muy específico.
5.  **Reinicio:** **Cierra y vuelve a abrir tu terminal** para que Windows reconozca las nuevas rutas.

---

## 3. Instalación de Firebase CLI (Global)

Una vez que `npm -v` te devuelva un número de versión, ejecuta el siguiente comando para instalar las herramientas de Firebase en todo tu sistema:

```bash
npm install -g firebase-tools
```

* El flag `-g` significa **Global**, permitiéndote usar el comando `firebase` en cualquier proyecto de Flutter.

---

## 4. Comandos esenciales de Firebase

### Acceder con tu cuenta de Google
Para vincular tu terminal con tu consola de Firebase:
```bash
firebase login
```
* Esto abrirá una ventana en tu navegador. Selecciona tu cuenta de Google y otorga los permisos.
* **Tip:** Si ya habías iniciado sesión y quieres cambiar de cuenta, usa `firebase logout` primero.

### Verificar la conexión
Para ver la lista de proyectos que tienes en la consola de Firebase:
```bash
firebase projects:list
```

### Vincular con Flutter (FlutterFire CLI)
Aunque ya tengas `firebase-tools`, Flutter requiere un puente adicional llamado **FlutterFire CLI**. Instálalo así:

```bash
dart pub global activate flutterfire_cli
```

Luego, dentro de la carpeta de tu proyecto Flutter, ejecutas:
```bash
flutterfire configure
```
Este comando te permitirá seleccionar tu proyecto de Firebase y generará automáticamente el archivo de configuración necesario para Android, iOS y Web.

---

> **Nota Crítica:** Asegúrate de que la carpeta de "Dart SDK" esté en tus Variables de Entorno (PATH) para que el comando `flutterfire` sea reconocido tras la instalación.

<Elicitations message="Ahora que tienes el CLI instalado, ¿qué sigue en tu proyecto?">
  <Elicitation label="Configurar Firebase en el código de Flutter" query="¿Cómo inicializo Firebase en el main.dart de Flutter después de ejecutar flutterfire configure?" />
  <Elicitation label="Configurar autenticación con Google" query="¿Cómo configurar Firebase Authentication en Flutter para permitir el inicio de sesión con Google?" />
</Elicitations>
