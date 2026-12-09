<div align="center">

<img src="app/public/icon.svg" alt="Logo de Colegio Conectado" width="96" height="96" />

# Colegio Conectado

**Gestión escolar para colegios públicos del Perú: notas por competencias, asistencia con QR, tutoría y familias en una sola app que funciona sin internet.**

[![Pruebas](https://github.com/MiguelAngelQH/colegio-conectado/actions/workflows/pruebas.yml/badge.svg)](https://github.com/MiguelAngelQH/colegio-conectado/actions/workflows/pruebas.yml)
[![Release](https://img.shields.io/github/v/release/MiguelAngelQH/colegio-conectado?label=descargar&color=1e3a8a)](https://github.com/MiguelAngelQH/colegio-conectado/releases/latest)
![Plataforma](https://img.shields.io/badge/plataforma-Web%20%7C%20PWA-2563eb)
![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ECF8E?logo=supabase&logoColor=white)
[![Licencia](https://img.shields.io/badge/licencia-propietaria-b91c1c)](LICENSE)

<img src="docs/screenshots/02-inicio-direccion.webp" alt="Inicio de la dirección con el asistente Tu día" width="100%" />

</div>

---

## Tabla de contenidos

- [¿Para qué sirve?](#para-qué-sirve)
- [Capturas](#capturas)
- [Funcionalidades](#funcionalidades)
- [Cómo funciona por dentro](#cómo-funciona-por-dentro)
- [Tecnologías y lenguajes](#tecnologías-y-lenguajes)
- [Descargar y usar](#descargar-y-usar)
- [Compilar desde el código](#compilar-desde-el-código)
- [Puesta en producción](#puesta-en-producción)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Tests](#tests)
- [Licencia](#licencia)
- [Créditos y licencias de terceros](#créditos-y-licencias-de-terceros)

---

## ¿Para qué sirve?

En muchos colegios públicos el registro de notas, la asistencia y la comunicación con las familias se lleva en
cuadernos, hojas de Excel sueltas y grupos de WhatsApp. La información se pierde, los formatos oficiales se llenan
a mano al final del bimestre y nadie ve a tiempo al estudiante que empieza a faltar. Además, la señal de internet
en el aula es débil o no existe.

**Colegio Conectado** reúne todo en una aplicación web que se instala como app, trabaja **sin conexión** y
sincroniza sola cuando vuelve la señal. Cada rol (dirección, docente, tutor, auxiliar, estudiante, apoderado y
UGEL) ve solo lo que le corresponde.

**Cómo se usa, paso a paso**

1. **La dirección configura el colegio:** año escolar y bimestres, grados y secciones, personal y asignaciones, e
   importa la matrícula desde Excel.
2. **Crea las cuentas** de docentes, estudiantes y apoderados (de una en una o por sección) y entrega las tarjetas
   de acceso en PDF. Cada persona elige su propia contraseña en el primer ingreso.
3. **El docente toma asistencia** proyectando un QR que cambia cada 15 segundos, escaneando carnés o con la lista,
   y **registra notas por competencias** (AD, A, B, C) por capacidad o por sesión.
4. **La familia ve** la asistencia en calendario, las notas, las tareas y los avisos, justifica faltas y escribe al
   docente.
5. **La dirección sigue los indicadores**, cierra cada bimestre, descarga los registros en el formato del colegio y
   exporta para el SIAGIE. Al final del año, propone la situación final y promueve a los estudiantes.

---

## Capturas

Todas las capturas son de la versión de demostración, con datos de ejemplo.

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/01-inicio-de-sesion.webp" alt="Inicio de sesión" /><br /><sub><b>Inicio de sesión</b> con cuentas de demostración por rol.</sub></td>
    <td width="50%"><img src="docs/screenshots/09-tu-dia-docente.webp" alt="Tu día del docente" /><br /><sub><b>Tu día:</b> la clase de ahora, notas pendientes y alertas de faltas.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/11-asistencia-con-qr.webp" alt="Asistencia con QR" /><br /><sub><b>Asistencia con QR</b> que cambia cada 15 s, con código de respaldo.</sub></td>
    <td><img src="docs/screenshots/10-registro-de-notas.webp" alt="Registro de notas" /><br /><sub><b>Registro de notas</b> por competencia y capacidad (CNEB).</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/03-paneles-indicadores.webp" alt="Paneles e indicadores" /><br /><sub><b>Paneles de la dirección:</b> asistencia, logros, alertas e incidencias.</sub></td>
    <td><img src="docs/screenshots/04-inasistencia-por-dia.webp" alt="Inasistencia por día" /><br /><sub><b>¿Qué días faltaron más?</b> Mapa por semana con resumen en palabras.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/05-horario.webp" alt="Horario semanal" /><br /><sub><b>Horario</b> de la sección con el docente de cada clase.</sub></td>
    <td><img src="docs/screenshots/06-editor-de-horario.webp" alt="Editor de horario" /><br /><sub><b>Editor de horario</b> que detecta cruces y choques de docentes.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/07-historial-del-estudiante.webp" alt="Historial del estudiante" /><br /><sub><b>Historial del estudiante:</b> todos sus años e informe del tutor.</sub></td>
    <td><img src="docs/screenshots/08-calendario-escolar.webp" alt="Calendario escolar" /><br /><sub><b>Calendario escolar</b> con feriados del Perú y eventos.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/12-asistencia-familia.webp" alt="Asistencia en calendario para la familia" /><br /><sub><b>Asistencia del hijo</b> en calendario, un punto por clase.</sub></td>
    <td><img src="docs/screenshots/13-mensajes.webp" alt="Mensajes" /><br /><sub><b>Mensajes privados</b> entre docente y apoderado.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/14-modo-nocturno.webp" alt="Modo nocturno" /><br /><sub><b>Modo nocturno</b>, sugerido al oscurecer o automático.</sub></td>
    <td>
      <img src="docs/screenshots/15-celular-inicio.webp" alt="Inicio en el celular" width="49%" />
      <img src="docs/screenshots/16-celular-asistencia.webp" alt="Asistencia en el celular" width="49%" /><br />
      <sub><b>En el celular:</b> barra inferior y diseño pensado para el pulgar.</sub>
    </td>
  </tr>
</table>

---

## Funcionalidades

### Aula: notas, asistencia y tareas

| Función | Qué hace |
|---|---|
| Notas por competencias (CNEB) | Calificación AD, A, B, C por capacidad con el logro calculado según la regla del MINEDU, o directa. Conclusiones descriptivas para B y C. |
| Listas de cotejo | Evaluación por sesión con criterios; se consolida y pasa al registro de notas. |
| Asistencia con QR | El docente proyecta un QR firmado que cambia cada 15 s y un código de 6 dígitos; también escanea el QR del estudiante o su carné impreso. |
| Marcas sospechosas | Una marca queda "por revisar" si el mismo celular marcó por otro estudiante, si se usó un celular distinto al habitual o si el escaneo no coincide con la hora del código. |
| Tareas con entrega | El estudiante o apoderado entrega con fotos o archivos; el docente revisa o devuelve con comentarios. |
| Horario | Bloques de lunes a viernes por sección, con validación de horas, cruces entre bloques y choques de docentes, y horas pedagógicas por área. |

### Familias y comunicación

| Función | Qué hace |
|---|---|
| Portal de la familia | Notas y libreta, asistencia en calendario, tareas, horario y tutoría del hijo o hijos. |
| Justificaciones | El apoderado justifica una falta con sustento; el tutor la aprueba o rechaza y la asistencia se actualiza. |
| Mensajes | Conversación privada entre docente o tutor y apoderado sobre un estudiante, con confirmación de lectura. |
| Comunicados | Para todo el colegio o una sección, con registro de quién los leyó. |
| Calendario escolar | Feriados nacionales del Perú (incluida Semana Santa), evaluaciones, reuniones y días sin clases, con recordatorio el día anterior. |
| Avisos | Faltas, notas bajas, tareas, eventos, mensajes y respuestas, en la campana de la barra superior. |

### Bienestar y convivencia

| Función | Qué hace |
|---|---|
| Tutoría | Sesiones, entrevistas con familias y ficha de seguimiento de cada estudiante. |
| Pedidos de ayuda | El estudiante escribe en privado a su tutor; se muestra la Línea 100. |
| Convivencia | Registro de incidencias con acciones de seguimiento y código SíseVe. |
| Ficha complementaria | Salud, seguro, NEE, contacto de emergencia y con quién vive el estudiante. |
| Alerta temprana | Avisa al tutor y a la familia cuando hay 3 o más faltas en dos semanas. |

### Dirección y UGEL

| Función | Qué hace |
|---|---|
| Configuración del colegio | Año y periodos, grados y secciones, personal y asignaciones, áreas propias, datos e insignia. |
| Cuentas | Creación individual o masiva con contraseña temporal, tarjetas de acceso en PDF y lista en Excel. |
| Paneles e indicadores | Asistencia semanal, niveles de logro, logros por área, avance del registro por docente, inasistencia por día e incidencias. |
| Cierre de bimestre y de año | Control de avance, situación final propuesta (promovido, recuperación o permanece), actas y paso al año siguiente. |
| Historial del estudiante | Trayectoria de todos los años, evolución por competencia e informe del tutor para el docente nuevo. |
| Formatos del colegio | Registro auxiliar (con registro descriptivo y mapa de calor) y registro de control de asistencia en Excel. |
| SIAGIE y respaldo | Exportación de notas para el SIAGIE y respaldo completo del colegio. |
| Monitoreo UGEL | Observaciones de la UGEL al director con su respuesta. |

### Experiencia de uso

| Función | Qué hace |
|---|---|
| Sin internet | Se instala como app (PWA), abre sin conexión y guarda los cambios en cola hasta que vuelve la señal. |
| Tu día | Asistente en Inicio que ordena lo urgente según el horario, los pendientes y las alertas. |
| Buscador | `Ctrl + K` busca páginas y estudiantes por nombre o DNI, sin importar tildes. |
| Modo nocturno | Claro, oscuro o automático; al oscurecer o amanecer la app sugiere el cambio. |
| Diseño | Estilo de vidrio en azul institucional, menú agrupado y contraíble, y diseño para celular, tableta y PC. |

---

## Cómo funciona por dentro

```mermaid
flowchart LR
    subgraph Equipo["Celular o PC (sin conexión)"]
        UI["Interfaz React"] --> Dominio["Reglas del dominio<br/>notas, QR, horario, asistente"]
        UI --> Local[("IndexedDB<br/>Dexie")]
        Local --> Cola["Cola de cambios<br/>(outbox)"]
        SW["Service worker<br/>(app sin internet)"] -.-> UI
    end
    Cola --> Motor["Motor de sincronización<br/>envía y descarga por lotes"]
    Motor <--> API
    subgraph Servidor["Supabase"]
        API["API REST"] --> PG[("Postgres<br/>permisos por rol (RLS)<br/>auditoría")]
        Funciones["Edge Functions<br/>cuentas y accesos"] --> PG
        Archivos["Storage<br/>fotos y evidencias"]
    end
    Motor <--> Archivos
    UI --> Funciones
```

La app trabaja siempre contra su base local. Cada cambio se guarda en el equipo y entra a una cola; el motor de
sincronización la envía al servidor cuando hay conexión y descarga solo lo que ese usuario puede ver. En el servidor,
Postgres aplica los permisos por rol en cada fila, así que la seguridad no depende de la pantalla.

| Componente | Cómo funciona |
|---|---|
| Motor de sincronización | Cola local de cambios con reintentos; fusión por campo para que dos personas editando el mismo registro no se pisen; descarga incremental por fecha de actualización. |
| QR de asistencia | El código se firma con HMAC por ventanas de 15 s con un secreto de la sesión. El código de 6 dígitos sale de la misma firma. El servidor acepta la ventana actual y las 4 anteriores, y valida la hora del escaneo. |
| Detección de marcas sospechosas | Cada equipo tiene un identificador propio. El servidor compara la marca con las demás de la clase y con el equipo habitual del estudiante, y la deja "por revisar" en vez de rechazarla. |
| Cálculo del logro | AD = 3, A = 2, B = 1, C = 0; el logro de la competencia es el promedio redondeado de sus capacidades. |
| Situación final del año | Reglas de la RVM 094-2020-MINEDU configurables por tipo de grado; la dirección confirma o corrige con motivo. |
| Asistente "Tu día" | Función pura que recibe horario, pendientes, faltas recientes, tareas y eventos, y devuelve las 5 sugerencias de mayor prioridad. |
| Validación del horario | Detecta horas inválidas, bloques que se cruzan y docentes con clase en otra sección a la misma hora; calcula horas pedagógicas por área. |
| Permisos por rol (RLS) | Funciones de Postgres calculan una vez qué secciones y estudiantes ve cada usuario en el año activo; las políticas de cada tabla las usan. |

---

## Tecnologías y lenguajes

| Área | Tecnología |
|---|---|
| Lenguajes | TypeScript, SQL (PL/pgSQL), CSS |
| Interfaz | React 18, React Router, Tailwind CSS, íconos Lucide |
| Gráficos | Recharts y SVG propio |
| Datos locales y sin conexión | Dexie (IndexedDB), vite-plugin-pwa (Workbox) |
| Servidor | Supabase: Postgres con RLS, Auth, Storage y Edge Functions (Deno) |
| Documentos | ExcelJS y SheetJS (Excel), jsPDF y jsPDF-AutoTable (PDF) |
| QR | qrcode (generar) y jsQR (leer con la cámara) |
| Compilación | Vite 5, TypeScript 5.6 |
| Pruebas | Vitest, PGlite (Postgres en memoria), fake-indexeddb |
| Integración continua | GitHub Actions |
| Tipografía | Inter y Plus Jakarta Sans |

---

## Descargar y usar

### Probar la demostración

La demostración es gratuita y sirve para conocer y evaluar el sistema con datos de ejemplo. Usarlo con datos reales
de un colegio requiere una [licencia comercial](#licencia).

1. Descargue `colegio-conectado-demo-v1.0.0.zip` desde la [última versión](https://github.com/MiguelAngelQH/colegio-conectado/releases/latest).
2. Descomprímalo y sirva la carpeta con cualquier servidor estático. Por ejemplo, con Node.js instalado:
   ```bash
   npx serve colegio-conectado-demo
   ```
   o con Python:
   ```bash
   python -m http.server 8080 --directory colegio-conectado-demo
   ```
3. Abra la dirección que indica el servidor y elija una de las cuentas de **Modo demostración**. Todas usan la
   contraseña `Colegio2026`.

La demostración guarda datos de ejemplo solo en el navegador; no necesita servidor ni internet después de abrirla
por primera vez. Abrir `index.html` con doble clic no funciona: el navegador exige un servidor para la app sin
conexión.

> La versión para Android está en preparación y todavía no se distribuye.

### Atajos

| Atajo | Acción |
|---|---|
| `Ctrl + K` | Abrir el buscador de páginas y estudiantes |
| `Esc` | Cerrar ventanas, el buscador y el menú de la cuenta |
| `Flechas` y `Enter` | Moverse y abrir en el buscador |

---

## Compilar desde el código

> Compilar, modificar o instalar el sistema requiere una [licencia comercial](#licencia). Esta sección es para
> quienes ya la tienen.

Requisitos: Node.js 20 o superior.

```bash
git clone https://github.com/MiguelAngelQH/colegio-conectado.git
cd colegio-conectado/app
npm install
npm run dev:demo     # demostración en http://localhost:5173 con datos de ejemplo
```

| Comando (dentro de `app/`) | Para qué |
|---|---|
| `npm run dev` | Desarrollo. Sin variables de Supabase entra en modo demostración. |
| `npm run dev:demo` | Desarrollo con la demostración. |
| `npm test` | Todas las pruebas. |
| `npm run typecheck` | Revisión de tipos. |
| `npm run build:demo` | Versión de demostración lista para publicar (`app/dist`). |
| `npm run build` | Versión real; exige `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` en `app/.env`. |
| `npm run preview` | Sirve la última compilación para probarla. |

---

## Puesta en producción

> La puesta en producción para un colegio se hace con una [licencia comercial](#licencia).

1. **Supabase.** Cree un proyecto (región São Paulo, la más cercana al Perú). En *Authentication → Sign In / Providers*
   desactive **Allow new users to sign up**: las cuentas las crea la dirección. Desde la carpeta del repositorio:
   ```bash
   npx supabase@2.122.1 login
   npx supabase@2.122.1 link --project-ref <ref-del-proyecto>
   npx supabase@2.122.1 db push
   npx supabase@2.122.1 functions deploy crear-usuario --use-api
   npx supabase@2.122.1 functions deploy gestionar-cuenta --use-api
   npx supabase@2.122.1 functions deploy acceso-por-correo --use-api
   ```
2. **Primer director.** En *Authentication → Users → Add user* cree un usuario con correo `<DNI>@dni.colegio.invalid`
   (dominio reservado que nunca recibe correos), una contraseña y **Auto Confirm User**. Luego, en el *SQL Editor*:
   ```sql
   insert into colegio (id, colegio_id, nombre, codigo_modular, ugel)
     values ('<uuid>', '<uuid>', 'I.E. ...', '0000000', 'UGEL ...');
   insert into usuario (id, colegio_id, nombres, apellidos, dni, email, roles)
     values ('<id-de-auth>', '<uuid>', 'Nombre', 'Apellidos', '<DNI>', null, '{director}');
   ```
   El director ingresa con su DNI y crea el resto de cuentas desde la app. La cuenta de la UGEL se crea igual, con
   el rol `{ugel}`.
3. **Web.** Copie `app/.env.example` a `app/.env` y complete `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY` (la
   clave publicable, nunca la secreta). Ejecute `npm run build` y publique `app/dist` en un hosting estático con
   HTTPS, necesario para la cámara.

El catálogo de competencias del CNEB se regenera con `node app/scripts/generar-cneb.mjs`.

---

## Estructura del proyecto

```text
colegio-conectado/
├── app/                        Aplicación web (PWA)
│   ├── public/                 Ícono y archivos estáticos
│   ├── scripts/                Generadores (catálogo CNEB, íconos)
│   ├── src/
│   │   ├── app/                Contexto de sesión, módulos por rol y menú
│   │   ├── data/               Catálogo CNEB y datos de la demostración
│   │   ├── datos/              Consultas y acciones: notas, asistencia, Excel, PDF, cuentas
│   │   ├── db/                 Base local (Dexie), tipos de cada tabla y repositorio
│   │   ├── dominio/            Reglas puras: notas, QR, horario, calendario, promoción, asistente
│   │   ├── paginas/            Pantallas por módulo (asistencia, notas, tutoría, paneles...)
│   │   ├── sync/               Motor de sincronización y transportes (Supabase y demo)
│   │   └── ui/                 Componentes compartidos: marco, menú, gráficos, ventanas, tema
│   ├── tests/                  Pruebas con Vitest
│   └── android/                Proyecto Android (Capacitor), aún no distribuido
├── supabase/
│   ├── migrations/             Esquema, permisos por rol (RLS), auditoría y funciones SQL
│   └── functions/              Edge Functions para cuentas y accesos
├── docs/screenshots/           Capturas de este README
└── .github/workflows/          Integración continua
```

---

## Tests

```bash
cd app
npm test
```

Son 194 pruebas en 23 archivos que corren en cada cambio con GitHub Actions.

| Área | Qué cubren |
|---|---|
| Dominio | Cálculo de logros por capacidad, listas de cotejo, promoción y recuperación, paso de año, calendario y feriados, horario, asistente "Tu día" |
| QR y asistencia | Firma por ventanas de 15 s, código de 6 dígitos, validez del código y marcas por revisar |
| Sincronización | Cola de cambios, reintentos, fusión por campo y descarga incremental |
| SQL (PGlite) | Migraciones reales en un Postgres en memoria: permisos por rol, acceso por año activo, privacidad de mensajes e informes, año cerrado y auditoría |
| Documentos | Registro auxiliar y de asistencia en el formato del colegio, exportación al SIAGIE, paquete de respaldo |
| Demostración | Ingreso con las cuentas de prueba y cierre del año sobre los datos de ejemplo |

---

## Licencia

**Software propietario. Copyright (c) 2026 ZAYNØK. Todos los derechos reservados.**

| Se permite | No se permite sin licencia comercial |
|---|---|
| Descargar y usar la demostración de las Releases para conocer el sistema | Copiar, modificar o crear versiones derivadas del código |
| Ver el código en este repositorio como consulta | Instalar u operar el sistema con datos reales de un colegio |
| | Distribuir, vender u ofrecer el sistema como servicio |

Para adquirir una licencia para su colegio o institución, contacte al autor desde su perfil de
[GitHub](https://github.com/MiguelAngelQH). El texto completo está en [LICENSE](LICENSE).

---

## Créditos y licencias de terceros

| Proyecto | Licencia |
|---|---|
| [React](https://react.dev) y React DOM | MIT |
| [React Router](https://reactrouter.com) | MIT |
| [Vite](https://vitejs.dev) y @vitejs/plugin-react | MIT |
| [vite-plugin-pwa](https://vite-pwa-org.netlify.app) y Workbox | MIT |
| [TypeScript](https://www.typescriptlang.org) | Apache-2.0 |
| [Tailwind CSS](https://tailwindcss.com), PostCSS y Autoprefixer | MIT |
| [Lucide](https://lucide.dev) | ISC |
| [Dexie.js](https://dexie.org) y dexie-react-hooks | Apache-2.0 |
| [Supabase JS](https://github.com/supabase/supabase-js) | MIT |
| [Recharts](https://recharts.org) | MIT |
| [ExcelJS](https://github.com/exceljs/exceljs) | MIT |
| [SheetJS Community Edition](https://sheetjs.com) | Apache-2.0 |
| [jsPDF](https://github.com/parallax/jsPDF) y jsPDF-AutoTable | MIT |
| [node-qrcode](https://github.com/soldair/node-qrcode) | MIT |
| [jsQR](https://github.com/cozmo/jsQR) | Apache-2.0 |
| [Capacitor](https://capacitorjs.com) | MIT |
| [Vitest](https://vitest.dev) | MIT |
| [PGlite](https://pglite.dev) | Apache-2.0 |
| [fake-indexeddb](https://github.com/dumbmatter/fakeIndexedDB) | Apache-2.0 |
| [Inter](https://rsms.me/inter/) y [Plus Jakarta Sans](https://github.com/tokotype/PlusJakartaSans) (vía Fontsource) | SIL Open Font License 1.1 |

El catálogo de competencias y capacidades proviene del Currículo Nacional de la Educación Básica (CNEB) del
Ministerio de Educación del Perú. Las reglas de evaluación y promoción siguen la RVM N.° 094-2020-MINEDU.

---

<div align="center">

Creado por **ZAYNØK**

</div>
