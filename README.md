# ✈️ AirTrail - Rastreador de Vuelos Autohospedado en Docker

[![GitHub Stars](https://img.shields.io/github/stars/JohanOhly/AirTrail?style=for-the-badge&logo=github)](https://github.com/JohanOhly/AirTrail)
[![Docker Pulls](https://img.shields.io/docker/pulls/johanohly/airtrail?style=for-the-badge&logo=docker)](https://hub.docker.com/r/johanohly/airtrail)
[![License](https://img.shields.io/github/license/JohanOhly/AirTrail?style=for-the-badge)](https://github.com/JohanOhly/AirTrail/blob/main/LICENSE)

## 📋 Descripción general

**AirTrail** es un rastreador de vuelos personal moderno y open source que te permite visualizar todos tus vuelos en un mapa interactivo con estadísticas detalladas, completamente autohospedado. A diferencia de FlightRadar24 (tracking público), MyFlightRadar24 (estadísticas limitadas), o aplicaciones SaaS, AirTrail es tuyo: datos privados, almacenados en tu servidor, sin vendor lock-in.

Desarrollado con **SvelteKit** (frontend) y **PostgreSQL** (backend), ofrece una experiencia fluida, responsive y privada para viajeros frecuentes y entusiastas de la aviación.

## ✨ Características principales

- 🗺️ **Mapa interactivo global** — Visualiza todos tus vuelos en mapa. Rutas, patrones, puntos calientes.
- 📊 **Estadísticas detalladas** — Km totales, horas en aire, aeropuertos visitados, desglose por aerolínea.
- 📥 **Importar vuelos** — MyFlightRadar24, JetLog, TripIt, Flighty, App in the Air, byAir.
- 👥 **Multi-usuario** — Múltiples usuarios, vuelos compartidos, permisos granulares.
- 🔐 **Autenticación OAuth** — Social login: GitHub, Google, etc. O usuario/password local.
- 🌓 **Tema claro/oscuro** — Interfaz moderna. Auto-adapt o selecciona tu preferencia.
- 📱 **Responsive design** — Funciona perfecto en desktop, tablet, móvil.
- 🔌 **API REST** — Integra con aplicaciones externas. Automación.
- 🏠 **Control total** — Self-hosted. Datos privados. Open source. Tu servidor.
- 🔍 **Búsqueda filtrable** — Busca vuelos por fecha, aerolínea, ruta, aeropuerto.

## 📋 Requisitos del sistema

- 🐳 **Docker** y **Docker Compose 2.x+**
- 💾 **1-2 GB RAM** (SvelteKit + PostgreSQL)
- 💿 **5+ GB espacio disco** (BD + datos vuelos)
- 🔌 **Puerto 3000** (configurable)
- 🐘 **PostgreSQL** (incluido en docker-compose)
- 🌐 **Navegador moderno** para UI
- ⚡ **Ligero**: AirTrail consume recursos moderados. Perfecto para VPS, Raspberry Pi potente, cualquier servidor moderno.

## 🐳 Instalación

### Opción 1: One-liner (Linux con Docker)

```bash
curl -o- https://raw.githubusercontent.com/JohanOhly/AirTrail/main/scripts/install.sh | bash
```

### Opción 2: Setup manual

```bash
# Crear directorio
mkdir airtrail
cd airtrail

# Descargar archivos de configuración
wget -O docker-compose.yml https://raw.githubusercontent.com/JohanOhly/AirTrail/main/docker/production/compose.yml
wget -O .env https://raw.githubusercontent.com/JohanOhly/AirTrail/main/.env.example
```

### Paso 3: Configurar .env

```bash
# Edita .env y configura:
# URL donde accederás (localhost, IP, dominio)
ORIGIN=http://localhost:3000

# Para múltiples URLs (separadas por coma):
ORIGINS=http://localhost:3000,https://airtrail.tudominio.com

# Contraseña PostgreSQL (solo caracteres A-Za-z0-9)
DB_PASSWORD=tu_contrasena_segura

# Base de datos
DATABASE_URL=postgres://airtrail:tu_contrasena_segura@db:5432/airtrail
```

### Paso 4: Iniciar con Docker Compose

```bash
docker compose up -d

# Verificar que está corriendo
docker compose ps
```

### Acceder

- **http://localhost:3000** — Dashboard de AirTrail

## ⚙️ Configuración

1. **ORIGIN** — URL principal de acceso (ej: `http://localhost:3000` o `https://airtrail.tudominio.com`)
2. **ORIGINS** — Lista de URLs permitidas separadas por comas para CORS
3. **DB_PASSWORD** — Contraseña segura para PostgreSQL (solo alfanuméricos)
4. **DATABASE_URL** — Connection string completa de PostgreSQL
5. **OAuth (opcional)** — Configura `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` para login social
6. **Puerto** — Modifica el mapeo de puertos en `docker-compose.yml` si necesitas otro puerto

## 🚀 Primeros pasos

1. **Crear cuenta admin**
   - Abre `http://localhost:3000`
   - Haz signup (crear cuenta)
   - Username/email y contraseña
   - Serás el admin de la instancia

2. **Añadir vuelos manualmente**
   - Click en "Add Flight" o botón similar
   - Completa formulario:
     - Departure airport (ej: MAD, BCN, SVQ)
     - Arrival airport
     - Fecha y hora
     - Número de vuelo (opcional)
     - Aerolínea
   - Guardar

3. **Importar vuelos desde MyFlightRadar24**
   - Settings → Import
   - Selecciona "MyFlightRadar24"
   - Autentica con tu cuenta MyFlightRadar24
   - AirTrail descarga todos tus vuelos automáticamente

4. **Importar desde otros servicios**
   - Settings → Import
   - Opciones: JetLog, App in the Air, TripIt, Flighty, byAir
   - Sigue el proceso de autenticación
   - Importa todos tus vuelos históricos

5. **Explorar el mapa**
   - Dashboard muestra mapa interactivo global
   - Todos tus vuelos aparecen como líneas en el mapa
   - Zoom, pan, explora tus patrones de viaje
   - Click en ruta para detalles del vuelo

6. **Ver estadísticas**
   - Sección "Statistics" o "Stats"
   - Km totales volados, horas en aire
   - Aeropuertos visitados, desglose por aerolínea
   - Gráficos por año, mes, tipo de aeronave

7. **Invitar otros usuarios**
   - Settings → Users/Members
   - Invite user o Add member
   - Email de invitación
   - Pueden crear cuenta o usar OAuth

## 💡 Casos de uso

- ✈️ **Viajeros frecuentes** — Rastreo privado de todo tu historial de vuelos
- 🛩️ **Aviation enthusiasts** — Documentación personal de vuelos tomados
- 👨‍👩‍👧‍👦 **Familias** — Compartir vuelos entre familia. Multi-usuario incorporado
- 👨‍✈️ **Pilotos** — Registro de horas de vuelo, rutas, experiencias
- ✍️ **Bloggers de viajes** — Mapa interactivo para demostrar dónde has viajado
- 🔒 **Data privacy advocates** — Control total. Sin publicidad. Sin tracking

## 🔒 Acceso remoto seguro

### HTTPS con Caddy (producción)

**Caddyfile**
```
airtrail.tudominio.com {
    reverse_proxy localhost:3000
}
```

**Actualizar ORIGINS en .env**
```env
ORIGINS=https://airtrail.tudominio.com,http://localhost:3000
```

**Reiniciar**
```bash
docker compose restart
```

**Acceso remoto seguro**
- `https://airtrail.tudominio.com` con HTTPS automático de Caddy

## 🛠️ Gestión y mantenimiento

### Ver logs
```bash
docker compose logs -f
docker logs -f airtrail-app
```

### Backup de base de datos
```bash
docker exec airtrail-db pg_dump -U airtrail -d airtrail > airtrail-backup-$(date +%Y%m%d).sql
```

### Restore de backup
```bash
docker exec -i airtrail-db psql -U airtrail -d airtrail < airtrail-backup-20260522.sql
```

### Reiniciar servicios
```bash
docker compose restart
```

### Actualizar AirTrail
```bash
docker compose pull
docker compose down
docker compose up -d
```

### Ver tamaño de base de datos
```bash
docker exec airtrail-db du -sh /var/lib/postgresql/data
```

### Verificar salud de la aplicación
```bash
docker compose ps
```

## 📝 Licencia

Este proyecto está licenciado bajo la **MIT License** - ver el archivo [LICENSE](https://github.com/JohanOhly/AirTrail/blob/main/LICENSE) para más detalles.

---

> 📖 **Basado en el post:** [Cómo instalar AirTrail - Rastreador de vuelos autohospedado en Docker](https://genbyte.blogspot.com/2026/06/como-instalar-airtrail-rastreador-de.html)
>
> 🌟 **Repositorio oficial:** [JohanOhly/AirTrail](https://github.com/JohanOhly/AirTrail)
>
> 🐳 **Docker Hub:** [johanohly/airtrail](https://hub.docker.com/r/johanohly/airtrail)