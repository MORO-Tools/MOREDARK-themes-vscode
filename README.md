# More Dark Themes

Temas oscuros para Visual Studio Code con efecto vidrio: capas translúcidas, bordes finos y colores con carácter. **18 temas** y una **paleta por defecto** que puedes usar para crear los tuyos.

![Versión](https://img.shields.io/visual-studio-marketplace/v/brothermoreno.more-dark-themes?style=flat-square&label=Marketplace&color=8b8df0) ![Instalaciones](https://img.shields.io/visual-studio-marketplace/i/brothermoreno.more-dark-themes?style=flat-square&color=8b8df0) ![Valoración](https://img.shields.io/visual-studio-marketplace/r/brothermoreno.more-dark-themes?style=flat-square&color=8b8df0)

## Captura

![More Dark Default](images/previews/default.png)

## Instalación

1. Abre VS Code y pulsa `Ctrl+Shift+X`.
2. Busca **More Dark Themes** e instala.
3. Pulsa `Ctrl+K Ctrl+T` y elige un tema de la lista.

También desde la terminal: `code --install-extension brothermoreno.more-dark-themes`

## Paleta por defecto

**More Default Palette** es la paleta base de la extensión: un violeta casi negro con colores vivos pero suaves, pensada para leer código muchas horas. Está organizada en **siete familias de color** (palabras clave, funciones, strings, clases y tipos, números, variables y built-ins). Lo que va junto lleva el mismo color: así un mismo nombre se ve igual en todas partes y el código se lee por grupos, no como un arcoíris. Es la que usa el tema **More Dark Default**.

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#17151f` | `23 21 31` | `252° 19% 10%` | ![](images/swatches/17151f.png) |
| Línea actual | `#24232c` | `36 35 44` | `247° 11% 15%` | ![](images/swatches/24232c.png) |
| Selección | `#39395d` | `57 57 93` | `240° 24% 29%` | ![](images/swatches/39395d.png) |
| Texto | `#f4f4f6` | `244 244 246` | `240° 10% 96%` | ![](images/swatches/f4f4f6.png) |
| Comentario | `#807ba4` | `128 123 164` | `247° 18% 56%` | ![](images/swatches/807ba4.png) |
| Acento | `#8b8df0` | `139 141 240` | `239° 77% 74%` | ![](images/swatches/8b8df0.png) |
| Palabras clave | `#b79cff` | `183 156 255` | `256° 100% 81%` | ![](images/swatches/b79cff.png) |
| Funciones y decoradores | `#6badf8` | `107 173 248` | `212° 91% 70%` | ![](images/swatches/6badf8.png) |
| Strings | `#7af5a8` | `122 245 168` | `142° 86% 72%` | ![](images/swatches/7af5a8.png) |
| Clases, tipos, módulos y self | `#ffe066` | `255 224 102` | `48° 100% 70%` | ![](images/swatches/ffe066.png) |
| Números y constantes | `#ffa66b` | `255 166 107` | `24° 100% 71%` | ![](images/swatches/ffa66b.png) |
| Variables, atributos y etiquetas | `#ff6fb5` | `255 111 181` | `331° 100% 72%` | ![](images/swatches/ff6fb5.png) |
| Built-ins y operadores | `#52e5e7` | `82 229 231` | `181° 76% 61%` | ![](images/swatches/52e5e7.png) |

### Úsala en tus propios temas

La paleta está en la carpeta [`palette/`](palette) del repositorio, en dos formatos:

- `palette/more-palette.json`: nombre de cada color y su valor hex.
- `palette/more-palette.css`: variables CSS, por ejemplo `--more-purple`.

Copia los valores a tu tema y listo. Los temas de esta extensión están en `themes/` y puedes abrirlos como ejemplo de cómo asignar cada color.

## Cómo se arman los temas

El color del código sale de dos capas: el lenguaje reparte etiquetas llamadas *scopes* (por ejemplo `variable.language.self`) y, si hay un servidor de lenguaje como Pylance o el de TypeScript, además emite *tokens semánticos* que identifican cada símbolo (variable, parámetro, clase, módulo...). El tema asigna colores a las dos capas, y las dos usan **las mismas siete familias**, así un mismo símbolo siempre sale del mismo color sin importar en qué parte de la línea esté.

| Familia | Qué incluye | Ejemplos |
|:--------|:------------|:---------|
| Palabras clave | Control de flujo, declaraciones, operadores en palabras | `if`, `for`, `class`, `def`, `import`, `and`, `in` |
| Funciones | Definiciones, llamadas, métodos y decoradores | `load_settings()`, `.get()`, `@dataclass` |
| Strings | Textos, f-strings y plantillas | `"perfil"`, `f"{x}"` |
| Clases, tipos, módulos y self | Nombres de tipos, módulos y la instancia actual (en cursiva) | `App`, `float`, `sys`, `self`, `this` |
| Números y constantes | Números, `True`/`None`, constantes en MAYÚSCULAS, atributos HTML | `1150`, `AUTO_LIGHT`, `href` |
| Variables, atributos y etiquetas | Variables, propiedades, parámetros (en cursiva), claves JSON y etiquetas HTML | `st`, `.cam_index`, `<div>` |
| Built-ins y operadores | Funciones nativas, operadores y escapes | `print`, `len`, `=`, `==`, `\n` |

El resaltado semántico viene activado en los temas (`"semanticHighlighting": true`). Si prefieres solo la capa de scopes, desactívalo con `"editor.semanticHighlighting.enabled": false`.

### Ver el scope de cualquier texto

Abre la paleta de comandos (`Ctrl+Shift+P`) y ejecuta **Developer: Inspect Editor Tokens and Scopes**. Al hacer clic sobre un texto te muestra su scope, su token semántico y qué regla del tema le dio el color.

### Cambiar un color a tu gusto

Sin tocar el tema, puedes sobrescribir un color en tu `settings.json`:

```json
"editor.tokenColorCustomizations": {
  "[More Dark Default]": {
    "textMateRules": [
      { "scope": "variable.language.special.self.python", "settings": { "foreground": "#ff9aa2" } }
    ]
  }
}
```

Más información en la [guía de resaltado de sintaxis](https://code.visualstudio.com/api/language-extensions/syntax-highlight-guide) y la [guía de resaltado semántico](https://code.visualstudio.com/api/language-extensions/semantic-highlight-guide).

## Temas

- [More Dark Default](#more-dark-default)
- [More Dark Navy Glass](#more-dark-navy-glass)
- [More Dark Graphite Glass](#more-dark-graphite-glass)
- [More Dark Lavender](#more-dark-lavender)
- [More Dark Aqua](#more-dark-aqua)
- [More Dark Grape](#more-dark-grape)
- [More Dark Emerald](#more-dark-emerald)
- [More Dark Clear](#more-dark-clear)
- [More Dark Terminal](#more-dark-terminal)
- [More Dark Midnight](#more-dark-midnight)
- [More Dark Ocean Mist](#more-dark-ocean-mist)
- [More Dark Copper](#more-dark-copper)
- [More Dark Deep Space](#more-dark-deep-space)
- [More Dark Paprika](#more-dark-paprika)
- [More Dark Neutral](#more-dark-neutral)
- [More Dark Charcoal](#more-dark-charcoal)
- [More Dark Ink](#more-dark-ink)
- [More Dark Wine](#more-dark-wine)

### More Dark Default

La paleta de referencia: violeta casi negro con neón suave.

![More Dark Default](images/previews/default.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#17151f` | `23 21 31` | `252° 19% 10%` | ![](images/swatches/17151f.png) |
| Panel lateral | `#110f18` | `17 15 24` | `253° 23% 8%` | ![](images/swatches/110f18.png) |
| Texto | `#f4f4f6` | `244 244 246` | `240° 10% 96%` | ![](images/swatches/f4f4f6.png) |
| Comentarios | `#807ba4` | `128 123 164` | `247° 18% 56%` | ![](images/swatches/807ba4.png) |
| Acento | `#8b8df0` | `139 141 240` | `239° 77% 74%` | ![](images/swatches/8b8df0.png) |
| Palabras clave | `#b79cff` | `183 156 255` | `256° 100% 81%` | ![](images/swatches/b79cff.png) |
| Funciones y decoradores | `#6badf8` | `107 173 248` | `212° 91% 70%` | ![](images/swatches/6badf8.png) |
| Strings | `#7af5a8` | `122 245 168` | `142° 86% 72%` | ![](images/swatches/7af5a8.png) |
| Clases, tipos, módulos y self | `#ffe066` | `255 224 102` | `48° 100% 70%` | ![](images/swatches/ffe066.png) |
| Números y constantes | `#ffa66b` | `255 166 107` | `24° 100% 71%` | ![](images/swatches/ffa66b.png) |
| Variables, atributos y etiquetas | `#ff6fb5` | `255 111 181` | `331° 100% 72%` | ![](images/swatches/ff6fb5.png) |
| Built-ins y operadores | `#52e5e7` | `82 229 231` | `181° 76% 61%` | ![](images/swatches/52e5e7.png) |

### More Dark Navy Glass

Fondo azul grisáceo con acentos azul cielo y aqua.

![More Dark Navy Glass](images/previews/navy.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#23272e` | `35 39 46` | `218° 14% 16%` | ![](images/swatches/23272e.png) |
| Panel lateral | `#1c2027` | `28 32 39` | `218° 16% 13%` | ![](images/swatches/1c2027.png) |
| Texto | `#e6e9ec` | `230 233 236` | `210° 14% 91%` | ![](images/swatches/e6e9ec.png) |
| Comentarios | `#7f8b9b` | `127 139 155` | `214° 12% 55%` | ![](images/swatches/7f8b9b.png) |
| Acento | `#63D2FF` | `99 210 255` | `197° 100% 69%` | ![](images/swatches/63d2ff.png) |
| Palabras clave | `#c38aed` | `195 138 237` | `275° 73% 74%` | ![](images/swatches/c38aed.png) |
| Funciones y decoradores | `#8ab8ed` | `138 184 237` | `212° 73% 74%` | ![](images/swatches/8ab8ed.png) |
| Strings | `#8aeda7` | `138 237 167` | `138° 73% 74%` | ![](images/swatches/8aeda7.png) |
| Clases, tipos, módulos y self | `#edd98a` | `237 217 138` | `48° 73% 74%` | ![](images/swatches/edd98a.png) |
| Números y constantes | `#ffb38a` | `255 179 138` | `21° 100% 77%` | ![](images/swatches/ffb38a.png) |
| Variables, atributos y etiquetas | `#ed8a97` | `237 138 151` | `352° 73% 74%` | ![](images/swatches/ed8a97.png) |
| Built-ins y operadores | `#78D5D7` | `120 213 215` | `181° 54% 66%` | ![](images/swatches/78d5d7.png) |

### More Dark Graphite Glass

Grafito cálido con arena y verde ceniza.

![More Dark Graphite Glass](images/previews/graphite.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#34312d` | `52 49 45` | `34° 7% 19%` | ![](images/swatches/34312d.png) |
| Panel lateral | `#2b2926` | `43 41 38` | `36° 6% 16%` | ![](images/swatches/2b2926.png) |
| Texto | `#e7e6e1` | `231 230 225` | `50° 11% 89%` | ![](images/swatches/e7e6e1.png) |
| Comentarios | `#989388` | `152 147 136` | `41° 7% 56%` | ![](images/swatches/989388.png) |
| Acento | `#DCC48E` | `220 196 142` | `42° 53% 71%` | ![](images/swatches/dcc48e.png) |
| Palabras clave | `#c697e7` | `198 151 231` | `275° 62% 75%` | ![](images/swatches/c697e7.png) |
| Funciones y decoradores | `#97bce7` | `151 188 231` | `212° 62% 75%` | ![](images/swatches/97bce7.png) |
| Strings | `#97e7af` | `151 231 175` | `138° 62% 75%` | ![](images/swatches/97e7af.png) |
| Clases, tipos, módulos y self | `#e7d797` | `231 215 151` | `48° 62% 75%` | ![](images/swatches/e7d797.png) |
| Números y constantes | `#f2a07b` | `242 160 123` | `19° 82% 72%` | ![](images/swatches/f2a07b.png) |
| Variables, atributos y etiquetas | `#e797a2` | `231 151 162` | `352° 62% 75%` | ![](images/swatches/e797a2.png) |
| Built-ins y operadores | `#97e1e7` | `151 225 231` | `185° 62% 75%` | ![](images/swatches/97e1e7.png) |

### More Dark Lavender

Violeta muy oscuro con lavanda y glicina.

![More Dark Lavender](images/previews/lavender.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#1b1224` | `27 18 36` | `270° 33% 11%` | ![](images/swatches/1b1224.png) |
| Panel lateral | `#140d1b` | `20 13 27` | `270° 35% 8%` | ![](images/swatches/140d1b.png) |
| Texto | `#efeef1` | `239 238 241` | `260° 10% 94%` | ![](images/swatches/efeef1.png) |
| Comentarios | `#87769c` | `135 118 156` | `267° 16% 54%` | ![](images/swatches/87769c.png) |
| Acento | `#B298DC` | `178 152 220` | `263° 49% 73%` | ![](images/swatches/b298dc.png) |
| Palabras clave | `#c58df0` | `197 141 240` | `274° 77% 75%` | ![](images/swatches/c58df0.png) |
| Funciones y decoradores | `#9abfea` | `154 191 234` | `212° 66% 76%` | ![](images/swatches/9abfea.png) |
| Strings | `#b8e3c9` | `184 227 201` | `144° 43% 81%` | ![](images/swatches/b8e3c9.png) |
| Clases, tipos, módulos y self | `#eada9a` | `234 218 154` | `48° 66% 76%` | ![](images/swatches/eada9a.png) |
| Números y constantes | `#eab49a` | `234 180 154` | `20° 66% 76%` | ![](images/swatches/eab49a.png) |
| Variables, atributos y etiquetas | `#f29bbd` | `242 155 189` | `337° 77% 78%` | ![](images/swatches/f29bbd.png) |
| Built-ins y operadores | `#9ae5ea` | `154 229 234` | `184° 66% 76%` | ![](images/swatches/9ae5ea.png) |

### More Dark Aqua

Verde azulado profundo con aguamarina y menta.

![More Dark Aqua](images/previews/aqua.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#0f1f1e` | `15 31 30` | `176° 35% 9%` | ![](images/swatches/0f1f1e.png) |
| Panel lateral | `#0b1716` | `11 23 22` | `175° 35% 7%` | ![](images/swatches/0b1716.png) |
| Texto | `#e7edea` | `231 237 234` | `150° 14% 92%` | ![](images/swatches/e7edea.png) |
| Comentarios | `#6f9a92` | `111 154 146` | `169° 18% 52%` | ![](images/swatches/6f9a92.png) |
| Acento | `#A9FBD7` | `169 251 215` | `154° 91% 82%` | ![](images/swatches/a9fbd7.png) |
| Palabras clave | `#c997ed` | `201 151 237` | `275° 70% 76%` | ![](images/swatches/c997ed.png) |
| Funciones y decoradores | `#8fd3e8` | `143 211 232` | `194° 66% 74%` | ![](images/swatches/8fd3e8.png) |
| Strings | `#97edb1` | `151 237 177` | `138° 70% 76%` | ![](images/swatches/97edb1.png) |
| Clases, tipos, módulos y self | `#eddc97` | `237 220 151` | `48° 70% 76%` | ![](images/swatches/eddc97.png) |
| Números y constantes | `#edb397` | `237 179 151` | `20° 70% 76%` | ![](images/swatches/edb397.png) |
| Variables, atributos y etiquetas | `#ff9fa8` | `255 159 168` | `354° 100% 81%` | ![](images/swatches/ff9fa8.png) |
| Built-ins y operadores | `#97eddc` | `151 237 220` | `168° 70% 76%` | ![](images/swatches/97eddc.png) |

### More Dark Grape

Uva oscuro con coral, turquesa y ámbar.

![More Dark Grape](images/previews/grape.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#232230` | `35 34 48` | `244° 17% 16%` | ![](images/swatches/232230.png) |
| Panel lateral | `#1b1a26` | `27 26 38` | `245° 19% 13%` | ![](images/swatches/1b1a26.png) |
| Texto | `#f0efec` | `240 239 236` | `45° 12% 93%` | ![](images/swatches/f0efec.png) |
| Comentarios | `#87859f` | `135 133 159` | `245° 12% 57%` | ![](images/swatches/87859f.png) |
| Acento | `#FC7753` | `252 119 83` | `13° 97% 66%` | ![](images/swatches/fc7753.png) |
| Palabras clave | `#be7aef` | `190 122 239` | `275° 79% 71%` | ![](images/swatches/be7aef.png) |
| Funciones y decoradores | `#7ab1ef` | `122 177 239` | `212° 79% 71%` | ![](images/swatches/7ab1ef.png) |
| Strings | `#7aef9d` | `122 239 157` | `138° 79% 71%` | ![](images/swatches/7aef9d.png) |
| Clases, tipos, módulos y self | `#efd77a` | `239 215 122` | `48° 79% 71%` | ![](images/swatches/efd77a.png) |
| Números y constantes | `#efa17a` | `239 161 122` | `20° 79% 71%` | ![](images/swatches/efa17a.png) |
| Variables, atributos y etiquetas | `#ef7a8a` | `239 122 138` | `352° 79% 71%` | ![](images/swatches/ef7a8a.png) |
| Built-ins y operadores | `#66D7D1` | `102 215 209` | `177° 59% 62%` | ![](images/swatches/66d7d1.png) |

### More Dark Emerald

Esmeralda profundo con musgo y arena.

![More Dark Emerald](images/previews/emerald.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#062f2e` | `6 47 46` | `179° 77% 10%` | ![](images/swatches/062f2e.png) |
| Panel lateral | `#052625` | `5 38 37` | `178° 77% 8%` | ![](images/swatches/052625.png) |
| Texto | `#e9ede9` | `233 237 233` | `120° 10% 92%` | ![](images/swatches/e9ede9.png) |
| Comentarios | `#679692` | `103 150 146` | `175° 19% 50%` | ![](images/swatches/679692.png) |
| Acento | `#6BBF59` | `107 191 89` | `109° 44% 55%` | ![](images/swatches/6bbf59.png) |
| Palabras clave | `#b880e1` | `184 128 225` | `275° 62% 69%` | ![](images/swatches/b880e1.png) |
| Funciones y decoradores | `#6fa3dd` | `111 163 221` | `212° 62% 65%` | ![](images/swatches/6fa3dd.png) |
| Strings | `#6fdd90` | `111 221 144` | `138° 62% 65%` | ![](images/swatches/6fdd90.png) |
| Clases, tipos, módulos y self | `#ddc76f` | `221 199 111` | `48° 62% 65%` | ![](images/swatches/ddc76f.png) |
| Números y constantes | `#dd946f` | `221 148 111` | `20° 62% 65%` | ![](images/swatches/dd946f.png) |
| Variables, atributos y etiquetas | `#df7785` | `223 119 133` | `352° 62% 67%` | ![](images/swatches/df7785.png) |
| Built-ins y operadores | `#6fd6dd` | `111 214 221` | `184° 62% 65%` | ![](images/swatches/6fd6dd.png) |

### More Dark Clear

Fondos semitransparentes, pensados para usar con una extensión de vibrancy.

![More Dark Clear](images/previews/clear.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#23272e` | `35 39 46` | `218° 14% 16%` | ![](images/swatches/23272e.png) |
| Panel lateral | `#1c2027` | `28 32 39` | `218° 16% 13%` | ![](images/swatches/1c2027.png) |
| Texto | `#f0f2f4` | `240 242 244` | `210° 15% 95%` | ![](images/swatches/f0f2f4.png) |
| Comentarios | `#7f8da0` | `127 141 160` | `215° 15% 56%` | ![](images/swatches/7f8da0.png) |
| Acento | `#78D5D7` | `120 213 215` | `181° 54% 66%` | ![](images/swatches/78d5d7.png) |
| Palabras clave | `#c58ded` | `197 141 237` | `275° 73% 74%` | ![](images/swatches/c58ded.png) |
| Funciones y decoradores | `#63D2FF` | `99 210 255` | `197° 100% 69%` | ![](images/swatches/63d2ff.png) |
| Strings | `#8dedaa` | `141 237 170` | `138° 73% 74%` | ![](images/swatches/8dedaa.png) |
| Clases, tipos, módulos y self | `#edda8d` | `237 218 141` | `48° 73% 74%` | ![](images/swatches/edda8d.png) |
| Números y constantes | `#ffb38a` | `255 179 138` | `21° 100% 77%` | ![](images/swatches/ffb38a.png) |
| Variables, atributos y etiquetas | `#ed8d9a` | `237 141 154` | `352° 73% 74%` | ![](images/swatches/ed8d9a.png) |
| Built-ins y operadores | `#78D5D7` | `120 213 215` | `181° 54% 66%` | ![](images/swatches/78d5d7.png) |

### More Dark Terminal

Verde neón sobre negro, estilo pantalla de terminal.

![More Dark Terminal](images/previews/terminal.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#0b140f` | `11 20 15` | `147° 29% 6%` | ![](images/swatches/0b140f.png) |
| Panel lateral | `#08100b` | `8 16 11` | `142° 33% 5%` | ![](images/swatches/08100b.png) |
| Texto | `#d2dcd3` | `210 220 211` | `126° 13% 84%` | ![](images/swatches/d2dcd3.png) |
| Comentarios | `#60826a` | `96 130 106` | `138° 15% 44%` | ![](images/swatches/60826a.png) |
| Acento | `#39ff88` | `57 255 136` | `144° 100% 61%` | ![](images/swatches/39ff88.png) |
| Palabras clave | `#c792ea` | `199 146 234` | `276° 68% 75%` | ![](images/swatches/c792ea.png) |
| Funciones y decoradores | `#6ec1ff` | `110 193 255` | `206° 100% 72%` | ![](images/swatches/6ec1ff.png) |
| Strings | `#7cff9e` | `124 255 158` | `136° 100% 74%` | ![](images/swatches/7cff9e.png) |
| Clases, tipos, módulos y self | `#f7db69` | `247 219 105` | `48° 90% 69%` | ![](images/swatches/f7db69.png) |
| Números y constantes | `#f79969` | `247 153 105` | `20° 90% 69%` | ![](images/swatches/f79969.png) |
| Variables, atributos y etiquetas | `#ff6b6b` | `255 107 107` | `0° 100% 71%` | ![](images/swatches/ff6b6b.png) |
| Built-ins y operadores | `#5eead4` | `94 234 212` | `171° 77% 64%` | ![](images/swatches/5eead4.png) |

### More Dark Midnight

Azul medianoche con tonos pastel.

![More Dark Midnight](images/previews/midnight.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#0f111a` | `15 17 26` | `229° 27% 8%` | ![](images/swatches/0f111a.png) |
| Panel lateral | `#0a0c14` | `10 12 20` | `228° 33% 6%` | ![](images/swatches/0a0c14.png) |
| Texto | `#dddfe4` | `221 223 228` | `223° 11% 88%` | ![](images/swatches/dddfe4.png) |
| Comentarios | `#747792` | `116 119 146` | `234° 12% 51%` | ![](images/swatches/747792.png) |
| Acento | `#89b4fa` | `137 180 250` | `217° 92% 76%` | ![](images/swatches/89b4fa.png) |
| Palabras clave | `#cba6f7` | `203 166 247` | `267° 84% 81%` | ![](images/swatches/cba6f7.png) |
| Funciones y decoradores | `#89b4fa` | `137 180 250` | `217° 92% 76%` | ![](images/swatches/89b4fa.png) |
| Strings | `#a6e3a1` | `166 227 161` | `115° 54% 76%` | ![](images/swatches/a6e3a1.png) |
| Clases, tipos, módulos y self | `#f2df92` | `242 223 146` | `48° 79% 76%` | ![](images/swatches/f2df92.png) |
| Números y constantes | `#fab387` | `250 179 135` | `23° 92% 75%` | ![](images/swatches/fab387.png) |
| Variables, atributos y etiquetas | `#f38ba8` | `243 139 168` | `343° 81% 75%` | ![](images/swatches/f38ba8.png) |
| Built-ins y operadores | `#94e2d5` | `148 226 213` | `170° 57% 73%` | ![](images/swatches/94e2d5.png) |

### More Dark Ocean Mist

Azul pizarra con aguamarina y cian de neón.

![More Dark Ocean Mist](images/previews/oceanmist.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#131f27` | `19 31 39` | `204° 34% 11%` | ![](images/swatches/131f27.png) |
| Panel lateral | `#0e1920` | `14 25 32` | `203° 39% 9%` | ![](images/swatches/0e1920.png) |
| Texto | `#e9eeed` | `233 238 237` | `168° 13% 92%` | ![](images/swatches/e9eeed.png) |
| Comentarios | `#668792` | `102 135 146` | `195° 18% 49%` | ![](images/swatches/668792.png) |
| Acento | `#7CFFC4` | `124 255 196` | `153° 100% 74%` | ![](images/swatches/7cffc4.png) |
| Palabras clave | `#c883f9` | `200 131 249` | `275° 91% 75%` | ![](images/swatches/c883f9.png) |
| Funciones y decoradores | `#83baf9` | `131 186 249` | `212° 91% 75%` | ![](images/swatches/83baf9.png) |
| Strings | `#6ABEA7` | `106 190 167` | `164° 39% 58%` | ![](images/swatches/6abea7.png) |
| Clases, tipos, módulos y self | `#f9e283` | `249 226 131` | `48° 91% 75%` | ![](images/swatches/f9e283.png) |
| Números y constantes | `#f9ab83` | `249 171 131` | `20° 91% 75%` | ![](images/swatches/f9ab83.png) |
| Variables, atributos y etiquetas | `#ff7a8a` | `255 122 138` | `353° 100% 74%` | ![](images/swatches/ff7a8a.png) |
| Built-ins y operadores | `#83f2f9` | `131 242 249` | `184° 91% 75%` | ![](images/swatches/83f2f9.png) |

### More Dark Copper

Gris sombra con teal, cobre y arcilla.

![More Dark Copper](images/previews/copper.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#2e282a` | `46 40 42` | `340° 7% 17%` | ![](images/swatches/2e282a.png) |
| Panel lateral | `#241f21` | `36 31 33` | `336° 7% 13%` | ![](images/swatches/241f21.png) |
| Texto | `#eeeae9` | `238 234 233` | `12° 13% 92%` | ![](images/swatches/eeeae9.png) |
| Comentarios | `#988887` | `152 136 135` | `4° 8% 56%` | ![](images/swatches/988887.png) |
| Acento | `#17BEBB` | `23 190 187` | `179° 78% 42%` | ![](images/swatches/17bebb.png) |
| Palabras clave | `#c17df2` | `193 125 242` | `275° 82% 72%` | ![](images/swatches/c17df2.png) |
| Funciones y decoradores | `#6aa8f0` | `106 168 240` | `212° 82% 68%` | ![](images/swatches/6aa8f0.png) |
| Strings | `#6af092` | `106 240 146` | `138° 82% 68%` | ![](images/swatches/6af092.png) |
| Clases, tipos, módulos y self | `#f0d56a` | `240 213 106` | `48° 82% 68%` | ![](images/swatches/f0d56a.png) |
| Números y constantes | `#f0976a` | `240 151 106` | `20° 82% 68%` | ![](images/swatches/f0976a.png) |
| Variables, atributos y etiquetas | `#f06a7c` | `240 106 124` | `352° 82% 68%` | ![](images/swatches/f06a7c.png) |
| Built-ins y operadores | `#2fd6d2` | `47 214 210` | `179° 67% 51%` | ![](images/swatches/2fd6d2.png) |

### More Dark Deep Space

Azul espacio con verde té y rojo vino.

![More Dark Deep Space](images/previews/deepspace.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#1c3144` | `28 49 68` | `208° 42% 19%` | ![](images/swatches/1c3144.png) |
| Panel lateral | `#15263a` | `21 38 58` | `212° 47% 15%` | ![](images/swatches/15263a.png) |
| Texto | `#e9ece6` | `233 236 230` | `90° 14% 91%` | ![](images/swatches/e9ece6.png) |
| Comentarios | `#8198a4` | `129 152 164` | `201° 16% 57%` | ![](images/swatches/8198a4.png) |
| Acento | `#C3D898` | `195 216 152` | `80° 45% 72%` | ![](images/swatches/c3d898.png) |
| Palabras clave | `#be88e3` | `190 136 227` | `276° 62% 71%` | ![](images/swatches/be88e3.png) |
| Funciones y decoradores | `#80aee1` | `128 174 225` | `212° 62% 69%` | ![](images/swatches/80aee1.png) |
| Strings | `#80e19d` | `128 225 157` | `138° 62% 69%` | ![](images/swatches/80e19d.png) |
| Clases, tipos, módulos y self | `#e1ce80` | `225 206 128` | `48° 62% 69%` | ![](images/swatches/e1ce80.png) |
| Números y constantes | `#e1a180` | `225 161 128` | `20° 62% 69%` | ![](images/swatches/e1a180.png) |
| Variables, atributos y etiquetas | `#f27d8b` | `242 125 139` | `353° 82% 72%` | ![](images/swatches/f27d8b.png) |
| Built-ins y operadores | `#8fd0c0` | `143 208 192` | `165° 41% 69%` | ![](images/swatches/8fd0c0.png) |

### More Dark Paprika

Carbón con paprika naranja y turquesa.

![More Dark Paprika](images/previews/paprika.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#252422` | `37 36 34` | `40° 4% 14%` | ![](images/swatches/252422.png) |
| Panel lateral | `#1b1a19` | `27 26 25` | `30° 4% 10%` | ![](images/swatches/1b1a19.png) |
| Texto | `#f9f9f8` | `249 249 248` | `60° 8% 97%` | ![](images/swatches/f9f9f8.png) |
| Comentarios | `#8d877c` | `141 135 124` | `39° 7% 52%` | ![](images/swatches/8d877c.png) |
| Acento | `#EB5E28` | `235 94 40` | `17° 83% 54%` | ![](images/swatches/eb5e28.png) |
| Palabras clave | `#bc76ee` | `188 118 238` | `275° 78% 70%` | ![](images/swatches/bc76ee.png) |
| Funciones y decoradores | `#5b9eeb` | `91 158 235` | `212° 78% 64%` | ![](images/swatches/5b9eeb.png) |
| Strings | `#5beb86` | `91 235 134` | `138° 78% 64%` | ![](images/swatches/5beb86.png) |
| Clases, tipos, módulos y self | `#ff9d6c` | `255 157 108` | `20° 100% 71%` | ![](images/swatches/ff9d6c.png) |
| Números y constantes | `#f4b942` | `244 185 66` | `40° 89% 61%` | ![](images/swatches/f4b942.png) |
| Variables, atributos y etiquetas | `#ff6b4a` | `255 107 74` | `11° 100% 65%` | ![](images/swatches/ff6b4a.png) |
| Built-ins y operadores | `#3ec9b6` | `62 201 182` | `172° 56% 52%` | ![](images/swatches/3ec9b6.png) |

### More Dark Neutral

Grises neutros con coral cálido.

![More Dark Neutral](images/previews/neutral.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#191919` | `25 25 25` | `0° 0% 10%` | ![](images/swatches/191919.png) |
| Panel lateral | `#202020` | `32 32 32` | `0° 0% 13%` | ![](images/swatches/202020.png) |
| Texto | `#F0EFED` | `240 239 237` | `40° 9% 94%` | ![](images/swatches/f0efed.png) |
| Comentarios | `#9a968f` | `154 150 143` | `38° 5% 58%` | ![](images/swatches/9a968f.png) |
| Acento | `#ff8a5b` | `255 138 91` | `17° 100% 68%` | ![](images/swatches/ff8a5b.png) |
| Palabras clave | `#c77efb` | `199 126 251` | `275° 94% 74%` | ![](images/swatches/c77efb.png) |
| Funciones y decoradores | `#7cc4ff` | `124 196 255` | `207° 100% 74%` | ![](images/swatches/7cc4ff.png) |
| Strings | `#7efba4` | `126 251 164` | `138° 94% 74%` | ![](images/swatches/7efba4.png) |
| Clases, tipos, módulos y self | `#fbe27e` | `251 226 126` | `48° 94% 74%` | ![](images/swatches/fbe27e.png) |
| Números y constantes | `#fba87e` | `251 168 126` | `20° 94% 74%` | ![](images/swatches/fba87e.png) |
| Variables, atributos y etiquetas | `#ff7a8a` | `255 122 138` | `353° 100% 74%` | ![](images/swatches/ff7a8a.png) |
| Built-ins y operadores | `#7ef3fb` | `126 243 251` | `184° 94% 74%` | ![](images/swatches/7ef3fb.png) |

### More Dark Charcoal

Gris carbón con verde lima, rosa y celeste.

![More Dark Charcoal](images/previews/charcoal.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#222222` | `34 34 34` | `0° 0% 13%` | ![](images/swatches/222222.png) |
| Panel lateral | `#1a1a1a` | `26 26 26` | `0° 0% 10%` | ![](images/swatches/1a1a1a.png) |
| Texto | `#ededed` | `237 237 237` | `0° 0% 93%` | ![](images/swatches/ededed.png) |
| Comentarios | `#8a8a8a` | `138 138 138` | `0° 0% 54%` | ![](images/swatches/8a8a8a.png) |
| Acento | `#a3f55c` | `163 245 92` | `92° 88% 66%` | ![](images/swatches/a3f55c.png) |
| Palabras clave | `#bc65fb` | `188 101 251` | `275° 95% 69%` | ![](images/swatches/bc65fb.png) |
| Funciones y decoradores | `#5cd6ff` | `92 214 255` | `195° 100% 68%` | ![](images/swatches/5cd6ff.png) |
| Strings | `#65fb92` | `101 251 146` | `138° 95% 69%` | ![](images/swatches/65fb92.png) |
| Clases, tipos, módulos y self | `#ffd166` | `255 209 102` | `42° 100% 70%` | ![](images/swatches/ffd166.png) |
| Números y constantes | `#ff9f5c` | `255 159 92` | `25° 100% 68%` | ![](images/swatches/ff9f5c.png) |
| Variables, atributos y etiquetas | `#ff6b8a` | `255 107 138` | `347° 100% 71%` | ![](images/swatches/ff6b8a.png) |
| Built-ins y operadores | `#65fbf1` | `101 251 241` | `176° 95% 69%` | ![](images/swatches/65fbf1.png) |

### More Dark Ink

Índigo profundo con violeta eléctrico, cian y rosa.

![More Dark Ink](images/previews/ink.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#16122b` | `22 18 43` | `250° 41% 12%` | ![](images/swatches/16122b.png) |
| Panel lateral | `#100d22` | `16 13 34` | `249° 45% 9%` | ![](images/swatches/100d22.png) |
| Texto | `#f3f2f5` | `243 242 245` | `260° 13% 95%` | ![](images/swatches/f3f2f5.png) |
| Comentarios | `#8078ac` | `128 120 172` | `249° 24% 57%` | ![](images/swatches/8078ac.png) |
| Acento | `#9d7bff` | `157 123 255` | `255° 100% 74%` | ![](images/swatches/9d7bff.png) |
| Palabras clave | `#b18cff` | `177 140 255` | `259° 100% 77%` | ![](images/swatches/b18cff.png) |
| Funciones y decoradores | `#4dd0ff` | `77 208 255` | `196° 100% 65%` | ![](images/swatches/4dd0ff.png) |
| Strings | `#7dffc4` | `125 255 196` | `153° 100% 75%` | ![](images/swatches/7dffc4.png) |
| Clases, tipos, módulos y self | `#fbdf70` | `251 223 112` | `48° 95% 71%` | ![](images/swatches/fbdf70.png) |
| Números y constantes | `#fb9e70` | `251 158 112` | `20° 95% 71%` | ![](images/swatches/fb9e70.png) |
| Variables, atributos y etiquetas | `#ff6b9a` | `255 107 154` | `341° 100% 71%` | ![](images/swatches/ff6b9a.png) |
| Built-ins y operadores | `#70f2fb` | `112 242 251` | `184° 95% 71%` | ![](images/swatches/70f2fb.png) |

### More Dark Wine

Vino oscuro con rosa intenso, ámbar y menta.

![More Dark Wine](images/previews/wine.png)

| Rol | Hex | RGB | HSL | Muestra |
|:----|:----|:----|:----|:-------:|
| Fondo | `#1e0b12` | `30 11 18` | `338° 46% 8%` | ![](images/swatches/1e0b12.png) |
| Panel lateral | `#16080d` | `22 8 13` | `339° 47% 6%` | ![](images/swatches/16080d.png) |
| Texto | `#f4f0f1` | `244 240 241` | `345° 15% 95%` | ![](images/swatches/f4f0f1.png) |
| Comentarios | `#9e6f7a` | `158 111 122` | `346° 20% 53%` | ![](images/swatches/9e6f7a.png) |
| Acento | `#ff5c7a` | `255 92 122` | `349° 100% 68%` | ![](images/swatches/ff5c7a.png) |
| Palabras clave | `#c478fa` | `196 120 250` | `275° 93% 73%` | ![](images/swatches/c478fa.png) |
| Funciones y decoradores | `#78b5fa` | `120 181 250` | `212° 93% 73%` | ![](images/swatches/78b5fa.png) |
| Strings | `#78fa9f` | `120 250 159` | `138° 93% 73%` | ![](images/swatches/78fa9f.png) |
| Clases, tipos, módulos y self | `#fae078` | `250 224 120` | `48° 93% 73%` | ![](images/swatches/fae078.png) |
| Números y constantes | `#faa378` | `250 163 120` | `20° 93% 73%` | ![](images/swatches/faa378.png) |
| Variables, atributos y etiquetas | `#ff7a6b` | `255 122 107` | `6° 100% 71%` | ![](images/swatches/ff7a6b.png) |
| Built-ins y operadores | `#7fe0c8` | `127 224 200` | `165° 61% 69%` | ![](images/swatches/7fe0c8.png) |

## Sobre la transparencia

Un tema solo puede pintar colores con transparencia; no puede hacer que la ventana de VS Code deje ver el escritorio. **More Dark Clear** usa fondos semitransparentes, y los demás temas usan capas y bordes translúcidos para parecer vidrio.

Para ver realmente a través de la ventana hace falta una extensión aparte, como [Vibrancy Continued](https://github.com/illixion/vscode-vibrancy-continued). Tiene limitaciones: modifica archivos de VS Code (aparece un aviso de instalación dañada), hay que reactivarla en cada actualización y en Windows con VS Code 1.86 o más nuevo la ventana no se puede maximizar ni acoplar.

## Contribuir

Issues y PRs en https://github.com/more-tools/more-dark-themes

## Licencia

MIT
