# Sistema web para la estimación de asistencia y el seguimiento del ausentismo

Sistema web que estima cuántas personas hay en un aula o laboratorio a partir de una fotografía y lleva el seguimiento del ausentismo por clase. Lo desarrollé como proyecto de estadía profesional en la Universidad Politécnica del Estado de Morelos (sep.–dic. 2026); fue aprobado en defensa final.

<!-- Agrega aquí 2 o 3 capturas: dashboard, resultado de un análisis y un reporte -->
<!-- ![Dashboard](docs/dashboard.png) -->

## Qué hace

- **Tres roles:** administrador, encargado y profesor, cada uno con su propio panel.
- **Análisis de imágenes:** el profesor sube una foto de la sesión y un componente en Python cuenta a las personas con **YOLOv8**. **SAM 3** sirve como segunda revisión y marca los casos dudosos para revisión manual.
- **Procesamiento en segundo plano:** el análisis corre en colas de Laravel. Laravel y Python intercambian archivos JSON (solicitud y respuesta) verificados con huella **SHA-256**.
- **Rendimiento:** al pasar la inferencia de CPU a GPU (AMD RX 9060 XT con ROCm), el análisis bajó de 120–275 s a 65–95 s por imagen.
- **Reportes:** gráficas y exportación a PDF y CSV, avisos por correo y bandeja interna.
- **Base de datos:** MariaDB con restricciones UNIQUE y CHECK, llaves foráneas compuestas, auditoría, y respaldo y restauración.

## Tecnologías

Laravel 12 · PHP · Blade · MariaDB/MySQL · Python · YOLOv8 (Ultralytics) · SAM 3 · PyTorch · OpenCV · ROCm

## Estructura

| Carpeta | Contenido |
|---|---|
| `app/` | Controladores, modelos, jobs y políticas de Laravel |
| `python/` | Componente de visión por computadora |
| `database/` | Migraciones y seeders |
| `resources/views/` | Vistas Blade y plantillas de reportes PDF |

## Cómo ejecutarlo

```bash
git clone https://github.com/rpdo231339/Sistema-web-para-la-estimaci-n-de-asistencia-y-el-seguimiento-del-ausentismo-en-laboratorios.git
cd Sistema-web-para-la-estimaci-n-de-asistencia-y-el-seguimiento-del-ausentismo-en-laboratorios
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
php artisan queue:work   # en otra terminal
php artisan serve
```

El componente de Python necesita sus propias dependencias dentro de `python/` (ajusta este paso a cómo lo instalas).

## Autor

Daniel Reyes Pintor · [LinkedIn](https://www.linkedin.com/in/danielreyespintor/) · reyespintordaniel@gmail.com
