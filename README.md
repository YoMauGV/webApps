# WebApp Manager

Gestor de aplicaciones web para Linux usando navegador basado en Chromium (Brave Browser).

## Versión

Versión 1.0

## Descripción

WebApp Manager es un script bash que permite convertir sitios web en aplicaciones independientes en tu sistema Linux. Cada webapp funciona con su propio perfil aislado y aparece como una aplicación nativa en tu lanzador de aplicaciones.

## Características

- ✅ **Perfiles aislados**: Cada webapp tiene su propio perfil en `~/.webapps/<nombre>`
- 🎨 **Iconos automáticos**: Descarga iconos de múltiples fuentes (Google, Clearbit, favicon.ico, DuckDuckGo)
- 🚀 **Lanzadores nativos**: Genera archivos `.desktop` en `~/.local/share/applications/`
- 🪟 **Identificación de ventanas**: Configura `StartupWMClass` automáticamente para Brave/GNOME
- 🔄 **Actualización automática**: Actualiza la base de datos de escritorio después de crear/eliminar apps
- 🎯 **Modo aplicación**: Ejecuta sitios en modo `--app` sin la interfaz completa del navegador
- 🔗 **URL flexible**: Si escribes `netflix.com`, el script agrega `https://` automáticamente
- 🛡️ **Validaciones de seguridad**: Valida URL de entrada y nombres de app para evitar rutas peligrosas

## Funcionalidades

1. **Crear WebApp**: Convierte cualquier sitio web en una aplicación independiente
2. **Listar WebApps**: Muestra todas las webapps instaladas
3. **Información WebApp**: Muestra detalles de una webapp específica (perfil y lanzador)
4. **Configurar WebApp**: Abre una webapp existente en modo navegador para ajustes iniciales
5. **Eliminar WebApp**: Elimina completamente una webapp del sistema

## Requisitos

- Navegador basado en Chromium (por defecto: Brave Browser)
- Linux con soporte para archivos `.desktop`
- `curl` para descargar iconos

## Instalación

### 1. Hacer el archivo ejecutable

```bash
chmod +x webapp-manager
```

### 2. Agregar al PATH

**Opción A - Mover (recomendado):**

```bash
sudo mv webapp-manager /usr/local/bin/
```

**Opción B - Copiar:**

```bash
sudo cp webapp-manager /usr/local/bin/
```

### 3. Verificar instalación

```bash
webapp-manager
```

## Uso

### Ejecutar el gestor

```bash
webapp-manager
```

Se mostrará un menú interactivo con las siguientes opciones:

```text
============================
      WEBAPP MANAGER
============================

1) Crear WebApp
2) Listar WebApps
3) Información WebApp
4) Configurar WebApp (Modo Navegador)
5) Eliminar WebApp
6) Salir
```

### Crear una webapp

1. Selecciona la opción **1**
2. Ingresa la URL del sitio (ej: `netflix.com` o `https://netflix.com`)
3. Ingresa el nombre de la app (opcional, por defecto usa el dominio)
4. La webapp se creará automáticamente y aparecerá en tu lanzador de aplicaciones

### Listar webapps instaladas

Selecciona la opción **2** para ver todas las webapps instaladas en tu sistema.

### Ver información de una webapp

Selecciona la opción **3** e ingresa el nombre de la webapp para ver:

- Ubicación del perfil
- Ubicación del lanzador

### Configurar una webapp

Selecciona la opción **4** e ingresa el nombre de la webapp para abrirla en modo navegador y terminar su configuración inicial (por ejemplo, login, permisos o preferencias del sitio).

### Eliminar una webapp

Selecciona la opción **5** e ingresa el nombre de la webapp a eliminar. Esto eliminará:

- El perfil completo (datos, cache, cookies, etc.)
- El archivo lanzador `.desktop`

## Configuración

Puedes modificar las siguientes variables al inicio del script:

- `BASE`: Directorio donde se almacenan los perfiles (por defecto: `~/.webapps`)
- `APPS`: Directorio de lanzadores (por defecto: `~/.local/share/applications`)
- `BROWSER`: Navegador a usar (por defecto: `brave-browser`)

Para usar otro navegador basado en Chromium:

```bash
BROWSER="google-chrome"  # Para Chrome
BROWSER="chromium"       # Para Chromium
```

## Ejemplos de uso

**Crear webapp de Netflix:**

```text
URL: https://netflix.com
Nombre: Netflix
```

**Crear webapp de Gmail:**

```text
URL: https://mail.google.com
Nombre: Gmail
```

## Estructura de archivos

Cada webapp genera:

```text
~/.webapps/<nombre>/          # Perfil aislado con datos de la webapp
~/.webapps/<nombre>/icon.png  # Icono descargado
~/.local/share/applications/<nombre>.desktop  # Lanzador
```

Nota: `<nombre>` se normaliza para uso interno, eliminando espacios y caracteres no alfanuméricos.

## Solución de problemas

**La webapp no aparece en el lanzador:**

- Ejecuta: `update-desktop-database ~/.local/share/applications/`
- Cierra sesión y vuelve a iniciar

**No se descarga el icono:**

- El script intentará múltiples fuentes automáticamente
- Si falla, usará el icono genérico del navegador

**Cambiar el navegador:**

- Edita la variable `BROWSER` en el script antes de la instalación

## Cuando uses direcciones con /carpetas o slugs, haz lo siguiente

Para que el ícono y el agrupado de ventanas funcionen bien en el dock, `StartupWMClass` debe coincidir con la clase real de la ventana. El script ya la genera automáticamente a partir de la URL y el nombre interno.

## Licencia

Libre para usar y modificar.
