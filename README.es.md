[Read in English](README.md)

# Megadictos (2007-2027)

[![Estado de despliegue en GitHub Pages](https://img.shields.io/github/deployments/megadictos/megadictos.github.io/github-pages?label=GitHub%20Pages&logo=github&color=C2CCAF&labelColor=000000)](https://megadictos.github.io/)
![XHTML 1.0](https://img.shields.io/badge/XHTML-1.0-1F1A17?logo=html5&logoColor=C2CCAF&labelColor=000000)
![CSS](https://img.shields.io/badge/CSS-2.1%20%2F%20Moderno-1F1A17?logo=css3&logoColor=C2CCAF&labelColor=000000)
![JavaScript](https://img.shields.io/badge/JavaScript-Archivo%202007-1F1A17?logo=javascript&logoColor=C2CCAF&labelColor=000000)
[![Licencia](https://img.shields.io/badge/Licencia-CC%20BY--NC--SA%202.5%20AR%20%2B%20MIT-C2CCAF?labelColor=000000)](LICENSE)

Archivo de ediciones 001 a 009 conmemorativo por los **20 años** de **Megadictos**, revista tecnológica cubana independiente (*e-zine*) fundada en noviembre de 2007 por estudiantes de ciencias de la computación, informática y diseño gráfico de distintas universidades del país.

## Contexto histórico

Entre 2007 y 2008 el acceso popular a Internet en Cuba era prácticamente nulo, antes de la consolidación de redes comunitarias como [SNET](https://en.wikipedia.org/wiki/Internet_in_Cuba#SNET) y [El Paquete Semanal](https://en.wikipedia.org/wiki/El_Paquete_Semanal). Para cubrir ese vacío informativo sobre tecnología y videojuegos, Megadictos retomó el modelo de distribución *offline* de los *e-zines* de los años ochenta y noventa: paquetes HTML estáticos y autónomos que circulaban en memorias USB, CDs, redes universitarias, intranets nacionales (`Infomed`, `rbol.org`, `BlackFenix`) y correo electrónico (`WWWoverSMTP`).

La publicación creció hasta alcanzar a **miles de suscriptores**, combinando artículos de informática, software libre y GNU/Linux (con vínculos hacia proyectos como `UXI` de la UCI), programación y videojuegos de PC (`StarCraft` y la `ADEC`). Gran parte de aquellos archivos nunca se indexó en la web abierta; incluso décadas después de sus lanzamientos, la revista se mantiene viva en la memoria de muchos de quienes colaboraron o la leyeron.

## Ediciones

> Las ediciones originales (`001`-`009`) conservan su maquetación de 2007-2008 en `XHTML 1.0 Frameset`, anterior al diseño *responsive*. Para verlas cómodamente se recomienda abrirlas en una pantalla grande o en una tablet.

| # | Publicación | Contenido destacado | Enlace |
| :--- | :--- | :--- | :--- |
| `001` | 16 nov 2007 | Passwords y passphrases, `hxExeBinder`, StarCraft WCG 2007, Tim Berners-Lee | [megadictos.html](issues/megadictos001/megadictos.html) |
| `002` | 30 nov 2007 | ¿Qué es Linux?, CMS, Drag & drop en Flash, Linus Torvalds, Jimmy Wales | [megadictos.html](issues/megadictos002/megadictos.html) |
| `003` | 19 dic 2007 | Borrador de HTML 5, Final de la HSL, Richard Stallman, `FantasM@il` | [megadictos.html](issues/megadictos003/megadictos.html) |
| `004` | 31 dic 2007 | Infomed 2.0, Google upgrade, Simuladores Hacker, Pedro Urra González | [megadictos.html](issues/megadictos004/megadictos.html) |
| `005` | 18 ene 2008 | Guerra de los Navegadores, Windows Vienna/7, Gusano de Morris, `TopImage` | [megadictos.html](issues/megadictos005/megadictos.html) |
| `006` | 07 feb 2008 | Multiefecto YouTube, Constructores en C#, Ordenación $n^2$, Tetris, `PlusRename` | [megadictos.html](issues/megadictos006/megadictos.html) |
| `007` | 26 feb 2008 | Manifiesto de Megadictos, Trasteando Wikipedia, PHP, QuickSort, Grace Hopper | [megadictos.html](issues/megadictos007/megadictos.html) |
| `008` | 01 abr 2008 | Cacharreando Windows, StarCraft (ADEC), Tendencias 2008, `Web Sharingan 1.0` | [megadictos.html](issues/megadictos008/megadictos.html) |
| `009` | 17 abr 2008 | MegaComunidad, Liga EnBitArte, Tienda ComePCs, `thenonamemagazine 804` | [megadictos.html](issues/megadictos009/megadictos.html) |

## Estructura del repositorio

```text
.
├── index.html      # Portada monolítica para GitHub Pages (en español, sin JS)
├── style.css       # Hoja de estilos única heredada del diseño original
├── assets/         # Logotipo, mascota e iconos compartidos de la portada
├── issues/         # Ediciones preservadas (megadictos001-megadictos009)
├── .nojekyll       # Permite que GitHub Pages sirva _files, _imgs y _xtras
├── LICENSE         # Doble licencia: CC BY-NC-SA 2.5 AR (contenido) + MIT (código)
├── README.md
└── README.es.md
```

## Equipo y colaboradores

- **Equipo de desarrollo:** `ZorphDark`, `Krlo`, `charlie_mtp`, `Josh`, `EliuX`, `DarKOol`
- **Diseño:** `Adrián`
- **Autores y suplementos:** `TWiN`, `h0aX`, `BlueXaber`, `Raciel`, `Mandx`, `PsyGen`, `Nestrich`, `Ian Pedro (MiDNiGhT_LorD)`, `Crab`, `Gorum`, `ReDHaT` y `ADEC`

## Licencia

Doble licencia detallada en [LICENSE](LICENSE):
- **Contenidos editoriales, ediciones e ilustraciones:** [Creative Commons BY-NC-SA 2.5 AR](https://creativecommons.org/licenses/by-nc-sa/2.5/ar/), conservando la licencia original de la revista.
- **Código HTML/CSS del portal y código fuente propio:** Licencia MIT.
