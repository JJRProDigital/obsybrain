# obsybrain en Dokploy (o con Compose, sin lanzador)

Un solo compose (`compose.yaml`) trae la web, el servidor y su propio PostgreSQL. Es el mismo stack del
lanzador (`obsybrain.sh`), sin el Caddy, el updater ni la red fija del instalador: el routing lo hace el
host. **Lo único que le falta es `OBSY_BRAIN_SECRET`**, la clave que sella los datos — si la perdés
después de tener contenido, lo sellado no se recupera. Guardenla.

Las migraciones corren solas al arrancar el servidor, y la web pide los pasos de la configuración inicial
(cuenta de administración) al abrirla por primera vez. No hace falta ningún otro paso.

## En Dokploy

Los pasos de Dokploy: **Asistente hasta "Conectá GitHub"**.

1. **Dokploy instalado** y con tu cuenta de GitHub conectada (Settings › Git providers): el repositorio es
   privado, Dokploy necesita acceso de lectura a `JJRProDigital/obsybrain`.
2. **Proyecto** nuevo (por ejemplo `obsybrain`) y, dentro, un servicio de tipo **Docker Compose**.
3. En el compose, modo **Git**: el repositorio y la rama (`main`), con el archivo
   `deploy/dokploy/compose.yaml`. Dokploy buildea la imagen desde el Dockerfile de la raíz.
4. Pestaña **Variables** (o "Environment"): `OBSY_BRAIN_SECRET=<una clave larga y aleatoria, de al menos
   32 caracteres>` (el servicio la exige; yo genero una con `openssl rand -base64 32`), y opcional
   `OBSY_BRAIN_TIMEZONE`. Otra forma: pega el contenido del compose y pon `build:` apuntando al directorio
   del repositorio — el modo Git es menos propenso a errores.
5. Pestaña **Domains**: agregá `brain.tu-dominio.com` y apuntá el DNS (registro `A`) al servidor. Dokploy
   agrega el certificado y el routing solos (v0.7 o más nuevo).
6. **Deploy**. El primer build tarda unos minutos. Al abrir el dominio, la web pide la configuración
   inicial.

Para conectar los agentes después: `claude mcp add --transport http obsybrain https://brain.tu-dominio.com/mcp --scope user`.

### Actualizar

Redeploy desde Dokploy (trae la última versión de la rama/configurada). Si preferís una imagen ya
construida en un registry, ponle la variable `OBSY_BRAIN_IMAGE` al compose y Dokploy deja de buildear.

### Detalles que conviene conocer

- **Contraseña de PostgreSQL**: por defecto `obsybrain`, y solo se alcanza dentro del stack (no está
  publicada al host ni a internet). Cambiala con `POSTGRES_PASSWORD` **antes** del primer arranque.
- **Proxy de confianza**: detrás del Traefik de Dokploy, obsybrain solo acepta contraseñas si puede creer
  en las cabeceras de HTTPS del proxy. El compose ya trae `10.0.1.14` por defecto (la dirección de
  `dokploy-traefik` en la red `dokploy-network` de un Dokploy default). Si la web rechaza la contraseña
  con el aviso de conexión no cifrada, esa IP es otra en tu instancia: sacala con
  `docker inspect dokploy-traefik --format '{{json .NetworkSettings.Networks}}'` y ponela en
  `OBSY_BRAIN_TRUSTED_PROXIES` (coincidencia exacta de IP: un rango no vale).
- **Backups**: el volumen `backups` guarda las copias diarias (encriptadas con `OBSY_BRAIN_SECRET`). Para
  one-off: `docker compose exec app obsybrain backup` y `obsybrain backups`; echar un vistazo a
  `obsybrain key show` para conservar la clave fuera del servidor. Dokploy también puede hacer copia del
  volumen con su propia herramienta (Backups › Volume backups).
- **Puerto local**: el binding por defecto es `127.0.0.1:8090`; con `OBSY_BRAIN_HOST_PORT` cambiás el
  mapeo (por ejemplo, para llegar sin dominio por túnel SSH).

## Sin Dokploy (local o servidor a mano)

El mismo archivo vale en cualquier máquina con Docker Compose v2:

```sh
git clone git@github.com:JJRProDigital/obsybrain.git obsybrain
cd obsybrain/deploy/dokploy
echo 'OBSY_BRAIN_SECRET=una-clave-larga-y-aleatoria-de-mas-de-32-caracteres-0001' > .env
docker compose up -d          # la web queda en http://localhost:8090
```

El `.env` queda junto a los archivos, como con el lanzador. Para servidores con dominio, el camino
recomendado sigue siendo `obsybrain.sh install --domain` (Caddy con certificado incluido): este compose
deja la web en el puerto publicado y sin HTTPS, salvo que pongas un proxy delante.

La instalación del lanzador y este compose no comparten datos: son modos distintos (el lanzador usa su
carpeta `~/obsybrain` con su `.env` y sus carpetas `backups/`, `update/`); elegí uno y quedate con él.

## Comandos de mantenimiento

```sh
docker compose exec app obsybrain status        # whether the service answers
docker compose exec app obsybrain backups --json
docker compose exec app obsybrain key show
docker compose exec app obsybrain key rotate    # reseals everything (the service stops for a moment)
docker compose down                             # stops and keeps the volumes
docker compose down -v                          # WARNING: deletes the database and the copies too
```
