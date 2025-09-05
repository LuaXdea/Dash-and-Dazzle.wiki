# 📘 Wiki de Variables

Este documento describe todas las variables configurables incluidas en la tabla `vars` de **Dash & Dazzle - Configuration**.  
Cada variable incluye: **descripción**, **uso** y **valor por defecto**.

---

## 🔧 General settings

- **Intro**  
  Activa o desactiva la presentación inicial.  
  *Default:* `true`

- **ColorBarVanilla**  
  Cambia el color de la barra de vida al estilo del Base Engine.  
  *Default:* `false`

- **HealthBarColorFix**  
  Ajusta automáticamente los colores de la barra de vida si los de BF y DAD son muy similares.  
  *Default:* `true`

- **SmoothHealth**  
  Hace que la barra de vida se actualice suavemente.  
  *Default:* `true`

- **SmoothHealthSpeed**  
  Velocidad de la animación de suavizado en la barra de vida.  
  *Default:* `0.2`

- **DisablePause**  
  Impide que el jugador pueda pausar el juego.  
  *Default:* `false`

- **DisableCameraZoom**  
  Desactiva el zoom de la cámara (incluye el evento `"Add Camera Zoom"`).  
  *Default:* `false`

---

## 🖼️ UI settings

- **StrumCamera**  
  Cámara usada para los strums (notas).  
  *Default:* `camHUD`

- **Strums**  
  Define qué conjunto de notas usará StrumCamera:  
  - `playerStrums` → Notas del jugador  
  - `opponentStrums` → Notas del oponente  
  - `strumLineNotes` → Ambas (por defecto)  
  *Default:* `strumLineNotes`

- **BotplayTxt**  
  Texto mostrado cuando se activa el botplay.  
  *Default:* `"BOTPLAY"`

- **ForceScroll**  
  Fuerza desplazamiento de todo el UI.  
  *Default:* `false`

- **ScrollX / ScrollY**  
  Desplazamiento del UI en X / Y (requiere `ForceScroll = true`).  
  *Default:* `0`

- **IconScaleX / IconScaleY**  
  Escala base de los iconos en X / Y.  
  *Default:* `0.7`

- **IconsArrows**  
  Hace que los iconos se muevan a la dirección de las notas.  
  *Default:* `true`

- **IconMove**  
  Intensidad del movimiento de iconos (requiere `IconsArrows`).  
  *Default:* `7`

- **IconsScaleBeatOn**  
  Activa el escalado de iconos al ritmo del beat.  
  *Default:* `true`

- **IconScaleBeatX / IconScaleBeatY**  
  Escalado aplicado en cada beat (X / Y).  
  *Default:* `0.8`

---

## 🤖 Simple Human Bot

- **ActivateBot**  
  Activa o desactiva el bot.  
  *Default:* `false`

- **precision**  
  Nivel de precisión del bot: `"Normal"`, `"Expert"`, `"Custom"`.  
  *Default:* `"Normal"`

- **customOffsetRange**  
  Rango de precisión personalizada (requiere `ActivateBot`).  
  *Default:* `{-100, 80}`

- **missChance**  
  Probabilidad de que el bot falle notas.  
  `0 = nunca falla`
  `Rango: 0 a 1`
  *Default:* `0`

---

## ❤️ Health

- **HealthDrainOp**  
  Si está en `true`, el oponente drena vida al jugador al acertar notas.  
  *Default:* `true`

- **Drain**  
  Cantidad drenada por nota del oponente.  
  *Default:* `0.02`

- **MinHealth**  
  Límite mínimo de vida al que puede bajar el drenado.  
  *Default:* `0.4`

- **LowHealthSpin**  
  Los iconos giran cuando la salud es baja.  
  *Default:* `true`

- **HealthBarLow**  
  La barra de vida parpadea cuando la vida es baja.  
  *Default:* `true`

---

## 🏆 ScoreMini

- **ScoreTxtMini**  
  Activa la visualización del ScoreMini.  
  *Default:* `true`

- **ScoreMiniTxt**  
  Texto que acompaña a la puntuación (`nil` = ninguno).  
  Ejemplo: `"Score: "` → muestra `"Score: 0"`  
  *Default:* `nil`

- **TimeScoreMini**  
  Tiempo que tarda en actualizarse el mini score.  
  *Default:* `0.2`

- **ColorScoreMini**  
  Color (hexadecimal) aplicado al score al ganar puntos.  
  *Default:* `"00FF00"` (verde)

---

## 🎥 CamFlow

- **CamFlow**  
  Activa el efecto CamFlow.  
  *Default:* `true`

- **CustomCam**  
  Permite usar posiciones personalizadas de cámara.  
  *Default:* `false`

---

## 🎬 Posiciones de cámara
`(requiere `CustomCam`)`

- **camX_opponent / camY_opponent** → Cámara sobre el oponente.  
- **camX_player / camY_player** → Cámara sobre el jugador.  
- **camX_gf / camY_gf** → Cámara sobre la GF.  

Valores por defecto (modo test):  
```lua
camX_opponent = 600
camY_opponent = 600
camX_player = 700
camY_player = 600
camX_gf = 650
camY_gf = 450
```

---

## 📐 Offsets

- **IndividualOffsets**  
  Permite definir offsets individuales para cada personaje.  
  *Default:* `false`

- **GeneralOffset**  
  Desplazamiento global aplicado a todos si `IndividualOffsets = false`.  
  *Default:* `25`

- **offset_opponent / offset_player / offset_gf**  
  Offsets individuales para cada personaje (requiere `IndividualOffsets`).  
  *Default:* `25`

> **Notas:**  
> - Si `IndividualOffsets = false`, se usará `GeneralOffset` para todos los personajes (`dad`,`boyfriend`,`gf`).
> - Si `IndividualOffsets = true`, los valores `offset_opponent`, `offset_player` y `offset_gf` definen el desplazamiento máximo de la cámara para cada personaje.

---

## ↔️ Dirección de desplazamiento

Define cómo se mueve la cámara al seguir notas.  
Estructura: `{x,y}` — valores relativos que multiplican el offset.

**Notas oponente**
- `{-1,0}` → Izquierda  
- `{0,1}` → Abajo  
- `{0,-1}` → Arriba  
- `{1,0}` → Derecha  

**Notas jugador**
- `{-1,0}` → Izquierda  
- `{0,1}` → Abajo  
- `{0,-1}` → Arriba  
- `{1,0}` → Derecha  

**Valores por defecto en `vars`**
```lua
directionOffsets = {
    {-1,0}, -- opponent left
    {0,1},  -- opponent down
    {0,-1}, -- opponent up
    {1,0},  -- opponent right
    {-1,0}, -- player left
    {0,1},  -- player down
    {0,-1}, -- player up
    {1,0}   -- player right
}
```