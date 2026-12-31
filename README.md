# 📦 WordPress/WordPress

[![GitHub](https://img.shields.io/badge/GitHub-Repository-blue?logo=github)](https://github.com/WordPress/WordPress)
[![Docker](https://img.shields.io/badge/Docker-No%20Aplicable-lightgrey?logo=docker)](https://www.docker.com/)
[![License](https://img.shields.io/badge/License-GPLv2-blue.svg)](https://www.gnu.org/licenses/old-licenses/gpl-2.0.es.html)

## 📋 Descripción general

WordPress/WordPress es el repositorio oficial en GitHub que actúa como espejo (mirror) del repositorio principal de WordPress, el cual se gestiona históricamente mediante Subversion (SVN). Este repositorio no acepta pull requests ni issues directos; su función es proporcionar una copia de solo lectura del código fuente del núcleo de WordPress para facilitar su consulta, clonación y seguimiento mediante Git.

El desarrollo activo, las propuestas de cambios y la gestión de incidencias se realizan en otros canales oficiales: los pull requests se envían a wordpress-develop y los parches (patches) a core.trac.wordpress.org.

Este repositorio es un espejo de solo lectura. No se aceptan pull requests ni issues aquí. El desarrollo ocurre en wordpress-develop y core.trac.wordpress.org.

## ✨ Características principales

- Espejo oficial del núcleo de WordPress
- Réplica exacta del repositorio Subversion oficial de WordPress, sincronizada para su consumo mediante Git
- Código base completo: incluye todos los archivos principales del núcleo (index.php, wp-config-sample.php, wp-load.php, wp-settings.php, wp-login.php, xmlrpc.php, wp-cron.php y demás componentes esenciales)
- Historial de versiones accesible vía Git: permite inspeccionar el historial de commits, ramas y etiquetas (tags) correspondientes a cada versión publicada de WordPress
- Referencia para desarrolladores y auditoría: útil para revisar código, buscar referencias, realizar auditorías o integrar como submódulo en flujos de trabajo basados en Git

## 📋 Requisitos del sistema

- Git para clonar el repositorio
- Entorno PHP compatible con la versión de WordPress objetivo (según requisitos oficiales de cada release)
- Servidor web (Apache/Nginx) y base de datos (MySQL/MariaDB) para ejecución real — no incluidos en este repositorio

## 🐳 Instalación

Clonar el repositorio espejo:

```bash
git clone https://github.com/WordPress/WordPress.git
cd WordPress
```

Opcional: checkout a una etiqueta de versión específica:

```bash
git tag -l
git checkout <tag-name>
```

Nota: No incluye dependencias de Composer ni scripts de build; es el código fuente tal cual se publica en cada release.

## ⚙️ Configuración

1. Clona el repositorio espejo para inspección o uso como submódulo.
2. Selecciona la etiqueta (tag) de la versión de WordPress que necesitas.
3. Configura tu entorno PHP, servidor web y base de datos por separado si deseas ejecutar WordPress.
4. No intentes enviar pull requests ni abrir issues en este repositorio; utiliza wordpress-develop o core.trac.wordpress.org.

## 🚀 Primeros pasos

1. Clona el repositorio: `git clone https://github.com/WordPress/WordPress.git`
2. Accede al directorio: `cd WordPress`
3. Lista las etiquetas disponibles: `git tag -l`
4. Haz checkout a la versión deseada: `git checkout <tag-name>`
5. Utiliza el código como referencia, submódulo o base para tu instalación de WordPress.

## 💡 Casos de uso

- Consulta de código fuente del núcleo de WordPress mediante Git
- Integración como submódulo Git en proyectos que requieren el núcleo como dependencia
- Auditoría de seguridad y revisión de cambios entre versiones
- Referencia histórica de la evolución del código base

## 🔒 Acceso remoto seguro (opcional)

Este repositorio es de solo lectura y se accede públicamente mediante Git sobre HTTPS. No se requiere autenticación para clonar o consultar el código. Si necesitas acceso remoto seguro a tu propia instancia de WordPress autoalojada, configura HTTPS, VPN o túneles SSH según tu infraestructura.

## 🛠️ Gestión y mantenimiento

### Actualizar el espejo local

Obtiene las últimas etiquetas y ramas sincronizadas desde el SVN oficial:

```bash
git fetch --all --tags --prune
```

### Verificar versión actual

Comprueba la etiqueta o commit actualmente desplegado:

```bash
git describe --tags
# o
git log -1 --oneline
```

### Uso como submódulo en proyectos Git

Añade el núcleo como submódulo para mantenerlo actualizado dentro de tu repositorio de proyecto:

```bash
git submodule add https://github.com/WordPress/WordPress.git wp-core
cd wp-core
git fetch
git checkout <tag>
cd ..
git add wp-core
git commit -m "Actualizar núcleo WordPress a <tag>"
```

### Flujo de contribución real

Para contribuir al núcleo, no uses este repositorio. Envía pull requests al repositorio de desarrollo y/o parches a Trac:

```bash
# Repositorio para desarrollo y PRs
git clone https://github.com/WordPress/wordpress-develop.git
```

Seguimiento de tickets y parches: https://core.trac.wordpress.org/

## 📝 Licencia

Este proyecto está bajo la Licencia GPLv2. Consulta https://www.gnu.org/licenses/old-licenses/gpl-2.0.es.html para más detalles.

---

📖 **Más información:** Lee el artículo completo en el blog: [WordPress: El repositorio espejo oficial en GitHub](https://genbyte.blogspot.com/2026/12/wordpress-el-repositorio-espejo-oficial.html)