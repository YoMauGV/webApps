# Script de Linux (Debian) para crear WebApps

Script para crear WebApps en Linux usando un navegador basado en Chromium.

## Que hace

- Crea un perfil aislado en `~/.webapps/<nombre>`.
- Genera un lanzador `.desktop` en `~/.local/share/applications/<nombre>.desktop`.
- Ejecuta la app en modo `--app` con `brave-browser`.

## Instalacion

Haz el archivo ejecutable:

```bash
chmod +x ~/crear-webapp
```

Agrega el script al `PATH` (mueve o copia el archivo):

Mover:

```bash
sudo mv ~/crear-webapp /usr/local/bin/
```

Copiar:

```bash
sudo cp ~/crear-webapp /usr/local/bin/
```

## Uso

```bash
crear-webapp netflix https://www.netflix.com
```
