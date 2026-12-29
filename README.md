<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/portada-oscuro.svg">
  <img src=".github/readme/portada-claro.svg" alt="Rift" width="100%">
</picture>
</p>

Plataforma web y bot de Telegram para que los equipos de software gestionen sus sprints y tareas.

<p>
<picture>
  <source media="(max-width: 600px)" srcset=".github/readme/tecnologias-movil.svg">
  <img src=".github/readme/tecnologias.svg" alt="Java, Spring Boot, React, Python, Oracle Cloud, Kubernetes, Terraform">
</picture>
</p>

[Documentación](https://arel.vercel.app) · [Arquitectura](#como-funciona) · [Cómo correrlo](#como-correrlo)

![Resumen de un sprint en Rift, con tareas completadas, horas y avance por persona](.github/readme/captura.png)

## <img src=".github/readme/icono-dino-1.svg" alt="" width="30" align="top"> Qué es

Rift reúne en un mismo lugar el tablero web de un equipo y un bot de Telegram. Los desarrolladores registran y consultan sus tareas desde el chat, y quien administra el proyecto ve el avance de cada sprint. Lo hicimos con Oracle como socio formador, dentro de la materia TC3001B del Tec de Monterrey.

## <img src=".github/readme/icono-dino-2.svg" alt="" width="30" align="top"> Qué hace

- **Sprints y backlog:** tablero para arrastrar tareas entre pendientes, en curso y terminadas.
- **Métricas:** tareas completadas y horas estimadas contra horas reales, por sprint y por persona, con reporte en PDF.
- **Bot de Telegram:** crear tareas, abrir el sprint actual, revisar el backlog y ver los indicadores del equipo.
- **Asistente con IA:** el bot responde preguntas con `/ai` y el servicio de IA transcribe notas de voz.
- **Avatares:** cada persona arma su propio dinosaurio, con el que aparece en sus tareas.

<img src=".github/readme/icono-dino-1.svg" alt="" width="48">
<img src=".github/readme/icono-dino-2.svg" alt="" width="48">
<img src=".github/readme/icono-dino-3.svg" alt="" width="48">
<img src=".github/readme/icono-dino-4.svg" alt="" width="48">

<img src=".github/readme/bot.png" alt="Creación de una tarea paso a paso en el bot de Telegram" width="420">

<a name="como-funciona"></a>

## <img src=".github/readme/icono-dino-3.svg" alt="" width="30" align="top"> Cómo funciona

- **Aplicación principal:** Spring Boot sirve la API, el bot y la interfaz de React.
- **Servicio de IA:** una API aparte en Python con Flask, que consulta a OpenAI.
- **Infraestructura:** contenedores en Kubernetes sobre Oracle Cloud, con base de datos Oracle. Todo se define con Terraform.

![Diagrama de la arquitectura en Oracle Cloud](.github/readme/arquitectura.png)

<a name="como-correrlo"></a>

## <img src=".github/readme/icono-dino-4.svg" alt="" width="30" align="top"> Cómo correrlo

Necesitas Docker, Java, Maven, una base de datos Oracle con su wallet en `wallet/`, un bot de Telegram y una llave de OpenAI. Las credenciales van en un archivo `.env` que no está en el repositorio.

```bash
git clone https://github.com/ErickinSegura/AREL.git
cd AREL
./ai-microservice/startpy.sh    # servicio de IA
./init.sh                       # aplicación principal
```

El esquema de la base de datos está en `database/`.

## <img src=".github/readme/icono-dino-1.svg" alt="" width="30" align="top"> Equipo

AREL: [Rodrigo López Murguía](https://github.com/roccolpz), [Erick Segura Sánchez](https://github.com/ErickinSegura), [Alvaro Eduardo Lozano Medina](https://github.com/AlvaroCheese) y [Emiliano Luna George](https://github.com/emilunageo).

<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/pie-oscuro.svg">
  <img src=".github/readme/pie-claro.svg" alt="" width="100%">
</picture>
</p>
