# privacy-policies

Políticas de privacidad centralizadas de los juegos y aplicaciones Android de **AbalamAdriel** publicados en Google Play.

**Sitio publicado:** <https://abalamadriel.github.io/privacy-policies/>

---

## Objetivo

Este repositorio aloja en un único lugar las políticas de privacidad de todos los juegos y aplicaciones de AbalamAdriel. Cada aplicación tiene su propia página, con una URL estable que se introduce en Google Play Console (*Contenido de la aplicación → Política de privacidad*).

Principios:

- **Una carpeta por aplicación.** Añadir un juego nuevo no exige tocar las políticas existentes.
- **Estilos compartidos.** Todas las páginas usan la misma hoja de estilos, así el diseño se mantiene en un solo archivo.
- **Sin dependencias.** HTML5 y CSS3 nativos. Sin frameworks, sin JavaScript y sin paso de compilación.
- **Contenido verificado.** Ninguna política se publica con información inventada o sin confirmar.

## Estructura de directorios

```text
privacy-policies/
│
├── README.md              ← esta documentación
├── index.html             ← directorio principal (centro de privacidad)
│
├── assets/
│   └── styles.css         ← estilos globales compartidos por todas las páginas
│
├── shapematch/
│   └── index.html         ← política de ShapeMatch (publicada)
│
├── nonogramas/
│   └── index.html         ← política de Nonogramas (publicada)
│
├── lumomaze/
│   └── index.html         ← política de Lumo: Laberintos de Luz (publicada)
│
├── mathquest/
│   └── index.html         ← política de MathQuest, español e inglés (publicada)
│
└── nuevo-juego/
    └── index.html         ← espacio reservado para el próximo juego
```

Cada carpeta de aplicación contiene un único `index.html`. GitHub Pages sirve ese archivo en la URL de la carpeta:

| Página | URL |
| --- | --- |
| Directorio | `https://abalamadriel.github.io/privacy-policies/` |
| ShapeMatch | `https://abalamadriel.github.io/privacy-policies/shapematch/` |
| Nonogramas | `https://abalamadriel.github.io/privacy-policies/nonogramas/` |
| Lumo: Laberintos de Luz | `https://abalamadriel.github.io/privacy-policies/lumomaze/` |
| MathQuest | `https://abalamadriel.github.io/privacy-policies/mathquest/` |
| Nuevo juego | `https://abalamadriel.github.io/privacy-policies/nuevo-juego/` |

## Tecnologías utilizadas

- **HTML5 semántico:** `header`, `nav`, `main`, `article`, `section`, `footer`, con atributos ARIA donde aportan accesibilidad.
- **CSS3 nativo:** variables CSS, Grid, Flexbox y media queries. Sin preprocesadores ni frameworks.
- **GitHub Pages:** alojamiento estático gratuito, servido directamente desde la rama `main`.

## Funcionamiento de GitHub Pages

GitHub Pages publica el contenido de la rama `main` (carpeta raíz `/`) como un sitio estático en:

```
https://abalamadriel.github.io/privacy-policies/
```

Como el sitio vive en el subdirectorio `/privacy-policies/`, **todas las rutas internas son relativas**:

- Desde `index.html` (raíz): `assets/styles.css`, `shapematch/`
- Desde una carpeta de aplicación: `../assets/styles.css`, `../`

No uses rutas absolutas que empiecen por `/` (por ejemplo `/assets/styles.css`), porque apuntarían a `abalamadriel.github.io/assets/…` y no funcionarían.

**Configuración (una sola vez):**

1. En GitHub, abre el repositorio → **Settings** → **Pages**.
2. En **Build and deployment → Source**, elige **Deploy from a branch**.
3. En **Branch**, elige **`main`** y la carpeta **`/ (root)`**, y pulsa **Save**.
4. Espera a que termine la acción **pages build and deployment** (pestaña **Actions**). La URL aparecerá en la parte superior de **Settings → Pages**.

Cada `git push` a `main` vuelve a publicar el sitio automáticamente en uno o dos minutos.

## Cómo agregar una nueva política

1. **Crea la carpeta** del juego siguiendo la [convención de nombres](#convención-para-nombrar-las-carpetas). Por ejemplo: `mi-juego/`.
2. **Crea `mi-juego/index.html`.** Copia como base `shapematch/index.html` o `nuevo-juego/index.html` y ajusta:
   - `<title>`, `<meta name="description">` y `<link rel="canonical">` con la URL definitiva.
   - El nombre de la aplicación en el encabezado y en `.policy-meta`.
   - La fecha de última actualización: `<li>Última actualización: <time datetime="2026-01-31">31 de enero de 2026</time></li>`.
   - La insignia de estado: `badge--ok` (Publicada), `badge--pending` (Migración pendiente) o `badge--draft` (En preparación).
3. **Escribe el contenido** dentro de un contenedor `<div class="prose"> … </div>`, usando `<h2>`, `<h3>`, `<p>`, `<ul>` y `<table>`. Los estilos ya están definidos en `assets/styles.css`.
4. **Cuando la política esté publicada**, cambia `<meta name="robots">` a `index, follow` y elimina el bloque `.notice` de aviso.
5. **Añade una tarjeta** en `index.html` dentro de `<ul class="card-grid">`, copiando una tarjeta existente y cambiando el nombre, la descripción, la insignia y el enlace (`mi-juego/`).
6. **Comprueba localmente** abriendo `index.html` en el navegador y siguiendo todos los enlaces.
7. **Haz commit y push** a `main`:

   ```bash
   git add mi-juego/ index.html
   git commit -m "Añade política de privacidad de Mi Juego"
   git push origin main
   ```

8. **Verifica** la URL publicada y luego cópiala en Google Play Console.

No es necesario modificar ninguna otra política ni la hoja de estilos.

## Reglas para mantener las políticas actualizadas

- **Solo información verificada.** Cada política debe describir con exactitud lo que hace la versión publicada de la app: datos recogidos, SDK de terceros (anuncios, analíticas, servicios de Google Play, etc.), permisos y contacto.
- **Coherencia con Google Play.** El contenido debe coincidir con la sección *Seguridad de los datos* de la ficha de la app en Play Console.
- **Revisa la política en cada actualización** que añada o quite SDK, permisos o funciones que traten datos.
- **Actualiza la fecha** de “Última actualización” cada vez que cambie el contenido.
- **No cambies la URL** de una política publicada: Google Play y los usuarios dependen de ella. Si cambiara, actualízala también en Play Console.
- **Nunca enlaces en Google Play una página en estado “Migración pendiente” o “En preparación”.** Solo las páginas marcadas como **Publicada** son políticas vigentes.
- **Commits descriptivos**, uno por cambio de política (por ejemplo: `Actualiza política de ShapeMatch: añade SDK de anuncios`). El historial de Git sirve como registro de versiones.

## Convención para nombrar las carpetas

- Solo **minúsculas**, números y **guiones** (`-`). Sin espacios, tildes, `ñ`, mayúsculas ni guiones bajos.
- Usa el nombre comercial del juego simplificado: `ShapeMatch` → `shapematch`, `Mi Juego Épico` → `mi-juego-epico`.
- El nombre de la carpeta forma parte de la URL pública: elígelo una vez y no lo cambies después de publicar.
- `assets/` está reservada para recursos compartidos y no debe usarse como nombre de aplicación.

## Estado actual

| Aplicación | Carpeta | Estado |
| --- | --- | --- |
| ShapeMatch | `shapematch/` | Publicada. Texto migrado sin cambios desde [privacy-policy-shapematch](https://github.com/AbalamAdriel/privacy-policy-shapematch) (última actualización: 1 de abril de 2026). Paquete: `com.DanVaz.ShapeMatch`. |
| Nonogramas | `nonogramas/` | Publicada (última actualización: 16 de diciembre de 2026). Identificador: `com.DanVaz.Nonogramas`. |
| Lumo: Laberintos de Luz | `lumomaze/` | Publicada (última actualización: 29 de diciembre de 2026). No recopila datos; en Seguridad de los datos de Play Console se responde «No». |
| MathQuest | `mathquest/` | Publicada en español e inglés (última actualización: 30 de diciembre de 2026). Paquete: `com.solsticegame.mathquest`. Juego dirigido también a niños. |
| Nuevo juego | `nuevo-juego/` | En preparación: la política se redactará con información verificada antes del lanzamiento. |
