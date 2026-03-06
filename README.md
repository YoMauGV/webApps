# Script de Linux (Debian) para crear WebApps

Script para WebApps en Linux usando un navegador basado en Chromium. (Brave)

## Que hace

- Crea un perfil aislado en `~/.webapps/<nombre>`.
- Genera un lanzador `.desktop` en `~/.local/share/applications/<nombre>.desktop`.
- Ejecuta la app en modo `--app` con `brave-browser`.
- Lista las WebApps en el directorio
- Elimina WebApps

## Instalacion

Haz el archivo ejecutable:

```bash
chmod +x ~/webapp-manager
```

Agrega el script al `PATH` (mueve o copia el archivo):

Mover:

```bash
sudo mv ~/webapp-manager /usr/local/bin/
```

Copiar:

```bash
sudo cp ~/webapp-manager /usr/local/bin/
```

## Uso

```bash
webapp
```

Pedira nombre y url de la Web a instalar como App.
