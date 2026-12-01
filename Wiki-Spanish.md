# KubeJS Infinity Extras

> 🇪🇳 English version: [Wiki-English](Wiki-English) · [Home](Home)

## ¿Qué es KubeJS Infinity Extras?

KubeJS Infinity Extras es un addon de [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs) que añade soporte de scripts para muchos mods técnicos y de magia. Con él puedes, desde los scripts de KubeJS:

- **Crear recetas** para las máquinas de esos mods (inscriber de AE2, procesadores de NuclearCraft, mesas de Extended Crafting, reactores de Mekanism, extractor de XyCraft…), con su propio formato y sus opciones.
- **Registrar contenido nuevo**: celdas de almacenamiento, singularidades, fluidos fundidos, materiales de herramientas, gemas, jefes, ranuras de Curios, data models, partículas y mucho más.
- **Cambiar comportamientos** de los mods: el botín y la forma del meteorito de AE2, los combustibles de los reactores, los tradeos de los aldeanos, el activador de los portales, etc.

Todo lo que creas aparece en JEI. Cada integración solo se carga si su mod está instalado: puedes poner el addon en cualquier modpack y usar solo las partes que te interesen. Las que no tengan su mod simplemente no existen.

## Instalación

1. Instala **KubeJS**, **Rhino** y **Just Enough Items (JEI)**: son las únicas dependencias obligatorias.
2. Pon **KubeJS Infinity Extras** en la carpeta `mods`.
3. Instala los mods que quieras usar (AE2, NuclearCraft, Curios…). Todos son opcionales.
4. Abre el juego una vez para que KubeJS cree la carpeta `kubejs/` en la instancia.

## Carpetas de scripts y cuándo se cargan

KubeJS lee los scripts de tres carpetas dentro de `kubejs/`. Cada sección de esta wiki dice en cuál va cada parte:

| Carpeta | Para qué | Cuándo se recarga |
|---|---|---|
| `startup_scripts/` | Registros: ítems, bloques, fluidos, ranuras de Curios, materiales, gemas… | Solo al reiniciar el juego |
| `server_scripts/` | Recetas, tags, tradeos, botín, eventos del servidor y de los jugadores | Con `/reload` |
| `client_scripts/` | JEI, tooltips y todo lo que solo ve el cliente | Con `F3 + T` (recarga de recursos) |

Si algo no sale después de editar un script de registro, reinicia el juego: los registros no se pueden recargar con el juego abierto.

## Cómo se escriben las llamadas

Todas las integraciones siguen las mismas reglas, así que en cuanto aprendas una sabrás usar las demás:

- **Recetas:** `event.recipes.<mod>.<tipo>(resultado, entradas...)`, siempre dentro de `ServerEvents.recipes(event => { ... })`. **El resultado va primero** y después las entradas.
- **Opciones:** se añaden con **métodos encadenados** detrás de la llamada: `.time(300)`, `.energy(60)`, `.mode('cool')`… Si no pones una opción, se usa su valor por defecto (cada sección lo indica).
- **Registros:** `<Mod>Events.registry('<tipo>', event => { event.create('kubejs:mi_cosa')... })` en `startup_scripts`, también con métodos encadenados.
- **Sin atajos:** se escribe la llamada completa (`event.recipes.nuclearcraft.alloy_smelter(...)`) y no hace falta ningún objeto `{ ... }` para las opciones.

```js
// kubejs/server_scripts/recetas.js
ServerEvents.recipes(event => {
  event.recipes.ae2.inscriber('kubejs:cell_component_4m', 'kubejs:cell_component_1m') // resultado, entrada
    .top('ae2:engineering_processor')       // prensa de arriba
    .bottom('ae2:calculation_processor')    // prensa de abajo
    .press()                                // las prensas se gastan

  event.recipes.nuclearcraft.alloy_smelter('4x minecraft:copper_ingot', ['3x #c:ingots/tin', 'minecraft:iron_ingot'])
    .time(300)                              // tiempo de proceso
    .energy(60)                             // energía por tick
})
```

## Formatos de los valores

| Valor | Cómo se escribe | Ejemplo |
|---|---|---|
| Ítem | id, con la cantidad delante si hace falta | `'minecraft:diamond'`, `'4x minecraft:iron_ingot'` |
| Tag de ítem | `#` delante | `'#c:ingots/tin'` |
| Fluido | `Fluid.of(id, mB)` | `Fluid.of('minecraft:water', 1000)` |
| Químico de Mekanism | `'cantidadx id'` | `'500x mekanism:oxygen'` |
| Bloque | id, o id con propiedades entre corchetes | `'minecraft:furnace[lit=true]'` |
| Tiempo | ticks (20 ticks = 1 segundo) | `.time(200)` |

## Cómo leer cada sección

Cada mod tiene su sección en el [índice](#índice). Dentro de cada una encontrarás:

1. Qué hace la integración y qué mods necesita.
2. En qué carpeta va cada parte (`startup_scripts`, `server_scripts` o `client_scripts`).
3. La firma de cada receta, registro o evento.
4. Una tabla con todos sus métodos encadenados, qué hacen y su valor por defecto.
5. Un ejemplo de cada método, listo para copiar.

Para crear recetas sin escribir código, mira el [KubeJS Recipe Maker](#recipe-maker): una herramienta del juego que escribe la receta en `kubejs/server_scripts/generated_<mod>.js`.

## Si algo no funciona

- Revisa `logs/kubejs/startup.log`, `logs/kubejs/server.log` y `logs/kubejs/client.log`: KubeJS Infinity Extras escribe ahí cada error con el script y la línea.
- Un método mal escrito o un valor no válido nunca cierra el juego: se avisa en el log y esa receta u opción se ignora.
- Comprueba que el mod de esa integración está instalado: si no lo está, sus eventos y recetas no existen.

---

## Índice

- [Ad Astra](#adastra)
- [Addons de Mekanism (More Machine, Mekanism Elements, Mekanism Extras)](#mekanism-addons)
- [Agritech: Two y Agritech: Evolved](#agritech)
- [Apotheosis](#apotheosis)
- [Applied Energistics 2](#ae2)
- [Botany Pots (y Botany Pots Mystical y Botany Pots Tiers)](#botanypots)
- [Create (fuentes de calor)](#create)
- [Create Crafts & Additions](#createaddition)
- [Curios](#curios)
- [Enchanted: Witchcraft](#enchanted)
- [Excessive Utilities](#excessiveutilities)
- [Extended Crafting](#extendedcrafting)
- [Farming for Blockheads](#farmingforblockheads)
- [FTB Chunks](#ftbchunks)
- [FTB Echoes](#ftbechoes)
- [FTB Quests](#ftbquests)
- [FTB Stuff & Things](#ftbstuff)
- [FTB Unearthed](#ftbunearthed)
- [Hephaestus Forge](#hephaestus)
- [Hephaestus Tools](#hephaestustools)
- [Hostile Neural Networks](#hostilenetworks)
- [Integración con JEI](#jei)
- [Irregular Implements](#irregularimplements)
- [Just Dire Things](#justdirethings)
- [Just Dyna Things](#justdynathings)
- [KubeJS Recipe Maker](#recipe-maker)
- [Masterful Botany](#masterfulbotany)
- [Mekanism Generators (combustibles de los reactores)](#mekanism-generators)
- [Mekanism: Isotope Logistics](#isotopelogistics)
- [NuclearCraft: Neoteric](#nuclearcraft)
- [The Twilight Forest](#twilightforest)
- [Tradeos y portal del Nether (vanilla)](#trades-portals)
- [XyCraft (extractor e isolator)](#xycraft)

---

<a id="adastra"></a>


## Ad Astra

Recetas de las máquinas de Ad Astra (compresor, Etrionic Blast Furnace, Cryo Freezer, Fuel Refinery, Oxygen Loader, NASA Workbench y estaciones espaciales) y datos de planetas y dimensiones.

Ad Astra no trae soporte de KubeJS. "Ad Astra: Planets" tiene su propio plugin (`AdAstraPlanetsEvents.rocketLaunch` / `rocketBoard` / `planetArrival` y `event.recipes.adastraplanets.*`), que es independiente de todo lo de esta página.

**Mods necesarios:** Ad Astra (`ad_astra`).

| Parte | Carpeta |
|---|---|
| Planetas (`AdAstraEvents.registry('planets', ...)`) | `kubejs/startup_scripts/` |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

### Formatos de valores

| Valor | Formato |
|---|---|
| Ítem de entrada | `'minecraft:iron_ingot'`, `'#c:ingots/iron'` |
| Ítem de salida | `'ad_astra:steel_ingot'`, `'2x ad_astra:steel_plate'`, `Item.of('ad_astra:steel_plate', 2)` |
| Entrada con cantidad | `'64x #c:plates/iron'` (materiales de la estación espacial) |
| Fluido de entrada | `'100x #minecraft:water'`, `'25x ad_astra:oxygen'`, `Fluid.of('ad_astra:oil', 5)` (mB) |
| Fluido de salida | `'4x ad_astra:oxygen'`, `Fluid.of('ad_astra:fuel', 5)` (mB) |

---

### Planetas (startup_scripts)

`AdAstraEvents.registry('planets', event => { ... })`

Los planetas se leen de datos (`data/<ns>/planets/<id>.json`). La dimensión tiene que existir ya (vanilla, otro mod o un data pack): esto solo hace que Ad Astra la trate como planeta (destino de cohete, gravedad, oxígeno, temperatura...). Usar un id que ya existe (por ejemplo `'ad_astra:mars'`) sobrescribe ese planeta.

| Método | Descripción | Por defecto |
|---|---|---|
| `.dimension('minecraft:the_end')` | Dimensión del planeta. | el id del planeta |
| `.name('The End')` / `.displayName('The End')` | Nombre en `en_us` (clave `planet.<ns de la dimensión>.<ruta de la dimensión>`). | la dimensión con mayúsculas |
| `.lang('clave')` | Clave de traducción propia; se copia a `planet.<ns>.<ruta>` en todos los idiomas. | - |
| `.oxygen(bool)` | Si hay oxígeno. | `true` |
| `.temperature(n)` | Temperatura en grados Celsius. | `20` |
| `.gravity(n)` | Gravedad en m/s². | `9.807` |
| `.solarPower(n)` | Producción de los paneles solares. | `16` |
| `.solarSystem(id)` | Sistema solar. | `'ad_astra:solar_system'` |
| `.orbit(id)` | Dimensión de órbita opcional (estaciones espaciales). | ninguna |
| `.tier(n)` | Tier de cohete necesario. | `1` |
| `.additionalLaunchDimension(id)` | Despegar desde esa dimensión cuenta como este planeta (repetible). | ninguna |
| `.additionalLaunchDimensions([...])` | Reemplaza toda la lista de dimensiones de despegue extra. | vacía |

```js
AdAstraEvents.registry('planets', event => {
  event.create('kubejs:the_end_planet')
    .dimension('minecraft:the_end')
    .name('The End')
    .oxygen(false)
    .temperature(-40)                          // grados Celsius
    .gravity(4.5)                              // m/s^2
    .solarPower(8)
    .solarSystem('ad_astra:solar_system')
    .orbit('ad_astra:earth_orbit')             // órbita opcional (estaciones espaciales)
    .tier(3)                                   // tier de cohete necesario
    .additionalLaunchDimension('minecraft:the_nether') // despegar desde aquí cuenta como este planeta

  // Reemplazar toda la lista de dimensiones de despegue extra
  event.create('kubejs:overworld_copy')
    .dimension('minecraft:overworld')
    .lang('planet.kubejs.overworld_copy')      // clave de traducción propia
    .additionalLaunchDimensions(['minecraft:the_nether', 'minecraft:the_end'])

  // Sobrescribir un planeta de Ad Astra: Marte pasa a ser respirable
  event.create('ad_astra:mars')
    .dimension('ad_astra:mars')
    .displayName('Mars')                       // igual que .name()
    .oxygen(true)
    .temperature(-65)
    .gravity(3.72076)
    .solarPower(12)
    .orbit('ad_astra:mars_orbit')
    .tier(2)
})
```

---

### Recetas (server_scripts)

Todas las máquinas aceptan:

| Método | Descripción |
|---|---|
| `.cookingTime(ticks)` / `.time(ticks)` / `.ticks(ticks)` | Tiempo de proceso. |
| `.energy(fe)` / `.energyPerTick(fe)` | FE por tick. |

Los valores por defecto cambian por máquina (mira cada sección). El tiempo y la energía también se pueden poner como 3.er y 4.º argumento.

#### Compresor: `compressing`

`event.recipes.ad_astra.compressing(resultado, ingrediente[, tiempo, energía])`. Por defecto: tiempo `100`, energía `20`.

```js
event.recipes.ad_astra.compressing('ad_astra:steel_plate', '#c:ingots/steel')
event.recipes.ad_astra.compressing('9x ad_astra:desh_plate', '#c:storage_blocks/desh').cookingTime(800).energy(40)
event.recipes.ad_astra.compressing('ad_astra:iron_plate', 'minecraft:iron_ingot', 60, 10)
event.recipes.ad_astra.compressing('ad_astra:ostrum_plate', '#c:ingots/ostrum').time(200).energyPerTick(30) // alias
```

#### Etrionic Blast Furnace (modo alloying): `alloying`

`event.recipes.ad_astra.alloying(resultado, [ingredientes][, tiempo, energía])`, de 1 a 4 ingredientes. Por defecto: tiempo `100`, energía `20`.

```js
event.recipes.ad_astra.alloying('2x ad_astra:steel_ingot', ['minecraft:iron_ingot', 'minecraft:iron_ingot', '#minecraft:coals'])
event.recipes.ad_astra.alloying('ad_astra:calorite_ingot', ['#c:ingots/ostrum', '#c:gems/diamond']).cookingTime(200).energy(60)
```

#### Cryo Freezer: `cryo_freezing`

`event.recipes.ad_astra.cryo_freezing(fluidoResultado, ingrediente[, tiempo, energía])`. Por defecto: tiempo `120`, energía `40`.

```js
event.recipes.ad_astra.cryo_freezing('50x ad_astra:cryo_fuel', 'minecraft:snow_block')
event.recipes.ad_astra.cryo_freezing(Fluid.of('ad_astra:cryo_fuel', 200), 'minecraft:packed_ice').ticks(240).energy(80)
```

#### Fuel Refinery: `refining`

`event.recipes.ad_astra.refining(fluidoResultado, fluidoEntrada[, tiempo, energía])`. Por defecto: tiempo `1`, energía `30`.

```js
event.recipes.ad_astra.refining('5x ad_astra:fuel', '10x #c:oil')
event.recipes.ad_astra.refining('10x ad_astra:fuel', '5x minecraft:lava').energy(60)
```

#### Oxygen Loader: `oxygen_loading`

`event.recipes.ad_astra.oxygen_loading(fluidoResultado, fluidoEntrada[, tiempo, energía])`. Por defecto: tiempo `1`, energía `30`.

```js
event.recipes.ad_astra.oxygen_loading('10x ad_astra:oxygen', '100x #c:water')
event.recipes.ad_astra.oxygen_loading('25x ad_astra:oxygen', '25x ad_astra:oxygen', 1, 15)
```

#### NASA Workbench: `nasa_workbench`

`event.recipes.ad_astra.nasa_workbench(resultado, [ingredientes])`: exactamente 14 ingredientes, en el orden de las ranuras de la interfaz: punta, 6 bloques del cuerpo, aleta, 2 tanques, aleta, aleta, motor, aleta. Sin métodos extra.

```js
event.recipes.ad_astra.nasa_workbench('ad_astra:tier_1_rocket', [
  'ad_astra:rocket_nose_cone',
  '#c:storage_blocks/iron', '#c:storage_blocks/iron', '#c:storage_blocks/iron',
  '#c:storage_blocks/iron', '#c:storage_blocks/iron', '#c:storage_blocks/iron',
  'ad_astra:rocket_fin',
  'ad_astra:steel_tank', 'ad_astra:steel_tank',
  'ad_astra:rocket_fin', 'ad_astra:rocket_fin',
  'ad_astra:steel_engine',
  'ad_astra:rocket_fin'
])
```

#### Estación espacial: `space_station_recipe`

`event.recipes.ad_astra.space_station_recipe(dimensión, [ingredientes][, estructura])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.structure(id)` | Plantilla de estructura que se coloca en la órbita. | `'ad_astra:space_station'` |

```js
event.recipes.ad_astra.space_station_recipe('ad_astra:moon_orbit', [
  '32x #c:plates/iron',
  '16x #c:ingots/steel',
  '8x #c:plates/desh'
])
event.recipes.ad_astra.space_station_recipe('ad_astra:mars_orbit', ['64x #c:plates/steel', '32x #c:ingots/ostrum'])
  .structure('ad_astra:space_station')
```

---


---

<a id="mekanism-addons"></a>


## Addons de Mekanism (More Machine, Mekanism Elements, Mekanism Extras)

Recetas para las máquinas propias de **Mekanism: More Machine** (`mekmm`) y **Mekanism Elements** (`mekanismelements`), y los data maps de More Machine (costes del replicador y fluidos del solar heat generator).

**Mods necesarios:** Mekanism y el addon que uses. No hace falta KubeJS Mekanism.

| Parte | Carpeta |
|---|---|
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |
| Data maps de More Machine (`MekmmEvents.registry`) | `kubejs/startup_scripts/` |

### Formatos de valores

- Ítem de entrada: `'minecraft:dirt'`, `'3x minecraft:dirt'`, `'#c:ingots/iron'`, `'2x #c:gems'`.
- Ítem de salida: `'minecraft:diamond'`, `'4x minecraft:diamond'`, `Item.of('minecraft:diamond', 4)`.
- Fluido de entrada: `'50x minecraft:water'`, `Fluid.of('minecraft:water', 50)` (mB).
- Químico de entrada: `'250x mekanism:hydrogen'`, `'10x #some:chemical_tag'`.
- Químico de salida: `'500x mekanism:oxygen'`.
- Un químico sin `<n>x` vale 1000 mB.

Los tipos de receta propios de Mekanism (`mekanism:enriching`, `mekanism:oxidizing`, `mekanism:reaction`, ...) que también usan las máquinas de estos addons no están aquí: escríbelos con `event.custom(...)` y el JSON de Mekanism.

Quitar recetas funciona como con cualquier tipo:

```js
event.remove({ type: 'mekmm:planting', output: 'minecraft:bamboo' })
event.remove({ type: 'mekanismelements:adsorption' })
```

---

### Mekanism: More Machine (`mekmm`)

#### Planting Station: `planting`

`event.recipes.mekmm.planting(salidaPrincipal, ítemEntrada, químicoEntrada)` o la forma de 5 argumentos `(salidaPrincipal, ítemEntrada, químicoEntrada, salidaSecundaria, probabilidadSecundaria)`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.secondaryOutput(ítem)` | Salida secundaria. Ponla junto con `.secondaryChance()`: el mod exige la probabilidad si hay salida secundaria. | ninguna |
| `.secondaryChance(0..1)` | Probabilidad de la salida secundaria (mayor que 0, hasta 1). | - |
| `.perTickUsage(bool)` | `true`: la cantidad de químico se gasta cada tick (ponla pequeña). `false`: se gasta una vez por operación. | `true` |

```js
event.recipes.mekmm.planting('6x minecraft:melon_slice', 'minecraft:melon_seeds', '1x mekmm:nutrient_solution')
event.recipes.mekmm.planting('9x minecraft:potato', 'minecraft:potato', '1x mekmm:nutrient_solution')
  .secondaryOutput('minecraft:poisonous_potato')
  .secondaryChance(0.25)
// Forma de 5 argumentos y coste de químico de una vez
event.recipes.mekmm.planting('4x minecraft:wheat', 'minecraft:wheat_seeds', '100x mekmm:nutrient_solution',
  '2x minecraft:wheat_seeds', 0.5)
  .perTickUsage(false)
```

#### Recycler: `recycler`

`event.recipes.mekmm.recycler(salida, entrada[, probabilidad])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.chance(0..1)` | Probabilidad de la salida (mayor que 0, hasta 1). | `1` |

```js
event.recipes.mekmm.recycler('mekmm:scrap', '#minecraft:logs', 0.2)
event.recipes.mekmm.recycler('minecraft:iron_nugget', 'minecraft:chain').chance(0.5)
```

#### CNC Stamper: `stamper`

`event.recipes.mekmm.stamper(salida, entrada, molde)`. La máquina no gasta el molde.

```js
event.recipes.mekmm.stamper('4x minecraft:iron_bars', 'minecraft:iron_ingot', 'minecraft:iron_trapdoor')
```

#### CNC Lathe y CNC Rolling Mill: `lathe`, `rolling_mill`

`event.recipes.mekmm.lathe(salida, entrada)` / `event.recipes.mekmm.rolling_mill(salida, entrada)`

```js
event.recipes.mekmm.lathe('4x minecraft:stick', '#minecraft:planks')
event.recipes.mekmm.rolling_mill('3x minecraft:iron_bars', '2x minecraft:iron_ingot')
```

#### Presser: `pressing`

`event.recipes.mekmm.pressing(salida, entradaPrimaria, entradaSecundaria, entradaTerciaria)`

```js
event.recipes.mekmm.pressing('minecraft:diamond', '9x minecraft:coal_block', 'minecraft:obsidian', '4x #c:dusts/redstone')
```

#### Data maps (startup_scripts): `MekmmEvents.registry(...)`

Se combinan con los valores por defecto del mod. Los ids pueden ser tags con `#`.

##### Costes del replicador: `MekmmEvents.registry('replicator', ...)`

| Método del evento | Descripción | Rangos |
|---|---|---|
| `event.item(idOTag, uu)` | mB de materia UU por ítem en el Item Replicator. | uu 1-10000 |
| `event.removeItem(idOTag)` | Quita un ítem del replicador. | - |
| `event.fluid(idOTag, entrada, uu, salida)` | Coste del Fluid Replicator (mB). | entrada 1-5000, uu 1-10000, salida 1-10000 |
| `event.removeFluid(idOTag)` | Quita un fluido del replicador. | - |
| `event.chemical(idOTag, entrada, uu, salida)` | Coste del Chemical Replicator (mB). | todos 1-10000 |
| `event.removeChemical(idOTag)` | Quita un químico del replicador. | - |

```js
MekmmEvents.registry('replicator', event => {
  event.item('minecraft:diamond', 50)
  event.item('#c:gems', 20)
  event.removeItem('minecraft:dragon_egg')

  event.fluid('minecraft:lava', 1000, 2, 500)
  event.removeFluid('#c:water')

  event.chemical('mekanism:hydrogen', 1000, 1, 500)
  event.removeChemical('mekanism:antimatter')
})
```

##### Fluidos del solar heat generator: `MekmmEvents.registry('solar_heat_fluid', ...)`

| Método del evento | Descripción |
|---|---|
| `event.add(idOTag, consumo, modificador)` | Fluido que quema el generador: consumo en mB y modificador de generación (mayor que 0). |
| `event.remove(idOTag)` | Quita un fluido. |

```js
MekmmEvents.registry('solar_heat_fluid', event => {
  event.add('minecraft:lava', 50, 2.0)
  event.remove('minecraft:water')
})
```

---

### Mekanism Elements (`mekanismelements`)

#### Adsorption Separator: `adsorption`

`event.recipes.mekanismelements.adsorption(químicoSalida, ítemEntrada, fluidoEntrada)`

```js
event.recipes.mekanismelements.adsorption('400x mekanismelements:beryllium',
  'mekanismelements:high_performance_adsorbent_beryllium', '50x mekanismelements:seawater')
```

#### Chemical Demolition Machine: `chemical_demolition`

`event.recipes.mekanismelements.chemical_demolition(salidaPrincipal, salidaSecundaria, ítemEntrada, químicoEntrada)` (el mod exige las dos salidas).

```js
event.recipes.mekanismelements.chemical_demolition('8x minecraft:iron_ingot', '2x minecraft:redstone',
  'minecraft:piston', '5x mekanismelements:seawater')
```

#### Infinity Ore Reprocessing: `infinity_ore_reprocessing`

`event.recipes.mekanismelements.infinity_ore_reprocessing(salida, ítemEntrada, químicoEntrada)`

```js
event.recipes.mekanismelements.infinity_ore_reprocessing('16x mekanism:dust_osmium',
  '#c:ingots/osmium', '9500x mekanismelements:seawater')
```

#### Radiation Irradiator: `radiation_irradiating`

`event.recipes.mekanismelements.radiation_irradiating(químicoSalida, ítemEntrada, químicoEntrada)`

```js
event.recipes.mekanismelements.radiation_irradiating('250x mekanism:polonium',
  'mekanismelements:pellet_neutron_source', '4x mekanism:plutonium')
```

Los gases de Mekanism Elements y Mekanism Extras son químicos de Mekanism: los nuevos se registran con el registro de químicos de otro addon (por ejemplo KubeJS Mekanism), no con KubeJS Infinity Extras.

---

### Mekanism Extras (`mekanism_extras`)

Mekanism Extras no tiene tipos de receta propios: sus máquinas usan las recetas de Mekanism (por ejemplo `mekanism:enriching`), que se escriben con `event.custom(...)` y el JSON de Mekanism.

---


---

<a id="agritech"></a>


## Agritech: Two y Agritech: Evolved

Recetas de cultivos y árboles de los planters (básico y avanzado), la receta de crafteo que daña una herramienta (solo Evolved) y los data maps de fertilizantes y modificadores de suelo.

Los dos mods comparten la misma API: usa `agritechtwo` / `AgritechTwoEvents` para Agritech: Two y `agritechevolved` / `AgritechEvolvedEvents` para Agritech: Evolved.

| Qué | Dónde |
|---|---|
| Recetas `<modid>:crop` / `<modid>:tree` | Planters; se ven en la categoría del planter en JEI. |
| Receta `agritechevolved:durability_shapeless` | Solo Evolved: crafteo que daña una herramienta (por ejemplo azada + tierra = tierra de cultivo). |
| Data maps `fertilizers` / `soil_modifiers` | Data maps de ítems de NeoForge de cada mod. |
| Tags `<modid>:dirt_soils`, `:tree_soils`, `:farmland_soils`, ... | Suelos que aceptan las recetas (`ServerEvents.tags`). |
| Compostador de Evolved | Usa el data map `compostables` de NeoForge, que ya se puede cambiar con KubeJS: `ServerEvents.generateData('after_mods', e => e.setCompostable('minecraft:stick', 0.3, false))`. |

**No se puede cambiar desde scripts:** los combustibles del biomass burner y los capacitores de Evolved (ítems fijos en el código; los valores están en la config del mod).

**Mods necesarios:** Agritech: Two (`agritechtwo`) y/o Agritech: Evolved (`agritechevolved`).

| Parte | Carpeta |
|---|---|
| Data maps (`AgritechTwoEvents.registry`, `AgritechEvolvedEvents.registry`) | `kubejs/startup_scripts/` (cambiar algo pide reiniciar el juego) |
| Tags y recetas | `kubejs/server_scripts/` |

---

### Data maps (startup_scripts)

| Mapa | Métodos del evento |
|---|---|
| `fertilizers` | `event.add(ítem o #tag, multiplicadorVelocidad, multiplicadorRendimiento)` (el polvo de hueso es 1.2 / 1.2), `event.remove(ítem)` (también quita las entradas del mod) |
| `soil_modifiers` | `event.add(ítem o #tag, modificadorCrecimiento)` (tierra 0.475, tierra de cultivo ~0.5+, más alto = más rápido), `event.remove(ítem)` |

Un suelo también tiene que estar en un tag de suelos que usen las recetas (por ejemplo `agritechtwo:dirt_soils`).

```js
// Fertilizantes: ítem o #tag, multiplicador de velocidad, multiplicador de rendimiento
AgritechTwoEvents.registry('fertilizers', event => {
  event.add('minecraft:rotten_flesh', 1.05, 1.0)
  event.add('#c:fertilizers', 1.5, 1.3)
  event.remove('minecraft:bone_meal') // quita la entrada del mod
})

// Modificadores de suelo: ítem o #tag, modificador de crecimiento
AgritechTwoEvents.registry('soil_modifiers', event => {
  event.add('minecraft:clay', 0.6)
  event.add('minecraft:mud', 0.55)
  event.remove('minecraft:coarse_dirt')
})

AgritechEvolvedEvents.registry('fertilizers', event => {
  event.add('minecraft:glow_berries', 1.3, 1.1)
  event.remove('minecraft:bone_meal')
})

AgritechEvolvedEvents.registry('soil_modifiers', event => {
  event.add('minecraft:clay', 0.6)
  event.remove('minecraft:coarse_dirt')
})
```

---

### Tags de suelos (server_scripts)

```js
ServerEvents.tags('item', event => {
  // la arcilla vale como suelo en todas las recetas que usan el tag de tierra
  event.add('agritechtwo:dirt_soils', 'minecraft:clay')
  event.add('agritechevolved:dirt_soils', 'minecraft:clay')
})
```

---

### Recetas (server_scripts)

Drops: `'ítem'` (siempre 1), `'3x ítem'` (siempre 3), `'1-3x ítem'` (de 1 a 3) o una lista de esos.

Quitar recetas funciona como siempre:

```js
event.remove({ type: 'agritechtwo:crop', input: 'minecraft:allium' })
event.remove({ type: 'agritechevolved:tree', input: 'minecraft:acacia_sapling' })
```

#### Cultivo y árbol: `crop`, `tree`

- `event.recipes.agritechtwo.crop(drops, semilla[, suelos])`: suelos por defecto `#agritechtwo:dirt_soils`.
- `event.recipes.agritechtwo.tree(drops, brote[, suelos])`: suelos por defecto `#agritechtwo:tree_soils`.
- Igual con `event.recipes.agritechevolved.crop(...)` / `tree(...)` (tags en el espacio de nombres `agritechevolved`).

| Método | Descripción | Por defecto |
|---|---|---|
| `.output(ítem[, probabilidad])` | Añade un drop (probabilidad 0..1); repetible. El ítem tiene que ser un id de ítem. | probabilidad `1` |
| `.output(ítem, mín, máx[, probabilidad])` | Drop con cantidad aleatoria. | - |
| `.soils([...])` | Suelos válidos (ítems o tags). | el tag del mod |

```js
// Agritech: Two
event.recipes.agritechtwo.crop('1-3x minecraft:sweet_berries', 'minecraft:sweet_berries')
  .output('minecraft:dead_bush', 0.05)    // tiene que ser un id de ítem

event.recipes.agritechtwo.crop('2x minecraft:cactus', 'minecraft:cactus', ['#agritechtwo:sand_soils'])

event.recipes.agritechtwo.crop('1-4x minecraft:nether_wart', 'minecraft:nether_wart')
  .soils(['#agritechtwo:soul_sand_soils', 'minecraft:soul_soil']) // suelos encadenados

event.recipes.agritechtwo.tree('2-6x minecraft:oak_log', 'minecraft:oak_sapling')
  .output('minecraft:oak_sapling', 1, 2, 0.5)   // mín, máx, probabilidad
  .output('minecraft:apple', 0.1)               // probabilidad

event.recipes.agritechtwo.tree('minecraft:birch_log', 'minecraft:birch_sapling')
  .output('minecraft:stick', 1, 3)              // mín, máx (siempre)
  .output('minecraft:birch_sapling')            // 1, siempre

// Agritech: Evolved
event.recipes.agritechevolved.crop('minecraft:wheat', 'minecraft:wheat_seeds', ['#agritechevolved:farmland_soils'])
  .output('minecraft:wheat_seeds', 1, 2, 0.5)

event.recipes.agritechevolved.tree('4x minecraft:cherry_log', 'minecraft:cherry_sapling')
  .output('minecraft:cherry_sapling', 0.4)
  .soils(['#agritechevolved:tree_soils', 'minecraft:moss_block'])
```

#### Crafteo que daña una herramienta (solo Evolved): `durability_shapeless`

`event.recipes.agritechevolved.durability_shapeless(resultado, [ingredientes], herramienta[, durabilidadPorÍtem])`: cada ingrediente que no es la herramienta le quita esa durabilidad a la herramienta en vez de gastarla.

| Método | Descripción | Por defecto |
|---|---|---|
| `.durability(n)` / `.durabilityPerItem(n)` / `.durability_per_item(n)` | Durabilidad por ingrediente. | `1` |
| `.category('building' \| 'redstone' \| 'equipment' \| 'misc')` | Categoría del libro de recetas. | `misc` |
| `.group(nombre)` | Grupo del libro de recetas. | ninguno |

```js
event.recipes.agritechevolved.durability_shapeless('minecraft:dirt_path', ['minecraft:grass_block'], '#minecraft:shovels')
event.recipes.agritechevolved.durability_shapeless('2x minecraft:farmland', ['minecraft:dirt', 'minecraft:coarse_dirt'], '#minecraft:hoes', 2)
  .category('misc')          // categoría del libro de recetas
  .group('kubejs_farmland')  // grupo del libro de recetas
event.recipes.agritechevolved.durability_shapeless('minecraft:farmland', ['minecraft:rooted_dirt'], '#minecraft:hoes')
  .durability(3)
event.recipes.agritechevolved.durability_shapeless('minecraft:mud', ['minecraft:dirt'], '#minecraft:shovels')
  .durabilityPerItem(2)      // igual que .durability()
```

---


---

<a id="apotheosis"></a>


## Apotheosis

Recetas de Apotheosis (salvaging, reforjado, tallado de gemas, mejoras de herrería, sockets, amuletos de poción y recetas especiales) y registro de gemas, entradas de botín con afijos, invasores (jefes), élites, conjuntos de equipo, rarezas y afijos.

**Mods necesarios:** Apotheosis 8.9.x (y Placebo y Apothic Attributes, que Apotheosis ya pide).

| Parte | Carpeta |
|---|---|
| Registros (`ApotheosisEvents.registry`) | `kubejs/startup_scripts/` |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

---

### Registros (startup_scripts)

`ApotheosisEvents.registry('<categoría>', event => { ... })`

El contenido de Apotheosis vive en registros de datos. Este evento escribe las entradas en el data pack generado de KubeJS (por encima de los datos del mod), así que se cargan como archivos normales de data pack, se sincronizan con los clientes y también pueden reemplazar o quitar entradas del mod. Los ids sin espacio de nombres reciben `kubejs`.

| Categoría | Carpeta de datos | Qué es |
|---|---|---|
| `gems` | `data/<ns>/gems` | Gemas. |
| `affix_loot_entries` | `data/<ns>/affix_loot_entries` | Ítems que pueden salir como ítems con afijos aleatorios. |
| `invaders` | `data/<ns>/apothic_invaders` | Jefes de Apotheosis. |
| `elites` | `data/<ns>/apothic_elites` | Probabilidad de que un mob normal salga con nombre y más fuerte. |
| `gear_sets` | `data/<ns>/gear_sets` | Equipo para invasores y élites (Placebo). |
| `rarities` | `data/<ns>/rarities` | Rarezas. |
| `affixes` | `data/<ns>/affixes` | Afijos. |

#### Métodos comunes

| Método | Dónde | Descripción |
|---|---|---|
| `.weight(n)` / `.quality(q)` | gemas, entradas de botín, invasores, élites, rarezas, afijos, conjuntos | Mismo peso en todos los tiers de mundo. |
| `.tierWeight(tier, peso[, calidad])` | gemas, entradas de botín, invasores, élites, rarezas, afijos | Peso por tier (`haven`, `frontier`, `ascent`, `summit`, `pinnacle`; los tiers no puestos = 0). |
| `.tiers(...)` | gemas, entradas de botín, invasores, élites | Tiers de mundo permitidos. |
| `.dimensions(...)` | gemas, entradas de botín, invasores, élites | Dimensiones permitidas. |
| `.biomes(... o '#tag')` | gemas, entradas de botín, invasores, élites | Biomas permitidos. |
| `.stages(...)` | gemas, entradas de botín, invasores, élites | Fases (stages) necesarias. |
| `.field(clave, valor)` | todos | Pone un campo JSON de primer nivel cualquiera. |
| `event.remove(id)` | todas las categorías | Quita una entrada que ya existe. |

Todos los builders tienen además `.json(...)`, que combina campos JSON en bruto para lo que no tenga método propio (recibe un objeto, así que es mejor usar `.field()`).

```js
ApotheosisEvents.registry('affix_loot_entries', event => {
  event.create('kubejs:diamond_axe')
    .item('minecraft:diamond_axe')
    .weight(10).quality(1)                       // mismo peso en todos los tiers
    .tiers('ascent', 'summit')                   // tiers de mundo permitidos
    .stages('kubejs:late_game')                  // fases necesarias
    .biomes('#c:is_hot')                         // biomas permitidos
    .field('rarities', ['apotheosis:rare'])      // campo JSON cualquiera
})
```

#### Gemas (`gems`)

Clases de bonus: una categoría de botín (`'bow'`, `'apotheosis:shield'`, ...), un grupo del mod (`armor`, `core_armor`, `lower_armor`, `light_weapon`, `ranged_weapon`, `tools`, `weapon_or_tool`, `weapons`, `anything`) o un grupo declarado con `.gemClass(clave, ...categorías)`. Categorías de botín: `helmet`, `chestplate`, `leggings`, `boots`, `shield`, `melee_weapon`, `trident`, `bow`, `breaker`, `shears`.

Valores por pureza: una lista de menor a mayor `[cracked, chipped, flawed, normal, flawless, perfect]` (`null` salta una pureza) o un solo número para todas.

| Método | Descripción | Por defecto |
|---|---|---|
| `.displayName('...')` | Nombre (clave `item.apotheosis.gem.<id>`). | - |
| `.texture('...')` | Textura propia. | textura genérica de gema de Apotheosis |
| `.minPurity(pureza)` | Pureza mínima. | `cracked` |
| `.unique()` / `.unique(bool)` | Una por ítem. | `false` |
| `.gemClass(clave, ...categorías)` | Clase de gema propia (clave de tooltip `gem_class.<clave>`). | - |
| `.attribute(clase, atributo, operación, valores)` | Bonus de atributo. | - |
| `.allStats(clase, operación, valores, ...atributos)` | El mismo bonus en varios atributos. | - |
| `.multiAttribute(clase, descripción, m => m.modifier(atributo, operación, valores) ...)` | Varios modificadores en un bonus. | - |
| `.durability(clase, valores)` | Bonus de durabilidad. | - |
| `.damageReduction(clase, tipo, valores)` | Reducción de daño: `physical`, `magic`, `fire`, `fall`, `explosion`, `projectile`, `lightning`. | - |
| `.enchantment(clase, encantamiento[, modo], valores)` | Bonus de encantamiento; modo `single` (por defecto), `existing` o `global`. | `single` |
| `.mobEffect(clase, efecto, objetivo, e => ...)` | Efecto de poción; dentro: `.value(pureza, duración, amplificador[, enfriamiento])` y `.stacking(máx)`. | - |
| `.bonus(tipo, clase)` | Cualquier otro tipo de bonus (los de clase fija llevan `null`). | - |
| `.bonusField(clave, valor)` | Campo en bruto del último bonus. | - |
| `.bonusValue(pureza, clave, valor)` | `values.<pureza>.<clave>` del último bonus. | - |

```js
ApotheosisEvents.registry('gems', event => {
  event.create('kubejs:ruby')
    .displayName('Ruby Gem')
    .texture('kubejs:item/gems/ruby')
    .weight(40).quality(1.5)
    .dimensions('minecraft:the_nether')           // restricciones
    .minPurity('chipped')
    .unique()                                     // una por ítem
    .gemClass('heavy', 'melee_weapon', 'breaker') // clase de gema propia
    .attribute('heavy', 'minecraft:generic.attack_damage', 'add_value', [null, 1, 2, 3, 4, 6])
    .attribute('core_armor', 'minecraft:generic.max_health', 'add_value', [null, 2, 4, 6, 8, 12])
    .durability('shears', [0.1, 0.15, 0.2, 0.25, 0.3, 0.4])
    .damageReduction('helmet', 'fire', [null, null, null, 0.1, 0.15, 0.25])
    .enchantment('boots', 'minecraft:feather_falling', 'existing', [null, null, null, 1, null, 2])
    .enchantment('shield', 'minecraft:unbreaking', [1, 1, 2, 2, 3, 3])                    // modo single
    .mobEffect('bow', 'minecraft:slowness', 'arrow_target', e => e
      .value('flawed', 60, 0, 40)                 // pureza, duración, amplificador, enfriamiento
      .value('perfect', 100, 1)
      .stacking(3))                               // se acumula al reaplicar, hasta amplificador 3
    .multiAttribute('trident', 'bonus.apotheosis:multi_attr.desc.and', m => m
      .modifier('minecraft:generic.attack_speed', 'add_multiplied_total', [0.05, 0.1, 0.15, 0.2, 0.25, 0.3])
      .modifier('minecraft:generic.movement_speed', 'add_multiplied_total', [-0.05, -0.05, -0.05, -0.05, -0.05, -0.05]))

  event.create('kubejs:prism')
    .tierWeight('ascent', 20, 1).tierWeight('summit', 40, 2).tierWeight('pinnacle', 60, 2)
    .biomes('#c:is_snowy')
    .allStats('armor', 'add_multiplied_base', [0.01, 0.02, 0.03, 0.04, 0.05, 0.08],
      'minecraft:generic.armor', 'minecraft:generic.armor_toughness', 'minecraft:generic.max_health')
    .bonus('anti_gravity_arrow', 'bow')           // cualquier otro tipo de bonus: tipo, clase
      .bonusField('min_purity', 'flawless')       // campo en bruto del último bonus
    .bonus('leech_block', null)                   // los tipos de clase fija llevan null
      .bonusValue('normal', 'heal_factor', 0.2)   // values.<pureza>.<campo> del último bonus
      .bonusValue('normal', 'cooldown', 100)
    .unique(false)                                // igual que .field('unique', false)

  event.remove('apotheosis:core/ballast')
})
```

#### Entradas de botín con afijos (`affix_loot_entries`)

| Método | Descripción | Por defecto |
|---|---|---|
| `.item(id)` | El ítem. | - |
| `.rarities(...)` | Rarezas posibles. | según el tier del mundo |

```js
ApotheosisEvents.registry('affix_loot_entries', event => {
  event.create('kubejs:netherite_sword')
    .item('minecraft:netherite_sword')
    .tierWeight('summit', 10, 1).tierWeight('pinnacle', 20, 2)
    .rarities('apotheosis:epic', 'apotheosis:mythic')
    .dimensions('minecraft:the_nether')

  event.create('kubejs:mace').item('minecraft:mace').weight(5)
  event.remove('apotheosis:golden_sword')
})
```

#### Invasores / jefes (`invaders`)

| Método | Descripción | Por defecto |
|---|---|---|
| `.entity(id)` | Entidad del jefe. | - |
| `.size(ancho, alto)` | Espacio necesario para aparecer. | `0.6 x 1.95` |
| `.name('...')` | Nombre fijo. | - |
| `.randomName()` | Nombre aleatorio. | - |
| `.nameComponent(Text...)` | Nombre como componente de texto. | - |
| `.bonusLoot(...tablas)` | Tablas de botín extra. | - |
| `.gearSets(tier, ...conjuntos)` | Ids de conjuntos o `'#tags'` para un tier. | - |
| `.allTierGearSets(...conjuntos)` | Los mismos conjuntos en todos los tiers. | - |
| `.nbt('{...}')` | NBT de la entidad como SNBT. | - |
| `.mount(entidad[, nbt])` | Montura. | - |
| `.supportingEntity(entidad[, x, y, z])` / `.supportingEntity(entidad, nbt, x, y, z)` | Mobs de apoyo con su desplazamiento. | - |
| `.finalizeSpawn(bool)` | Ejecuta la finalización de aparición vanilla. | - |
| `.spawnTypes(...)` / `.excludedSpawnTypes(...)` | Tipos de aparición permitidos / excluidos. | - |
| `.stats(rareza, s => ...)` | Una entrada por rareza que puede salir. | - |

Dentro de `.stats(...)`:

| Método | Descripción |
|---|---|
| `.enchantChance(p)` | Probabilidad de que cada ítem sin afijos salga encantado. |
| `.enchantmentLevels(primario, secundario)` | Niveles de encantamiento del ítem con afijos / del resto. |
| `.effect(efecto, amplificador[, probabilidad])` | Efecto de poción. |
| `.attribute(atributo, operación, valor)` / `.attribute(atributo, operación, mín, máx)` | Modificador de atributo (fijo o aleatorio). |

```js
ApotheosisEvents.registry('invaders', event => {
  event.create('kubejs:frost_king')
    .entity('minecraft:stray')
    .size(0.75, 2.2)                              // espacio necesario
    .name('The Frost King')
    .tierWeight('frontier', 30, 0.1).tierWeight('ascent', 50, 0.1).tierWeight('summit', 50, 0.1)
    .dimensions('minecraft:overworld').biomes('#c:is_snowy')
    .bonusLoot('apotheosis:entity/boss_drops')    // tablas de botín extra
    .gearSets('frontier', '#frontier_ranged')     // ids o '#tags' de conjuntos, por tier
    .gearSets('ascent', '#ascent_ranged', 'kubejs:frost_gear')
    .allTierGearSets('kubejs:frost_gear')         // los mismos en todos los tiers
    .nbt('{Glowing:1b}')                          // NBT como SNBT
    .mount('minecraft:skeleton_horse')
    .supportingEntity('minecraft:stray', 1, 0, 1) // mobs extra (desplazamiento x, y, z)
    .finalizeSpawn(false)
    .excludedSpawnTypes('spawn_egg')
    .stats('apotheosis:rare', s => s              // una entrada por rareza
      .enchantChance(0.3)
      .enchantmentLevels(25, 15)
      .effect('minecraft:resistance', 0)          // efecto, amplificador
      .effect('minecraft:speed', 1, 0.5)          // efecto, amplificador, probabilidad
      .attribute('minecraft:generic.max_health', 'add_value', 40, 70)   // mín..máx aleatorio
      .attribute('minecraft:generic.knockback_resistance', 'add_value', 0.5))
    .stats('apotheosis:epic', s => s
      .enchantmentLevels(35, 20)
      .attribute('minecraft:generic.max_health', 'add_value', 70, 100)
      .attribute('apothic_attributes:projectile_damage', 'add_multiplied_base', 0.3, 0.6))

  event.create('kubejs:nameless_rider')
    .entity('minecraft:zombie')
    .randomName()                                 // nombre aleatorio
    .mount('minecraft:zombie_horse', '{Tame:1b}') // montura con NBT
    .supportingEntity('minecraft:zombie', '{IsBaby:1b}', 1, 0, -1) // mob de apoyo con NBT
    .spawnTypes('natural')                        // solo apariciones naturales
    .weight(20)

  event.create('kubejs:storm_caller')
    .entity('minecraft:evoker')
    .nameComponent(Text.translate('boss.kubejs.storm_caller').aqua()) // nombre como componente
    .weight(10)

  event.remove('apotheosis:overworld/bogged')
})
```

#### Élites (`elites`)

Aceptan los métodos de los invasores para nombre, peso y mobs de apoyo, más:

| Método | Descripción | Por defecto |
|---|---|---|
| `.entities(...)` | Ids o un `'#tag'`. | - |
| `.successChance(p)` | Probabilidad de que un mob normal se convierta. | `0.05` |
| `.affixItem(probabilidad, ...rarezas)` | Probabilidad de llevar un ítem con afijos y rarezas opcionales. | - |
| `.stats(s => ...)` | Estadísticas (mismos métodos que en los invasores). | - |

```js
ApotheosisEvents.registry('elites', event => {
  event.create('kubejs:pig_lord')
    .entities('minecraft:pig')
    .successChance(0.02)
    .name('Pig Lord').weight(100)
    .supportingEntity('minecraft:pig')
    .affixItem(0.5, 'apotheosis:rare', 'apotheosis:epic')
    .stats(s => s
      .attribute('minecraft:generic.max_health', 'add_value', 60)
      .attribute('minecraft:generic.scale', 'add_value', 0.5)
      .effect('minecraft:fire_resistance', 0))
})
```

#### Conjuntos de equipo (`gear_sets`)

Se eligen por id o por tag.

| Método | Descripción |
|---|---|
| `.tags(...)` | Tags del conjunto (los jefes los usan como `'#tag'`). |
| `.mainhand(ítem, peso[, probabilidadDeSoltar])` | Mano principal (repetible). |
| `.offhand(...)`, `.helmet(...)`, `.chestplate(...)`, `.leggings(...)`, `.boots(...)` | Igual para cada ranura. |

```js
ApotheosisEvents.registry('gear_sets', event => {
  event.create('kubejs:frost_gear')
    .weight(20).quality(1)
    .tags('frost', 'ascent_ranged')               // los jefes los usan como '#frost'
    .mainhand('minecraft:bow', 10)                // ítem, peso
    .mainhand('minecraft:crossbow', 5, 0.1)       // ítem, peso, probabilidad de soltar
    .offhand('minecraft:snowball', 1)
    .helmet('minecraft:chainmail_helmet', 10)
    .chestplate('minecraft:iron_chestplate', 10)
    .leggings('minecraft:chainmail_leggings', 10)
    .boots('minecraft:leather_boots', 10)
})
```

#### Rarezas (`rarities`)

Añade también una receta de reforjado y una de salvaging para su material.

| Método | Descripción |
|---|---|
| `.displayName('...')` | Nombre (clave `rarity.<id>`). |
| `.color('#FF4500' o 0xFF4500)` | Color. |
| `.material(ítem)` | Material de reforjado / salvaging. |
| `.sortIndex(n)` | Orden (las del mod: common 300 ... mythic 700). |
| `.invaderSound(sonido)` | Sonido de los invasores de esta rareza. |
| `.affix('stat' \| 'basic_effect' \| 'ability')` | Un afijo garantizado (repetible). |
| `.chancedAffix(probabilidad, tipo)` | Un afijo con probabilidad. |
| `.sockets(mín, máx)` | Sockets. |
| `.durability(mín, máx)` | Durabilidad. |
| `.componentRule(componente, valor)` | Regla `apotheosis:component`. |

También existe `.rule(...)`, que recibe una regla JSON en bruto.

```js
ApotheosisEvents.registry('rarities', event => {
  event.create('kubejs:legendary')
    .displayName('Legendary')
    .color('#FF4500')                             // o 0xFF4500
    .material('minecraft:nether_star')            // material de reforjado / salvaging
    .sortIndex(800)
    .invaderSound('minecraft:entity.wither.spawn')
    .tierWeight('summit', 20, 2).tierWeight('pinnacle', 60, 3)
    .affix('stat').affix('stat').affix('stat')
    .affix('basic_effect').affix('ability')
    .chancedAffix(0.5, 'ability')
    .sockets(2, 4)
    .durability(0.4, 0.7)
    .componentRule('minecraft:rarity', 'epic')
})
```

#### Afijos (`affixes`)

Nombres: `.displayName()` (prefijo) y `.suffix()`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.attribute(atributo, operación)` | Afijo de atributo (`add_value`, `add_multiplied_base`, `add_multiplied_total`). | - |
| `.mobEffect(efecto, objetivo)` | Afijo de efecto de poción. | - |
| `.damageReduction(tipo)` | Afijo de reducción de daño. | - |
| `.enchantment(encantamiento[, modo])` | Afijo de encantamiento (`single`, `existing`, `global`). | `single` |
| `.type(tipo)` | Cualquier otro tipo de afijo (con campos en bruto vía `.field()`). | - |
| `.affixType('stat' \| 'basic_effect' \| 'ability')` | Tipo de afijo. | `stat` para atributos, `basic_effect` el resto |
| `.categories(...)` | Categorías de botín (vacío = todas). | todas |
| `.value(rareza, mín, máx[, paso])` / `.value(rareza, valor)` | Valor por rareza (rango o constante). | - |
| `.effectValue(rareza, duraciónMín, duraciónMáx, amplificador[, enfriamiento])` | Valor de un afijo de efecto. | - |
| `.stacking(máx)` | Se acumula hasta ese amplificador. | - |
| `.exclusiveWith(...)` | Afijos incompatibles. | - |
| `.displayName('...')` / `.suffix('...')` | Prefijo / sufijo del nombre. | - |

```js
ApotheosisEvents.registry('affixes', event => {
  event.create('kubejs:armor/attribute/stalwart')
    .attribute('minecraft:generic.armor_toughness', 'add_value')
    .categories('chestplate', 'leggings')
    .value('apotheosis:rare', 1, 2)                               // mín, máx
    .value('apotheosis:epic', 2, 4, 0.5)                          // mín, máx, paso
    .value('apotheosis:mythic', 5)                                // constante
    .affixType('stat')
    .weight(25).quality(0.1)
    .exclusiveWith('apotheosis:armor/attribute/adamantine')
    .displayName('Stalwart').suffix('of the Bulwark')

  event.create('kubejs:sword/mob_effect/chilling')
    .mobEffect('minecraft:slowness', 'attack_target')
    .categories('melee_weapon')
    .effectValue('apotheosis:uncommon', 40, 80, 0, 200)          // duración mín, máx, amplificador, enfriamiento
    .effectValue('apotheosis:epic', 60, 100, 1)
    .stacking(3)
    .displayName('Chilling').suffix('of Frost')

  event.create('kubejs:armor/dmg_reduction/insulated')
    .damageReduction('lightning')
    .categories('helmet', 'chestplate')
    .value('apotheosis:rare', 0.1, 0.2).value('apotheosis:mythic', 0.25, 0.4)
    .displayName('Insulated').suffix('of Grounding')

  event.create('kubejs:breaker/enchantment/delving')
    .enchantment('minecraft:efficiency', 'existing')
    .categories('breaker')
    .value('apotheosis:epic', 1, 2).value('apotheosis:mythic', 2, 3)
    .affixType('ability')

  event.create('kubejs:breaker/telepathic')
    .type('apotheosis:telepathic')                                // cualquier otro tipo + campos en bruto
    .affixType('basic_effect')
    .field('rarities', ['apotheosis:epic', 'apotheosis:mythic'])

  event.remove('apotheosis:armor/attribute/adamantine')
})
```

---

### Recetas (server_scripts)

Quitar recetas funciona como siempre: `event.remove('apotheosis:salvaging/other/chain_armor')`.

#### Ingredientes especiales: `ApotheosisIngredients`

| Función | Ingrediente |
|---|---|
| `ApotheosisIngredients.affixItem(rareza)` | Cualquier ítem con afijos de esa rareza. |
| `ApotheosisIngredients.gem(pureza)` | Cualquier gema de esa pureza. |
| `ApotheosisIngredients.gem(pureza, ...ids)` | Gemas concretas de esa pureza. |
| `ApotheosisIngredients.spawnEgg()` | Cualquier huevo de aparición. |

#### Mesa de salvaging: `salvaging`

`event.recipes.apotheosis.salvaging(entrada)` con salidas añadidas por métodos, o `event.recipes.apotheosis.salvaging(salidas, entrada)` con las salidas primero: `'ítem'` (1), `'3x ítem'` (1-3), `'0-2x ítem'` (0-2).

| Método | Descripción |
|---|---|
| `.output(ítem, mín, máx)` / `.output(ítem, cantidad)` | Añade una salida. |

```js
event.recipes.apotheosis.salvaging('minecraft:chainmail_helmet')
  .output('minecraft:chain', 1, 3)
  .output('minecraft:iron_nugget', 2)
event.recipes.apotheosis.salvaging(['1-4x apotheosis:arcane_sands', '0-1x minecraft:nether_star'], ApotheosisIngredients.affixItem('kubejs:legendary'))
event.recipes.apotheosis.salvaging('2x apotheosis:gem_dust', ApotheosisIngredients.gem('flawless'))
event.recipes.apotheosis.salvaging('apotheosis:gem_dust', ApotheosisIngredients.gem('perfect', 'apotheosis:core/splendor'))
event.recipes.apotheosis.salvaging('minecraft:egg', ApotheosisIngredients.spawnEgg())
```

#### Mesa de reforjado: `reforging`

`event.recipes.apotheosis.reforging(rareza[, costeMaterial, costeSigilo, costeNiveles])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.materialCost(1-99)` | Coste de material. | `2` |
| `.sigilCost(0-99)` | Coste de sigilos. | `1` |
| `.levelCost(n)` / `.xpCost(n)` | Coste de niveles. | `10` |
| `.tables(...)` | Bloques permitidos (también un solo `'#tag'`). | `simple_reforging_table` + `reforging_table` |

```js
event.recipes.apotheosis.reforging('kubejs:legendary', 3, 5, 40)
  .tables('apotheosis:reforging_table')
event.recipes.apotheosis.reforging('apotheosis:rare')
  .materialCost(2).sigilCost(1).levelCost(15)
event.recipes.apotheosis.reforging('apotheosis:epic').xpCost(25) // igual que .levelCost()
```

#### Mesa de tallado: `purity_upgrade` y `basic_gem_cutting`

- `event.recipes.apotheosis.purity_upgrade(pureza, [alternativasIzquierda], [alternativasDerecha])` (ingredientes con cantidad).
- `event.recipes.apotheosis.basic_gem_cutting(salida, base, [arriba], [izquierda], [derecha])`.

```js
event.recipes.apotheosis.purity_upgrade('chipped', ['3x apotheosis:gem_dust'], ['9x minecraft:amethyst_shard', '3x minecraft:diamond'])
event.recipes.apotheosis.basic_gem_cutting('minecraft:diamond', 'minecraft:coal_block', ['4x apotheosis:gem_dust'], ['minecraft:blaze_powder'], ['minecraft:ghast_tear'])
```

#### Mejora de herrería con cantidad: `sized_upgrade_recipe`

`event.recipes.apotheosis.sized_upgrade_recipe(resultado, plantilla, base, añadido)`

```js
event.recipes.apotheosis.sized_upgrade_recipe('minecraft:diamond_pickaxe', 'apotheosis:diamond_upgrade_smithing_template', 'minecraft:golden_pickaxe', '3x #c:gems/diamond')
```

#### Añadir sockets: `add_sockets`

`event.recipes.apotheosis.add_sockets(ítem[, máxSockets])`: un ítem que añade un socket en la mesa de herrería.

| Método | Descripción | Por defecto |
|---|---|---|
| `.maxSockets(0-16)` | Máximo de sockets. | `3` |

```js
event.recipes.apotheosis.add_sockets('minecraft:echo_shard', 4)
event.recipes.apotheosis.add_sockets('apotheosis:sigil_of_socketing').maxSockets(2)
```

#### Amuletos de poción: `potion_charm_crafting`

`event.recipes.apotheosis.potion_charm_crafting([patrón], { A: 'ítem' })`: patrón con una poción; el resultado es un amuleto de esa poción.

```js
event.recipes.apotheosis.potion_charm_crafting(['GPG', 'GPG', 'GPG'], { G: 'minecraft:gold_ingot', P: 'minecraft:potion' })
```

#### Recetas especiales sin campos

Para volver a añadirlas después de quitar las del mod:

```js
event.recipes.apotheosis.socketing()
event.recipes.apotheosis.withdrawal()
event.recipes.apotheosis.supremacy()
event.recipes.apotheosis.unnaming()
event.recipes.apotheosis.malice()
```

---


---

<a id="ae2"></a>


## Applied Energistics 2

Recetas para todas las máquinas y mecánicas de AE2 (inscriber, charger, transformación en el mundo, entropy manipulator, munición del matter cannon, cuchillo de corte de cuarzo, mejora y desmontaje de celdas, unidades de crafteo), registro de celdas de almacenamiento, componentes y celdas espaciales nuevas, y ajustes del meteorito.

Además, KubeJS Infinity Extras añade categorías de JEI para el inscriber, el charger, la transformación, el entropy manipulator y el matter cannon (AE2 19.x no trae plugin de JEI), y los ítems que se pueden transformar en lava ya no se queman al caer en ella.

**Mods necesarios:** Applied Energistics 2 19.2.x (y GuideME, que AE2 ya pide).

| Parte | Carpeta |
|---|---|
| Registro de celdas y componentes (`AE2Events.registry`, `StartupEvents.registry`) | `kubejs/startup_scripts/` |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |
| Meteorito (`AE2Events.meteorite`) | `kubejs/server_scripts/` |

---

### Registros (startup_scripts)

Todos los builders aceptan también las opciones normales de ítems de KubeJS (`.displayName()`, `.rarity()`, `.texture()`, ...).

Nombres: `.displayName('...')` pone el nombre en `en_us`; `.lang('clave')` usa tu propia clave de traducción (en `kubejs/assets/<ns>/lang/<idioma>.json`). Si no pones ninguno, el nombre en inglés se genera a partir del id. Los ids sin espacio de nombres reciben `kubejs`.

#### Celdas de almacenamiento: `AE2Events.registry('storage_cells', ...)`

Celdas de AE2 reales: funcionan en drives, ME chests, el cell workbench, tienen LED y tooltip de bytes y tipos.

| Método | Descripción | Por defecto |
|---|---|---|
| `.itemCell()` | La celda guarda ítems. | sí (ítems) |
| `.fluidCell()` | La celda guarda fluidos. | - |
| `.keyType('ae2:i')` | Cualquier tipo de clave de AE (`'ae2:i'` ítems, `'ae2:f'` fluidos o tipos de addons). | `ae2:i` |
| `.kilobytes(n)` / `.capacity(n)` | Capacidad en kilobytes (son el mismo método). | `1` |
| `.bytesPerType(n)` | Bytes que gasta cada tipo. | `kilobytes * 8` (regla de AE2) |
| `.totalTypes(n)` | Tipos distintos que caben (1-63). | `63` en ítems, `18` en el resto |
| `.idleDrain(n)` | Consumo en AE/t dentro de un drive. | de `0.5` (1k) a `2.5` (256k) |
| `.driveModel('ae2:block/drive/cells/256k_item_cell')` | Modelo que se ve dentro de los drives. | el tier de AE2 más parecido |
| `.upgrade('ae2:speed_card', 1)` | Carta de mejora extra aceptada (con su cantidad máxima). | - |
| `.noDefaultUpgrades()` | Quita las cartas por defecto (fuzzy, inverter, equal distribution, void). | con cartas |
| `.texture('kubejs:item/...')` | Textura propia. | carcasa de AE2 del tier más parecido + capa del LED |
| `.lang('clave')` | Clave de traducción propia. | nombre generado |

```js
AE2Events.registry('storage_cells', event => {
  event.create('kubejs:item_storage_cell_1m')  // id (los nombres sin espacio de nombres reciben "kubejs")
    .displayName('1M ME Item Storage Cell')
    .itemCell()                               // por defecto: guarda ítems
    .kilobytes(1024)                          // alias .capacity(); por defecto 1
    .bytesPerType(8192)                       // por defecto kilobytes * 8 (regla de AE2)
    .totalTypes(63)                           // 1-63; por defecto 63 en ítems, 18 en el resto
    .idleDrain(3.0)                           // AE/t en un drive
    .driveModel('ae2:block/drive/cells/256k_item_cell')
    .upgrade('ae2:speed_card', 1)             // carta de mejora extra aceptada (cantidad máxima)

  event.create('kubejs:fluid_storage_cell_1m')
    .displayName('1M ME Fluid Storage Cell')
    .fluidCell()                              // guarda fluidos
    .capacity(1024)
    .texture('kubejs:item/fluid_storage_cell_1m')

  event.create('kubejs:tiny_item_cell')
    .lang('ae2cells.kubejs.tiny_cell')        // clave de traducción propia
    .keyType('ae2:i')
    .kilobytes(1)
    .totalTypes(5)
    .noDefaultUpgrades()                      // sin cartas fuzzy / inverter / equal distribution / void
})
```

#### Componentes de almacenamiento: `AE2Events.registry('storage_components', ...)`

La pieza de crafteo de una celda.

| Método | Descripción | Por defecto |
|---|---|---|
| `.kilobytes(n)` / `.capacity(n)` | Capacidad en kilobytes. | `1` |
| `.texture('...')` | Textura propia. | el componente de AE2 más parecido |
| `.lang('clave')` | Clave de traducción propia. | nombre generado |

```js
AE2Events.registry('storage_components', event => {
  event.create('kubejs:cell_component_1m')
    .lang('ae2cells.kubejs.component_1m')    // o .displayName('1M ME Storage Component')
    .kilobytes(1024)

  event.create('kubejs:cell_component_16m')
    .capacity(16384)                          // igual que .kilobytes()
    .texture('kubejs:item/cell_component_16m') // textura propia
})
```

#### Celdas espaciales: `AE2Events.registry('spatial_cells', ...)`

| Método | Descripción | Por defecto |
|---|---|---|
| `.size(n)` / `.maxRegion(n)` | Lado de la mayor región n x n x n que guarda. | `2` |
| `.texture('...')` | Textura propia. | - |
| `.lang('clave')` | Clave de traducción propia. | nombre generado |

```js
AE2Events.registry('spatial_cells', event => {
  event.create('kubejs:spatial_storage_cell_64')
    .lang('ae2cells.kubejs.spatial_64')
    .size(64)                                 // alias .maxRegion()

  event.create('kubejs:spatial_storage_cell_32')
    .maxRegion(32)                            // igual que .size()
    .texture('kubejs:item/spatial_storage_cell_32') // textura propia
})
```

#### Los mismos builders desde el registro normal de ítems

Tipos: `ae2:storage_cell`, `ae2:storage_component`, `ae2:spatial_cell`.

```js
StartupEvents.registry('item', event => {
  event.create('kubejs:item_storage_cell_4m', 'ae2:storage_cell').kilobytes(4096)
  event.create('kubejs:cell_component_4m', 'ae2:storage_component').kilobytes(4096)
  event.create('kubejs:spatial_storage_cell_256', 'ae2:spatial_cell').size(256)
})
```

---

### Recetas (server_scripts)

Todas van dentro de `ServerEvents.recipes(event => { ... })`.

#### Inscriber

`event.recipes.ae2.inscriber(resultado, centro[, modo])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.top(ingrediente)` | Prensa / ingrediente de arriba. | vacío |
| `.bottom(ingrediente)` | Prensa / ingrediente de abajo. | vacío |
| `.middle(ingrediente)` | Cambia el ingrediente del centro. | el de la firma |
| `.inscribe()` | Modo inscribe: las prensas de arriba y abajo se conservan. | sí |
| `.press()` | Modo press: se gastan todas las ranuras. | - |
| `.mode('inscribe' \| 'press')` | Lo mismo que los dos anteriores. | `'inscribe'` |

```js
event.recipes.ae2.inscriber('kubejs:cell_component_1m', 'ae2:cell_component_256k')
  .top('ae2:engineering_processor')
  .bottom('ae2:calculation_processor')
  .press()

event.recipes.ae2.inscriber('ae2:printed_silicon', '#c:silicon')
  .top('ae2:silicon_press')                 // la prensa se conserva (modo inscribe)

event.recipes.ae2.inscriber('4x ae2:sky_dust', 'ae2:sky_stone_block') // solo la ranura del centro (moler)
  .inscribe()

event.recipes.ae2.inscriber('ae2:logic_processor', 'minecraft:redstone', 'press')
  .top('ae2:printed_logic_processor')
  .bottom('ae2:printed_silicon')

// .middle() cambia el ingrediente del centro y .mode() elige el modo con texto
event.recipes.ae2.inscriber('ae2:printed_calculation_processor', 'minecraft:stone')
  .middle('ae2:certus_quartz_crystal')
  .top('ae2:calculation_processor_press')
  .mode('inscribe')
```

#### Charger

`event.recipes.ae2.charger(resultado, ingrediente)` (sin métodos extra).

```js
event.recipes.ae2.charger('minecraft:glowstone_dust', 'minecraft:redstone')
```

#### Transformación en el mundo

`event.recipes.ae2.transform(resultado, [ingredientes])`. Por defecto los ítems se tiran al agua.

| Método | Descripción | Por defecto |
|---|---|---|
| `.water()` | Los ítems se tiran al agua (igual que sin método). | sí |
| `.explosion()` | Los ítems tienen que estar en una explosión. | - |
| `.fluid('#minecraft:lava')` | Los ítems se tiran a un fluido de ese tag (el `#` es opcional). | - |

```js
event.recipes.ae2.transform('2x ae2:fluix_crystal', ['ae2:charged_certus_quartz_crystal', 'minecraft:redstone', 'minecraft:quartz'])

event.recipes.ae2.transform('minecraft:nether_star', ['ae2:singularity', 'minecraft:wither_skeleton_skull'])
  .explosion()

event.recipes.ae2.transform('minecraft:magma_cream', ['minecraft:slime_ball'])
  .fluid('#minecraft:lava')                 // se tira a un fluido de este tag (# opcional)

event.recipes.ae2.transform('minecraft:clay_ball', ['minecraft:sand'])
  .water()                                  // agua explícita (igual que sin método)
```

#### Entropy manipulator

`event.recipes.ae2.entropy(bloqueResultado, bloqueEntrada)` o `event.recipes.ae2.entropy(bloqueEntrada)`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.mode('heat' \| 'cool')` | Calentar o enfriar. | `'heat'` |
| `.heat()` / `.cool()` | Atajos de `.mode('heat')` / `.mode('cool')`. | - |
| `.inputBlock(bloque)` | Bloque de entrada. | el de la firma |
| `.inputFluid(fluido)` | La entrada es un fluido en vez de un bloque. | - |
| `.inputProperty('age', 7)` | Propiedad de estado exigida: un valor o una lista `['1', '2', '3']`. | - |
| `.inputPropertyRange('age', 0, 6)` | Rango de valores aceptados (incluido). | - |
| `.outputBlock(bloque)` | Bloque resultante. | el de la firma |
| `.outputFluid(fluido)` | El resultado es un fluido. | - |
| `.outputProperty('age', 0)` | Propiedad de estado del resultado. | - |
| `.keepProperties()` | Copia las propiedades que coincidan (por ejemplo `axis`) del bloque de entrada. | no |
| `.drops(ítems)` | Ítems que se sueltan además. | ninguno |

```js
event.recipes.ae2.entropy('minecraft:netherrack', 'minecraft:magma_block')
  .mode('cool')

event.recipes.ae2.entropy('minecraft:oak_log')
  .mode('heat')
  .outputBlock('minecraft:stripped_oak_log')
  .keepProperties()                         // copia el estado (axis) del bloque de entrada

event.recipes.ae2.entropy('minecraft:water')
  .mode('cool')
  .inputFluid('minecraft:water')            // la entrada es un fluido
  .outputBlock('minecraft:blue_ice')

event.recipes.ae2.entropy('minecraft:wheat')
  .mode('heat')
  .inputProperty('age', 7)                  // un único valor aceptado
  .outputBlock('minecraft:wheat')
  .outputProperty('age', 0)
  .drops('2x minecraft:bread')

event.recipes.ae2.entropy('minecraft:carrots')
  .mode('cool')
  .inputPropertyRange('age', 0, 6)          // rango incluido
  .outputBlock('minecraft:carrots')
  .outputProperty('age', 7)

event.recipes.ae2.entropy('minecraft:snow')
  .mode('heat')
  .inputProperty('layers', ['1', '2', '3']) // lista de valores aceptados
  .outputFluid('minecraft:water')           // el resultado es un fluido

event.recipes.ae2.entropy('minecraft:sponge', 'minecraft:wet_sponge')
  .heat()                                   // atajo de .mode('heat')
  .drops('minecraft:water_bucket')          // ítems que se sueltan además

event.recipes.ae2.entropy('minecraft:obsidian')
  .cool()                                   // atajo de .mode('cool')
  .inputBlock('minecraft:crying_obsidian')  // cambia el bloque de entrada
```

#### Munición del matter cannon

`event.recipes.ae2.matter_cannon(munición[, peso])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.weight(n)` | Peso de la munición (AE2 usa la masa atómica). | `32` |

```js
event.recipes.ae2.matter_cannon('#c:nuggets/uranium', 238.03)
event.recipes.ae2.matter_cannon('minecraft:flint')
  .weight(12)
```

#### Cuchillo de corte de cuarzo

`event.recipes.ae2.quartz_cutting(resultado, [ingredientes])`: crafteo sin forma en el que el cuchillo recibe daño en vez de gastarse.

```js
event.recipes.ae2.quartz_cutting('4x minecraft:stick', ['ae2:certus_quartz_cutting_knife', '#minecraft:planks'])
```

#### Mejora de celdas

`event.recipes.ae2.storage_cell_upgrade(celdaResultado, celdaEntrada, componenteEntrada, componenteResultado)`: al craftear la celda con un componente mayor se cambian; el componente viejo se devuelve.

```js
event.recipes.ae2.storage_cell_upgrade('kubejs:item_storage_cell_1m', 'ae2:item_storage_cell_256k', 'kubejs:cell_component_1m', 'ae2:cell_component_256k')
```

#### Desmontaje de celdas

`event.recipes.ae2.storage_cell_disassembly([ítems], celda)`: Mayús + clic derecho con una celda vacía la separa en esos ítems.

```js
event.recipes.ae2.storage_cell_disassembly(['ae2:item_cell_housing', 'kubejs:cell_component_1m'], 'kubejs:item_storage_cell_1m')
```

#### Transformación de unidades de crafteo

`event.recipes.ae2.crafting_unit_transform(bloqueMejorado, ítemMejora)`: clic derecho en una crafting unit con el ítem.

```js
event.recipes.ae2.crafting_unit_transform('ae2:256k_crafting_storage', 'kubejs:cell_component_1m')
```

#### Crafteo de las celdas nuevas

Las celdas y componentes registrados se craftean con recetas normales:

```js
event.shapeless('kubejs:item_storage_cell_4m', ['ae2:item_cell_housing', 'kubejs:cell_component_4m'])
event.recipes.ae2.storage_cell_disassembly(['ae2:item_cell_housing', 'kubejs:cell_component_4m'], 'kubejs:item_storage_cell_4m')

// Celdas espaciales: la celda espacial anterior + un componente espacial de 128³ en el inscriber
event.recipes.ae2.inscriber('kubejs:spatial_storage_cell_64', 'ae2:spatial_storage_cell_16')
  .top('ae2:spatial_cell_component_128')
  .bottom('ae2:engineering_processor')
  .press()
```

---

### Meteorito: `AE2Events.meteorite(event => { ... })` (server_scripts)

Cambia lo que da el cubo misterioso del centro del meteorito, o pone un contenedor en su lugar, y ajusta la forma de los meteoritos. Se ejecuta en cada `/reload`, antes de que se generen chunks nuevos.

- El cambio de botín vale para todos los cubos que se minen a partir de ahora.
- El contenedor y la forma solo afectan a los meteoritos generados **después** del cambio.
- El botín empieza con el de AE2: todas las prensas de `#ae2:inscriber_presses` y la guía (la guía no con toque de seda).

Todos los métodos se encadenan sobre `event`.

#### Botín

| Método | Descripción | Por defecto |
|---|---|---|
| `.addItem('minecraft:diamond', 2)` | Añade una entrada con cantidad fija. También vale `'3x minecraft:iron_ingot'` o un tag `'#c:gems'`. | cantidad `1` |
| `.removeItem(ítem)` | Quita una entrada. Quitar una prensa divide el tag de prensas en las 4 prensas de AE2. | - |
| `.replaceItem(de, a)` | Cambia una entrada conservando su cantidad, probabilidad y peso. | - |
| `.clear()` | Quita todas las entradas (también las prensas y la guía de AE2). | - |
| `.count(n)` / `.count(min, max)` | Cantidad (fija o aleatoria, incluida) de la última entrada añadida. | `1` |
| `.chance(0.5)` | Probabilidad (0-1) de la última entrada. | `1` |
| `.weight(w)` | Mueve la última entrada a la reserva con peso. | sin peso |
| `.expand()` | Con un tag: da un ítem aleatorio del tag (sin él, da todos). | todos |
| `.rolls(n)` / `.rolls(min, max)` | Cuántas entradas se sacan de la reserva con peso. | `1` |
| `.silkTouch(false)` | Con `false`, el toque de seda ya no da el propio cubo. | `true` |

#### Contenedor

| Método | Descripción | Por defecto |
|---|---|---|
| `.useChest()` | Pone un cofre en lugar del cubo, lleno con el botín de arriba (tabla `kjsinfinityextras:chests/ae2_meteorite`). Es igual a `.container('minecraft:chest')`. | cubo |
| `.container('minecraft:barrel')` | Cualquier bloque con inventario (cajas de shulker, cajas de otros mods). | - |
| `.useCube()` | Vuelve al cubo misterioso. | sí |
| `.chestLootTable('minecraft:chests/simple_dungeon')` | Rellena el contenedor con otra tabla de botín. | el botín de arriba |
| `.displayName('...')` | Nombre del contenedor. | - |
| `.lang('clave')` | Clave de traducción del nombre del contenedor. | - |

#### Forma del meteorito

| Método | Descripción | Por defecto |
|---|---|---|
| `.meteor_crater(bool)` | `false`: sin cráter (ni lago del cráter). | `true` |
| `.meteor_mysterious(bool)` | `false`: sin cubo misterioso (ni contenedor) en el centro. | `true` |
| `.meteor_budding(bool)` | `false`: sin budding certus quartz de ningún tipo ni brotes de cuarzo. | `true` |
| `.meteor_quartzblock(bool)` | `false`: sin bloques de certus quartz dentro. | `true` |
| `.meteor_dimension(...)` | Más dimensiones donde aparecen: id de dimensión, `'#tag_de_bioma'` o id de bioma (admite varios). | Overworld |

```js
AE2Events.meteorite(event => {
  event
    .removeItem('ae2:calculation_processor_press') // quitar una prensa divide el tag en las 4 prensas de AE2
    .removeItem('ae2:guide')
    .addItem('minecraft:diamond', 2)              // siempre 2 diamantes
    .addItem('3x minecraft:iron_ingot')           // '<cantidad>x <ítem>' también vale
    .addItem('ae2:sky_dust').count(2, 6)          // cantidad aleatoria (incluida)
    .addItem('minecraft:emerald').chance(0.5)     // 50 % de probabilidad
    .replaceItem('ae2:silicon_press', 'ae2:singularity') // conserva cantidad / probabilidad / peso
    // Reserva con peso: .weight(w) mueve ahí la última entrada; .rolls() saca tantas entradas por peso
    .addItem('minecraft:nether_star').weight(1)
    .addItem('#c:gems').expand().weight(5)        // un tag: .expand() = un ítem aleatorio del tag
    .addItem('minecraft:golden_apple').count(1, 2).weight(10)
    .rolls(1, 2)                                  // por defecto 1

    // Cofre en lugar del cubo misterioso, lleno con el botín de arriba
    .useChest()
    .displayName('Meteorite Cache')

    // Forma de los meteoritos nuevos
    .meteor_crater(true)
    .meteor_mysterious(true)
    .meteor_budding(true)
    .meteor_quartzblock(true)
    .meteor_dimension('minecraft:the_end')
})
```

El resto de métodos del evento:

```js
AE2Events.meteorite(event => {
  event
    .clear()                                      // quita todas las entradas (también las prensas y la guía)
    .addItem('minecraft:diamond', 4)
    .silkTouch(false)                             // el toque de seda ya no da el propio cubo
    .container('minecraft:barrel')                // cualquier bloque con inventario
    .chestLootTable('minecraft:chests/simple_dungeon') // rellena el contenedor con otra tabla de botín
    .lang('kubejs.ae2.meteorite_cache')           // clave de traducción del nombre del contenedor
    .meteor_dimension('#minecraft:is_nether', 'minecraft:the_end') // varios valores a la vez
})

AE2Events.meteorite(event => {
  event.useCube()                                 // vuelve al cubo misterioso
})
```

---


---

<a id="botanypots"></a>


## Botany Pots (y Botany Pots Mystical y Botany Pots Tiers)

Recetas de Botany Pots (cultivos, cultivos derivados de bloque, suelos, suelos derivados de bloque, fertilizantes e interacciones con las macetas) con todas las opciones de visualización encadenadas, macetas propias (normales y con tier), cultivos de Mystical Agriculture, la config de Botany Pots Mystical y los multiplicadores de los tiers.

Funciona junto con el addon "KubeJS Botany Pots" (`kjsbotanypots`): sus bindings `DisplayState`, `DropItem` y `GrowthAmount` se pueden pasar a todas las recetas de esta página. `crop`, `soil` y `fertilizer` aceptan todo lo que aceptan sus esquemas, más las opciones que le faltan (nivel de luz, función, predicado de maceta, escala de rendimiento, enfriamiento, sonido, ...).

**Mods necesarios:** Botany Pots 21.1.x (y Bookshelf y Prickle). Opcionales: Botany Pots: Mystical Agriculture 21.1.x (con Mystical Agriculture) y Botany Pots Tiers 7.0.x.

| Parte | Carpeta |
|---|---|
| Macetas, config de Mystical y tiers (`BotanyPotsEvents`, `BotanyPotsMysticalEvents`, `BotanyPotsTiersEvents`, `StartupEvents.registry`) | `kubejs/startup_scripts/` |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

---

### Macetas propias: `BotanyPotsEvents.registry('pots', ...)` (startup)

Macetas reales (mismo menú, block entity, renderizado y comportamiento con tolvas que las del mod). Funciona cualquier opción normal de bloque de KubeJS.

| Método | Descripción | Por defecto |
|---|---|---|
| `.potType('basic' \| 'hopper' \| 'waxed')` | `basic` (se cosecha a mano), `hopper` (cosecha sola), `waxed` (decorativa). | según el id (`hopper` / `waxed` en el id) |
| `.hopper()` / `.waxed()` | Atajos de `.potType('hopper')` / `.potType('waxed')`. | - |
| `.material(textura)` | Textura de los lados y el fondo. | `minecraft:block/terracotta` |
| `.materialTop(textura)` | Textura del borde. | la de `.material()` |
| `.growthModifier(n)` | Velocidad de crecimiento extra (se suma al modificador del suelo). | `0` |
| `.yieldModifier(n)` | Rendimiento extra (se suma al base del cultivo). | `0` |

```js
BotanyPotsEvents.registry('pots', event => {
  event.create('kubejs:gold_botany_pot')            // los nombres sin espacio de nombres reciben "kubejs"
    .potType('basic')
    .material('minecraft:block/gold_block')          // lados y fondo
    .materialTop('minecraft:block/gold_block')       // borde
    .growthModifier(0.5)                             // crecimiento extra
    .yieldModifier(0.25)                             // rendimiento extra
    .displayName('Golden Botany Pot')                // cualquier opción de bloque de KubeJS

  event.create('kubejs:gold_hopper_botany_pot')     // "hopper" en el id = maceta con tolva
    .material('minecraft:block/gold_block')
    .materialTop('botanypots:block/terracotta_pot_top')
    .growthModifier(0.5)

  event.create('kubejs:gold_waxed_botany_pot')      // "waxed" en el id = maceta encerada
    .waxed()                                         // igual que .potType('waxed')
    .material('minecraft:block/gold_block')

  event.create('kubejs:iron_auto_pot')
    .hopper()                                        // igual que .potType('hopper')
    .material('minecraft:block/iron_block')
})

// El mismo builder en el registro normal de bloques (tipo 'botanypots:pot')
StartupEvents.registry('block', event => {
  event.create('kubejs:obsidian_botany_pot', 'botanypots:pot')
    .material('minecraft:block/obsidian')
    .hardness(20)
})
```

---

### Botany Pots: Mystical Agriculture (startup)

`BotanyPotsMysticalEvents.registry('config', ...)`: sobrescribe `config/botanypots-mysticalagriculture` (en memoria, se aplica antes de cada recarga de recetas).

| Método del evento | Descripción | Por defecto |
|---|---|---|
| `event.requireSoilTier(bool)` | Con `false`, los cultivos místicos crecen en cualquier suelo de tierra. | `true` |
| `event.allowSeedDrops(bool)` | Semillas extra. | `true` |
| `event.allowFertilizedEssenceDrops(bool)` | Esencia fertilizada. | `true` |
| `event.tierGrowTime(tier, ticks)` | Ticks de crecimiento de todos los cultivos de ese tier (`'5'` = `mysticalagriculture:5`). | - |

```js
BotanyPotsMysticalEvents.registry('config', event => {
  event.requireSoilTier(false)                       // crecen en cualquier suelo de tierra
  event.allowSeedDrops(true)
  event.allowFertilizedEssenceDrops(false)
  event.tierGrowTime('mysticalagriculture:1', 600)
  event.tierGrowTime('5', 2400)                      // número suelto = mysticalagriculture:<n>
  event.tierGrowTime('mysticalagriculture:elemental', 1200)
  event.tierGrowTime('mysticalagradditions:6', 3600) // con Mystical Agradditions
})
```

---

### Botany Pots Tiers (startup)

#### Ajustes de los tiers: `BotanyPotsTiersEvents.registry('tiers', ...)`

Tiers existentes: `elite`, `ultra`, `mega` (el mod no permite añadir tiers nuevos). `event.modify(tier)` devuelve:

| Método | Descripción | Por defecto |
|---|---|---|
| `.speedMultiplier(n)` | Multiplicador de velocidad. | elite `2`, ultra `6` |
| `.outputMultiplier(n)` | Multiplicador de producción. | elite `2`, ultra `3` |
| `.craftBasic(bool)` | Si se pueden craftear las macetas normales del tier. | - |
| `.craftHopper(bool)` | Si se pueden craftear las macetas con tolva del tier. | - |
| `.craftWaxed(bool)` | Si se pueden encerar las macetas del tier. | - |

```js
BotanyPotsTiersEvents.registry('tiers', event => {
  event.modify('elite')
    .speedMultiplier(3)
    .outputMultiplier(2)
  event.modify('ultra')
    .speedMultiplier(6)
    .outputMultiplier(4)
    .craftHopper(false)       // las macetas ultra con tolva del mod no se craftean
  event.modify('mega')
    .craftBasic(true)
    .craftHopper(true)
    .craftWaxed(false)        // las mega del mod no se enceran
})
```

#### Macetas con tier: `BotanyPotsTiersEvents.registry('pots', ...)`

Los objetos de mejora convierten `<ns>:<nombre>` en `botanypotstiers:elite_<nombre>`, luego `ultra_<nombre>` y `mega_<nombre>`, así que estos ids hacen mejorable `kubejs:gold_botany_pot`. Los nombres sueltos reciben el espacio de nombres `botanypotstiers`; el tier se lee del prefijo y el tipo del id. Aceptan los métodos de las macetas normales, más:

| Método | Descripción | Por defecto |
|---|---|---|
| `.tier('elite' \| 'ultra' \| 'mega')` | Tier explícito. | según el prefijo |

`.growthModifier()` y `.yieldModifier()` se suman encima de los multiplicadores del tier.

```js
BotanyPotsTiersEvents.registry('pots', event => {
  event.create('elite_gold_botany_pot')             // tier sacado del prefijo
    .material('minecraft:block/gold_block')
    .materialTop('minecraft:block/gold_block')
    .growthModifier(0.5)                             // encima de los multiplicadores del tier
  event.create('ultra_gold_botany_pot')
    .material('minecraft:block/gold_block')
  event.create('mega_gold_botany_pot')
    .material('minecraft:block/gold_block')
    .yieldModifier(1)
  event.create('elite_gold_hopper_botany_pot')      // con tolva según el id
    .material('minecraft:block/gold_block')
  event.create('botanypotstiers:special_pot')
    .tier('ultra')                                   // tier explícito
    .potType('waxed')                                // tipo explícito
    .material('minecraft:block/diamond_block')
})

// Tipo 'botanypotstiers:pot' en el registro normal
StartupEvents.registry('block', event => {
  event.create('botanypotstiers:elite_obsidian_botany_pot', 'botanypotstiers:pot')
    .material('minecraft:block/obsidian')
})
```

---

### Recetas (server_scripts)

Todas son recetas reales de Botany Pots (se ven en JEI). Quitar recetas funciona como siempre:

```js
event.remove({ type: 'botanypots:crop', input: 'minecraft:melon_seeds' })
event.remove('botanypots:mysticalagriculture/crop/dirt_seeds')
```

#### Visualización (crop, block_derived_crop, soil, block_derived_soil)

La visualización se construye con métodos encadenados:

| Método | Descripción | Por defecto |
|---|---|---|
| `.type(id)` | Tipo: `'botanypots:simple'`, `'botanypots:aging'`, `'botanypots:transitional'`, `'botanypots:textured_cube'`, `'botanypots:entity'`. | `simple` (en cultivos, un bloque con propiedad `age` es `aging`) |
| `.blockState(estado)` / `.block_state(estado)` | Bloque de las visualizaciones simple / aging: `'minecraft:lava'` o `'minecraft:farmland[moisture=7]'`. | - |
| `.texture(id)` | Textura de `textured_cube`. | - |
| `.entity(id o nbt)` | Visualización de entidad. | - |
| `.spinSpeed(n)` | Velocidad de giro de la entidad. | `0` |
| `.shouldTick(bool)` | Si la entidad se actualiza. | `true` |
| `.phases(...valores)` | Visualización `transitional`: una por fase de crecimiento. | - |
| `.display(valor)` | Reemplaza todas las visualizaciones (mismos valores que el constructor: id de bloque, `'bloque[estado]'`, una lista, un `DisplayState`). | - |
| `.addDisplay(valor)` | Añade una visualización. | - |

Opciones de renderizado (simple, aging, textured_cube):

| Método | Descripción | Por defecto |
|---|---|---|
| `.renderFluid(bool)` | Renderiza el fluido del estado de bloque (sin argumento = `true`). | `false` |
| `.scale(n)` / `.scale(x, y, z)` | Escala. | `0.625` (entidades `0.5`) |
| `.offset(x, y, z)` | Desplazamiento. | `0, 0, 0` |
| `.rotation(...rots)` / `.rotations(...)` | `'x_90'`, `'y_180'`, `'z_270'`... en orden. | ninguna |
| `.color(c)` / `.tint(c)` | Tinte: `'#RRGGBB'`, `'#AARRGGBB'`, `0xRRGGBB` o `(r, g, b[, a])`. | - |
| `.faces(...caras)` | Caras renderizadas: `'up'`, `'down'`, `'north'`, `'south'`, `'east'`, `'west'`. | todas |

Las entidades solo admiten escala y desplazamiento. También existe `.options(...)` / `.renderOptions(...)` para poner varias opciones a la vez con un objeto JSON; usa mejor los métodos sueltos.

Reglas:
- Los métodos de opciones editan la visualización que se está construyendo, o la última ya puesta (constructor o `.display()`). En las recetas derivadas de bloque sin visualización, ponen las opciones de la visualización derivada.
- Llamar otra vez a `.type()` o `.blockState()` cuando la visualización actual ya tiene uno empieza una visualización NUEVA: en cultivos se apila sobre las anteriores; en suelos reemplaza la visualización (los suelos tienen una sola). Un tipo sin bloque (entity, textured_cube, transitional) después de `.blockState()` también empieza una nueva.

#### Cultivo: `crop`

- `event.recipes.botanypots.crop(entrada)` (visualización con métodos encadenados)
- `event.recipes.botanypots.crop(entrada, visualización)`
- `event.recipes.botanypots.crop(entrada, suelo, visualización[, drops[, tiempo[, rendimiento]]])`

`drops`: `'2x ítem'`, una lista de esos o un `DropItem`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.soil(...)` / `.soils(...)` | Suelos válidos. | `#botanypots:soil/dirt` |
| `.drop(ítem[, probabilidad])` | Añade un drop de ítem (probabilidad 0-1). | probabilidad `1` |
| `.entityLootDrop(entidad)` | Añade el botín de un mob (`botanypots:entity`). | - |
| `.lootTableDrop(tabla)` | Añade una tabla de botín (`botanypots:loot_table`). | - |
| `.addDrop(valor)` | Añade cualquier valor de drop. | - |
| `.growTime(ticks)` / `.growthTime(ticks)` / `.time(ticks)` | Tiempo de crecimiento. | `1200` |
| `.baseYield(n)` / `.yield(n)` | Rendimiento base. | `1` |
| `.yieldScale(n)` | Multiplica los bonus de rendimiento de maceta, suelo y atributos. | `1` |
| `.lightLevel(0-15)` / `.light(n)` | Luz que da la maceta mientras crece. | `0` |
| `.function(id)` / `.onHarvest(id)` | mcfunction que se ejecuta al cosechar. | - |
| `.potPredicate(...)` / `.pot(...)` | Id de bloque o `#tag` de las macetas válidas. | todas |

```js
event.recipes.botanypots.crop('minecraft:diamond', 'minecraft:wheat')
  .soil('#botanypots:soil/dirt')
  .drop('minecraft:diamond')                       // drop de ítem, probabilidad 1
  .drop('minecraft:emerald', 0.25)                 // con probabilidad (0-1)
  .growTime(2400)
  .baseYield(1.5)
  .yieldScale(2)                                   // multiplica los bonus de rendimiento
  .lightLevel(7)                                   // luz mientras crece
  .function('kubejs:on_diamond_harvest')           // mcfunction al cosechar
  .potPredicate('#botanypots:botany_pots')         // macetas válidas

event.recipes.botanypots.crop('minecraft:redstone', '#c:storage_blocks/redstone', 'minecraft:redstone_block',
  '4x minecraft:redstone', 1800, 2)
  .drop('minecraft:glowstone_dust', 0.5)

event.recipes.botanypots.crop('minecraft:carrot')
  .type('botanypots:aging')                        // pasa por los estados "age" del bloque
  .blockState('minecraft:carrots')
  .scale(0.5)
  .drop('2x minecraft:carrot')

event.recipes.botanypots.crop('minecraft:glow_berries')
  .blockState('minecraft:cave_vines[berries=true]') // visualización simple (por defecto)
  .rotation('x_180')                               // cuelga boca abajo
  .offset(0, 0.5, 0)
  .color('#FFD080')
  .drop('minecraft:glow_berries')

event.recipes.botanypots.crop('minecraft:cobweb')
  .blockState('minecraft:cobweb')                  // primera visualización
  .type('botanypots:entity')                       // .type() otra vez: segunda visualización apilada
  .entity('minecraft:spider')
  .spinSpeed(2)
  .shouldTick(false)                               // la araña no se actualiza
  .scale(0.4)
  .entityLootDrop('minecraft:spider')              // botín del mob
  .lootTableDrop('minecraft:blocks/cobweb')        // tabla de botín
  .addDrop('minecraft:string')                     // cualquier valor de drop

event.recipes.botanypots.crop('minecraft:oak_sapling')
  .type('botanypots:transitional')                 // una visualización por fase
  .phases('minecraft:oak_sapling', 'minecraft:oak_leaves', 'minecraft:oak_log')
  .drop('minecraft:oak_log')

event.recipes.botanypots.crop('minecraft:amethyst_shard')
  .type('botanypots:textured_cube')
  .texture('minecraft:block/amethyst_block')
  .scale(0.4)
  .faces('up', 'north', 'south', 'east', 'west')
  .drop('minecraft:amethyst_shard')

event.recipes.botanypots.crop('minecraft:kelp')
  .display('minecraft:kelp_plant')                 // reemplaza todas las visualizaciones
  .addDisplay('minecraft:seagrass')                // añade otra
  .tint(0x80FF80)                                  // igual que .color()
  .rotations('y_90')                               // igual que .rotation()
  .soils('minecraft:sand')                         // igual que .soil()
  .growthTime(900)                                 // igual que .growTime()
  .yield(2)                                        // igual que .baseYield()
  .light(3)                                        // igual que .lightLevel()
  .pot('kubejs:gold_botany_pot')                   // igual que .potPredicate()
  .drop('minecraft:kelp')
```

#### Cultivo derivado de bloque: `block_derived_crop`

`event.recipes.botanypots.block_derived_crop(bloque[, entrada[, suelo]])`: la visualización, los drops y la semilla salen del bloque. Acepta los mismos métodos que `crop`; `.drop()` sobrescribe los drops derivados y `.blockState()` la visualización derivada.

```js
event.recipes.botanypots.block_derived_crop('minecraft:sweet_berry_bush')
event.recipes.botanypots.block_derived_crop('minecraft:sugar_cane', 'minecraft:sugar_cane', '#botanypots:soil/sand')
  .growTime(1600)
  .lightLevel(0)
  .scale(0.5)                                      // sin visualización: opciones de la derivada
  .drop('minecraft:sugar', 0.1)                    // sobrescribe los drops derivados
  .onHarvest('kubejs:cane_harvest')
  .potPredicate('kubejs:gold_botany_pot')
  .baseYield(1)
  .yieldScale(1)
event.recipes.botanypots.block_derived_crop('minecraft:bamboo')
  .blockState('minecraft:bamboo[leaves=large]')    // sobrescribe la visualización derivada
  .scale(0.4)
```

#### Suelo: `soil`

- `event.recipes.botanypots.soil(entrada)` (visualización con métodos encadenados)
- `event.recipes.botanypots.soil(entrada, visualización[, modificadorCrecimiento[, modificadorRendimiento]])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.growthModifier(n)` / `.growth(n)` | Velocidad de crecimiento añadida (puede ser negativa). | `0` |
| `.yieldModifier(n)` / `.yield(n)` | Rendimiento añadido (0 o más). | `0` |
| `.lightLevel(0-15)` / `.light(n)` | Luz que da la maceta. | `0` |

Y todos los métodos de visualización.

```js
event.recipes.botanypots.soil('minecraft:diamond_block', 'minecraft:diamond_block', 0.5, 0.25)
event.recipes.botanypots.soil('minecraft:glowstone', 'minecraft:glowstone')
  .growthModifier(0.25)
  .yieldModifier(0.5)
  .lightLevel(15)
event.recipes.botanypots.soil('minecraft:lava_bucket')
  .type('botanypots:simple')
  .blockState('minecraft:lava')
  .renderFluid(true)                               // renderiza el fluido
  .growthModifier(0.1)
event.recipes.botanypots.soil('minecraft:moss_block')
  .blockState('minecraft:moss_block')
  .scale(0.625, 0.5, 0.625)
  .offset(0, -0.1, 0)
  .color(120, 200, 120)
event.recipes.botanypots.soil('minecraft:clay')
  .block_state('minecraft:clay')                   // igual que .blockState()
  .growth(-0.1)                                    // igual que .growthModifier()
  .yield(0.2)                                      // igual que .yieldModifier()
```

#### Suelo derivado de bloque: `block_derived_soil`

`event.recipes.botanypots.block_derived_soil(bloque[, entrada])`: la visualización sale del bloque. Mismos métodos que `soil`.

```js
event.recipes.botanypots.block_derived_soil('minecraft:mycelium')
event.recipes.botanypots.block_derived_soil('minecraft:soul_soil', 'minecraft:soul_soil')
  .growthModifier(0.1)
  .yieldModifier(0.1)
  .lightLevel(3)
  .renderFluid(false)                              // sin visualización: opciones de la derivada
event.recipes.botanypots.block_derived_soil('minecraft:mud', 'minecraft:mud')
  .blockState('minecraft:mud')                     // sobrescribe la visualización derivada
  .offset(0, -0.05, 0)
```

#### Fertilizante: `fertilizer`

`event.recipes.botanypots.fertilizer(ítemEnLaMano, crecimiento)`. Crecimiento: entero = ticks fijos, decimal = fracción del tiempo total (0-1), `[mín, máx]` = ticks aleatorios, o un `GrowthAmount`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.soilItem(...)` / `.soil(...)` | Solo en esos suelos. | todos |
| `.seedItem(...)` / `.seed(...)` / `.crop(...)` | Solo en esos cultivos. | todos |
| `.cooldown(ticks)` | Ticks antes de que la maceta acepte otra vez fertilizante. | `20` |
| `.spawnParticles(bool)` / `.particles(bool)` | Partículas. | `true` |
| `.notifySculk(bool)` | Avisa a los sensores de sculk. | `true` |
| `.sound(id[, categoría[, volumen[, tono]]])` | Sonido (categoría `blocks` por defecto). | - |

```js
event.recipes.botanypots.fertilizer('minecraft:glow_berries', 200)        // 200 ticks fijos
event.recipes.botanypots.fertilizer('minecraft:rotten_flesh', 0.1)        // 10 % del tiempo total
event.recipes.botanypots.fertilizer('kubejs:super_fertilizer', [400, 800]) // aleatorio
  .soilItem('#botanypots:soil/dirt')
  .seedItem('minecraft:wheat_seeds')
  .cooldown(40)
  .spawnParticles(false)
  .notifySculk(false)
  .sound('minecraft:item.bone_meal.use')
event.recipes.botanypots.fertilizer('minecraft:sugar', 100)
  .soil('minecraft:farmland')                      // igual que .soilItem()
  .crop('minecraft:carrot')                        // igual que .seedItem()
  .particles(true)                                 // igual que .spawnParticles()
  .sound('minecraft:block.grass.place', 'blocks', 0.8, 1.2) // id, categoría, volumen, tono
```

#### Interacción con la maceta: `pot_interaction`

`event.recipes.botanypots.pot_interaction(ítemEnLaMano)`: clic derecho en una maceta con el ítem.

| Método | Descripción | Por defecto |
|---|---|---|
| `.soilItem(...)` / `.soil(...)` | Suelo que tiene que haber en la maceta. | cualquiera |
| `.seedItem(...)` / `.seed(...)` | Cultivo que tiene que haber. | cualquiera |
| `.newSoil(ítem)` | Reemplaza el suelo. | - |
| `.newSeed(ítem)` / `.newCrop(ítem)` | Reemplaza el cultivo. | - |
| `.damageHeld(bool)` | Daña la herramienta de la mano. | `true` |
| `.consumeHeld(bool)` | Gasta un ítem de la mano. | `false` |
| `.extraDrops(tabla)` / `.lootTable(tabla)` | Tabla de botín que se suelta al usarla. | - |
| `.notifySculk(bool)` | Avisa a los sensores de sculk. | `true` |
| `.sound(id[, categoría[, volumen[, tono]]])` | Sonido. | - |

```js
event.recipes.botanypots.pot_interaction('#minecraft:hoes')
  .soilItem('minecraft:coarse_dirt')               // suelo que tiene que haber
  .newSoil('minecraft:dirt')                       // reemplaza el suelo
  .damageHeld(true)                                // daña la herramienta
  .sound('minecraft:item.hoe.till', 'blocks', 1, 1)
event.recipes.botanypots.pot_interaction('minecraft:bone_meal')
  .seedItem('minecraft:wheat_seeds')               // cultivo que tiene que haber
  .newSeed('minecraft:carrot')                     // reemplaza el cultivo
  .consumeHeld(true)                               // gasta un ítem
  .extraDrops('minecraft:gameplay/fishing')        // tabla de botín al usarla
  .notifySculk(false)
event.recipes.botanypots.pot_interaction('minecraft:shears')
  .seed('minecraft:sweet_berries')                 // igual que .seedItem()
  .newCrop('minecraft:dead_bush')                  // igual que .newSeed()
  .lootTable('minecraft:blocks/sweet_berry_bush')  // igual que .extraDrops()
```

#### Cultivo de Mystical Agriculture: `botanypotsmystical.mystical_crop`

`event.recipes.botanypotsmystical.mystical_crop(cultivo)`: las semillas, el tier de suelo, el tiempo, la visualización y los drops salen del cultivo de Mystical Agriculture.

```js
event.recipes.botanypotsmystical.mystical_crop('mysticalagriculture:diamond')
event.recipes.botanypotsmystical.mystical_crop('mysticalagriculture:inferium')
```

#### Recetas para las macetas propias

```js
event.shaped('kubejs:gold_botany_pot', ['G G', 'GPG', ' G '], { G: 'minecraft:gold_ingot', P: '#botanypots:botany_pots' })
// Versiones con tolva / enceradas, como las del mod: maceta + tolva, maceta + panal
event.shapeless('kubejs:gold_hopper_botany_pot', ['kubejs:gold_botany_pot', 'minecraft:hopper'])
event.shapeless('kubejs:gold_waxed_botany_pot', ['kubejs:gold_botany_pot', 'minecraft:honeycomb'])
// Macetas con tier: el patrón de mejora de Botany Pots Tiers (" A ", " P ", "B B")
event.shaped('botanypotstiers:elite_gold_botany_pot', [' A ', ' P ', 'B B'], { A: 'minecraft:ender_pearl', B: 'minecraft:iron_block', P: 'kubejs:gold_botany_pot' })
event.shaped('botanypotstiers:ultra_gold_botany_pot', [' A ', ' P ', 'B B'], { A: 'minecraft:nether_star', B: 'minecraft:diamond_block', P: 'botanypotstiers:elite_gold_botany_pot' })
event.shaped('botanypotstiers:mega_gold_botany_pot', [' A ', ' P ', 'B B'], { A: 'minecraft:enchanted_golden_apple', B: 'minecraft:netherite_block', P: 'botanypotstiers:ultra_gold_botany_pot' })
```

---


---

<a id="create"></a>


## Create (fuentes de calor)

Fuentes de calor para las basins y para las calderas del motor de vapor, como valores simples: calentadores pasivos, calor según el estado del bloque, y cambiar o quitar los calentadores propios de Create (incluido el blaze burner).

KubeJS Create (`kubejs-create`) ya cubre los tipos de receta de Create (`event.recipes.create.*`), los builders de sequenced assembly y sandpaper, y estos eventos de startup, que siguen funcionando: `CreateEvents.boilerHeatHandler(...)`, `CreateEvents.pipeFluidEffect(...)`, `CreateEvents.spoutHandler(...)`. KubeJS Infinity Extras añade `CreateHeatEvents.registry('basin' | 'boiler', ...)`.

Para recetas de Create Crafts & Additions mira [Create Crafts & Additions](#createaddition).

**Mods necesarios:** Create 6.0.x.

| Parte | Carpeta |
|---|---|
| Fuentes de calor (`CreateHeatEvents.registry`) | `kubejs/startup_scripts/` |
| Alternativa con tags (`ServerEvents.tags`) | `kubejs/server_scripts/` (se recarga con `/reload`) |

### Selectores de bloque (todos los métodos)

| Formato | Significado |
|---|---|
| `'minecraft:magma_block'` | Un bloque. |
| `'#minecraft:campfires'` | Un tag de bloque (se evalúa en vivo, así que los cambios de tags del servidor cuentan). |
| `'minecraft:furnace[lit=true]'` | Solo los estados con esas propiedades (también `'#tag[prop=valor,...]'`). |
| `['minecraft:a', 'minecraft:b']` | Varios a la vez. |

Las entradas posteriores ganan a las anteriores, y las de los scripts ganan a las de Create. Las entradas mal escritas se anotan en `logs/kubejs/startup.log` y se saltan; nunca lanzan error.

### Métodos del evento

| Método | Descripción |
|---|---|
| `event.add(bloque, calor)` | Fuente de calor fija. También sirve para cambiar una fuente existente (por ejemplo un estado del blaze burner). |
| `event.passive(bloque)` | Calentador pasivo mientras está encendido (sin `lit=false`), como los pasivos de Create. |
| `event.byState(bloque, s => ...)` | Calor según el estado: la función recibe las propiedades del bloque (`s.lit`, `s.level`, `s.facing`: booleanos, números y enums en minúsculas) y devuelve el calor, o nada para usar la regla anterior o el resultado de Create. |
| `event.remove(bloque)` | El bloque deja de calentar. |

---

### Calor de la basin: `CreateHeatEvents.registry('basin', ...)`

El nivel de calor que da un bloque a una basin colocada encima.

Niveles: `'none'`, `'smouldering'` (pasivo), `'fading'` / `'kindled'` (calentado), `'seething'` (supercalentado).

Por defecto en Create: el blaze burner (su propio nivel) y los bloques encendidos de `#create:passive_boiler_heaters` -> `smouldering`.

```js
CreateHeatEvents.registry('basin', event => {
  // Añadir: fuentes de calor nuevas
  event.add('minecraft:magma_block', 'kindled')                  // el magma ahora cuenta como "calentado"
  event.add('#minecraft:campfires[lit=true]', 'smouldering')
  event.add('minecraft:respawn_anchor[charges=4]', 'seething')   // solo un ancla cargada del todo supercalienta

  // Pasivo: smouldering mientras está encendido
  event.passive(['minecraft:soul_torch', 'minecraft:furnace'])

  // Según el estado: devuelve un nivel, o nada para mantener la regla anterior / el resultado de Create
  event.byState('minecraft:blast_furnace', s => s.lit ? 'kindled' : 'none')

  // Cambiar una fuente existente: un blaze burner alimentado normal (kindled) ahora supercalienta
  event.add('create:blaze_burner[blaze=kindled]', 'seething')

  // Quitar: la lava ya no calienta basins
  event.remove('minecraft:lava')
})
```

---

### Calentadores de la caldera: `CreateHeatEvents.registry('boiler', ...)`

Calor: `-1` ninguno, `0` pasivo (nivel "passive" de la caldera), `1`, `2`, ... niveles de calor activos.

Por defecto en Create: el blaze burner (smouldering 0, fading/kindled 1, seething 2) y los bloques encendidos de `#create:passive_boiler_heaters` -> 0.

```js
CreateHeatEvents.registry('boiler', event => {
  // Añadir: calor fijo
  event.add('minecraft:magma_block', 1)                          // el magma es ahora un calentador activo
  event.add('minecraft:respawn_anchor[charges=4]', 3)

  // Pasivo: calor 0 mientras está encendido
  event.passive('minecraft:soul_campfire')

  // Según el estado: devuelve un número, o nada para usar la regla anterior
  event.byState('minecraft:furnace', s => s.lit ? 1 : 0)
  event.byState('minecraft:blast_furnace', s => s.lit ? 2 : -1)

  // Cambiar un calentador existente: un blaze burner seething da 4 en vez de 2
  event.add('create:blaze_burner[blaze=seething]', 4)

  // Quitar: el fuego y la lava ya no calientan calderas
  event.remove(['#minecraft:fire', 'minecraft:lava'])
})
```

---

### Alternativa con datos (server_scripts)

El tag propio de Create `#create:passive_boiler_heaters` hace que un bloque encendido sea calentador pasivo para LOS DOS sistemas (basin smouldering y caldera con calor 0). Úsalo cuando no necesites más.

```js
ServerEvents.tags('block', event => {
  event.add('create:passive_boiler_heaters', 'minecraft:soul_torch')
  event.remove('create:passive_boiler_heaters', 'minecraft:magma_block')
})
```

### JEI

Las categorías de mixing y compacting de Create muestran el calor que pide una receta (heated / superheated), no la lista de fuentes de calor, así que ahí no cambia nada: las fuentes nuevas simplemente cumplen esos requisitos en el juego.

---


---

<a id="createaddition"></a>


## Create Crafts & Additions

Recetas de los tipos de Create Crafts & Additions. Todas se ven en JEI con las categorías propias de C&A.

| Tipo | Máquina |
|---|---|
| `createaddition:rolling` | Rolling Mill (lingote -> varilla, placa -> cable) |
| `createaddition:charging` | Carga con la Tesla Coil |
| `createaddition:liquid_burning` | Combustibles del Liquid Blaze Burner |

C&A no tiene un tipo de receta propio para cortar cables ni para bobinas: los cables salen del Rolling Mill y las bobinas son recetas de crafteo normales (`event.shaped` / `event.shapeless`). Los tipos propios de Create (pressing, mixing, ...) los cubre `kubejs-create`, no este addon. Para el calor de Create mira [Create](#create).

**Mods necesarios:** Create Crafts & Additions 1.7.x (Create 6).

**Carpeta:** `kubejs/server_scripts/`.

Quitar recetas existentes funciona como siempre:

```js
event.remove({ type: 'createaddition:rolling', output: 'createaddition:straw' })
```

---

### Rolling Mill: `rolling`

`event.recipes.createaddition.rolling(resultado, ingrediente)` (también acepta listas). Sin métodos extra.

```js
ServerEvents.recipes(event => {
  event.recipes.createaddition.rolling('2x createaddition:copper_wire', '#c:plates/copper')
  event.recipes.createaddition.rolling('createaddition:iron_rod', 'minecraft:iron_ingot')
  event.recipes.createaddition.rolling(['3x minecraft:string'], ['minecraft:white_wool']) // también acepta listas
})
```

### Tesla Coil: `charging`

`event.recipes.createaddition.charging(resultado, ingrediente[, energía[, ritmoMáximo]])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.energy(fe)` | FE totales necesarios. | `4000` |
| `.maxChargeRate(fe)` / `.chargeRate(fe)` / `.max_charge_rate(fe)` | FE/t que acepta. | `200` |

```js
event.recipes.createaddition.charging('minecraft:glowstone_dust', 'minecraft:redstone')        // 4000 FE, 200 FE/t
event.recipes.createaddition.charging('minecraft:amethyst_shard', 'minecraft:quartz', 20000)  // 20000 FE
event.recipes.createaddition.charging('minecraft:nether_star', 'minecraft:wither_skeleton_skull')
  .energy(1000000)
  .maxChargeRate(5000)
event.recipes.createaddition.charging('minecraft:echo_shard', 'minecraft:amethyst_shard')
  .chargeRate(1000)                      // igual que .maxChargeRate()
```

### Liquid Blaze Burner: `liquid_burning`

`event.recipes.createaddition.liquid_burning(fluido[, tiempo[, supercalentado]])`. Esta receta no tiene resultado: el fluido es la única entrada.

| Método | Descripción | Por defecto |
|---|---|---|
| `.burnTime(ticks)` / `.time(ticks)` / `.burn_time(ticks)` | Ticks que el quemador sigue encendido por la cantidad de fluido dada. | `12000` |
| `.superheated(bool)` | `true`: el quemador queda supercalentado en vez de solo calentado. | `false` |

```js
event.recipes.createaddition.liquid_burning(Fluid.of('minecraft:lava', 1000), 6000)
event.recipes.createaddition.liquid_burning('1000x #c:crude_oil') // tags de fluido
  .burnTime(9600)
event.recipes.createaddition.liquid_burning(Fluid.of('createaddition:bioethanol', 1000))
  .time(24000)
  .superheated(true)
```

---


---

<a id="curios"></a>


## Curios

Todo Curios desde scripts: tipos de ranura nuevos, cambios en las ranuras existentes, qué entidades reciben qué ranuras, convertir cualquier ítem en curio (atributos, efectos, ranuras extra, callbacks al equipar / quitar / cada tick), tags de las ranuras y ranuras extra por jugador. Los renderizadores de curios no están cubiertos.

**Mods necesarios:** Curios 9.x (1.21.1).

| Parte | Carpeta |
|---|---|
| Ranuras, entidades e ítems (`CuriosEvents.registry`) | `kubejs/startup_scripts/` (cambiar algo pide reiniciar el juego) |
| Ranuras extra por jugador (`CuriosEvents.extras`) | `kubejs/server_scripts/` |
| Tags de las ranuras (`CuriosEvents.tags`) | `kubejs/server_scripts/` (se recargan con `/reload`) |

Lo de startup se convierte en JSON de data pack en el pack virtual de KubeJS (`data/kubejs/curios/slots`, `data/kubejs/curios/entities`, `data/curios/tags/item`).

---

### Ranuras: `CuriosEvents.registry('slots', ...)`

#### Ranuras nuevas: `event.create(id)`

Curios identifica las ranuras por su ruta: `'kubejs:wings'` es la ranura `wings`, su tag de ítems es `#curios:wings` y su clave de nombre `curios.identifier.wings`. Las ranuras nuevas se dan al jugador automáticamente; usa `.entities(...)` para elegir otras.

| Método | Descripción | Por defecto |
|---|---|---|
| `.size(n)` | Número de ranuras. | `1` |
| `.size(n, 'SET' \| 'ADD' \| 'REMOVE')` | Tamaño con operación explícita. | `SET` |
| `.order(n)` | Posición en la pantalla de Curios (las de Curios usan 10-160). | - |
| `.icon('kubejs:slot/wings')` | Icono (`kubejs/assets/kubejs/textures/slot/wings.png`, 16x16). Sin el png se usa el icono genérico de Curios. | `<ns>:slot/<ruta>` |
| `.dropRule(regla)` | `DEFAULT`, `ALWAYS_DROP` (`DROP`), `ALWAYS_KEEP` (`KEEP`), `DESTROY`. | `DEFAULT` |
| `.addCosmetic()` / `.addCosmetic(bool)` | Ranura cosmética al lado. | `false` |
| `.renderToggle(bool)` | Botón de "ocultar renderizado". | - |
| `.useNativeGui(bool)` | Se muestra en la pantalla de Curios. | - |
| `.items(...)` | Ítems o tags que se añaden a `#curios:<ranura>`. | - |
| `.name('...')` / `.displayName('...')` | Nombre en `en_us`. | generado desde el id |
| `.lang('clave')` | Clave de traducción propia (en tu archivo de idioma pon también `<clave>.modifiers`). | - |
| `.entities(...)` | Entidades que reciben la ranura. | el jugador |
| `.player()` | Se asegura de que el jugador tiene la ranura. | - |
| `.validator(...ids)` | Validadores (reemplazan el de por defecto `'curios:tag'`). | `curios:tag` |
| `.predicate(result => bool)` | Validador propio solo para esta ranura, además del tag. | - |
| `.replace()` | Reemplaza la definición de otros data packs en vez de combinarla. | combina |

#### Validadores reutilizables: `event.predicate(id, result => bool)`

`result` es el `SlotResult` de Curios: `result.stack()`, `result.slotContext()`. Se usa con `.validator(id)` en cualquier ranura.

#### Ranuras existentes: `event.modify(id)`

De Curios o de cualquier mod. Solo cambia lo que pongas (mismos métodos que arriba, más `.addSize(n)` y `.removeSize(n)`). El espacio de nombres se ignora: las ranuras se identifican por la ruta.

```js
CuriosEvents.registry('slots', event => {
  event.create('kubejs:wings')
    .size(1)                          // número de ranuras
    .order(150)                       // posición en la pantalla de Curios
    .icon('kubejs:slot/wings')        // kubejs/assets/kubejs/textures/slot/wings.png (16x16)
    .dropRule('KEEP')                 // DEFAULT, ALWAYS_DROP (DROP), ALWAYS_KEEP (KEEP), DESTROY
    .addCosmetic(true)                // ranura cosmética al lado
    .renderToggle(true)               // botón de "ocultar renderizado"
    .useNativeGui(true)               // en la pantalla de Curios
    .items('minecraft:elytra', '#c:wings')  // se añaden a #curios:wings
    .name('Wings')                    // nombre en_us

  // Clave de traducción tuya en kubejs/assets/kubejs/lang/<idioma>.json:
  //   "slot.kubejs.quiver": "Quiver", "slot.kubejs.quiver.modifiers": "When in quiver:"
  event.create('kubejs:quiver')
    .order(155)
    .lang('slot.kubejs.quiver')
    .entities('minecraft:player', 'minecraft:skeleton')
    .validator('kubejs:only_arrows')  // validador registrado abajo

  // Validador propio para una sola ranura, además del tag
  event.create('kubejs:talisman')
    .size(2)
    .predicate(result => result.stack().enchanted)   // ítems del tag o cualquier ítem encantado

  event.create('kubejs:badge')
    .size(3, 'SET')                   // tamaño con operación explícita
    .addCosmetic()                    // igual que .addCosmetic(true)
    .displayName('Badge')             // igual que .name()
    .replace()                        // reemplaza la definición de otros data packs

  // Validador reutilizable para .validator('kubejs:only_arrows')
  event.predicate('kubejs:only_arrows', result => result.stack().hasTag('minecraft:arrows'))

  // Ranuras existentes: solo cambia lo que pongas
  event.modify('ring')
    .size(4)                          // exactamente 4 ranuras de anillo...
    .player()                         // ...y que el jugador tenga la ranura

  event.modify('curios:necklace')     // el espacio de nombres se ignora
    .addSize(1)                       // una más de las que puso el mod
    .player()

  event.modify('charm')
    .removeSize(1)                    // una menos

  event.modify('back')
    .dropRule('ALWAYS_KEEP')
})
```

---

### Entidades: `CuriosEvents.registry('entities', ...)`

Curios solo muestra las ranuras asignadas a la entidad.

| Método | Descripción |
|---|---|
| `event.player(...ranuras)` | Da esas ranuras al jugador. |
| `event.add(entidad, ...ranuras)` | Da esas ranuras a una entidad. |
| `event.create(id)` | Asignación con nombre, con `.entities(...)`, `.player()`, `.slots(...)` y `.replace()` / `.replace(bool)` (quita todas las ranuras que las entidades recibieron de otros data packs). |

```js
CuriosEvents.registry('entities', event => {
  event.player('head', 'charm', 'belt')
  event.add('minecraft:zombie', 'ring', 'necklace')

  // Asignación con nombre
  event.create('kubejs:armor_stands')
    .entities('minecraft:armor_stand')
    .slots('head', 'necklace')

  event.create('kubejs:players_only_rings')
    .player()                         // el jugador
    .slots('ring')
    .replace(true)                    // quita las ranuras de otros data packs (igual que .replace())
})
```

---

### Ítems como curios: `CuriosEvents.registry('items', ...)`

Funciona con ítems de cualquier mod y con los registrados en `StartupEvents.registry('item')`. `.slots(...)` añade el ítem a `#curios:<ranura>` para poder llevarlo ahí; todo lo demás es opcional.

| Método | Descripción | Por defecto |
|---|---|---|
| `.slots(...)` | Ranuras donde se puede llevar. | - |
| `.attribute(atributo, cantidad[, operación])` | Modificador de atributo mientras se lleva (`add_value`, `add_multiplied_base`, `add_multiplied_total`). | `add_value` |
| `.slotModifier(ranura, n)` | Ranuras extra de otro tipo mientras se lleva. | - |
| `.effect(efecto[, amplificador])` | Efecto mientras se lleva; se quita al sacarlo. | amplificador `0` |
| `.fortune(n)` | Niveles de fortuna. | - |
| `.looting(n)` | Niveles de botín. | - |
| `.piglinNeutral()` | Los piglins son neutrales. | - |
| `.powderSnowWalker()` | Camina sobre nieve en polvo. | - |
| `.enderMask()` | Los endermans no se enfadan al mirarlos. | - |
| `.equipFromUse()` | Clic derecho para ponértelo. | - |
| `.dropRule(regla)` | Regla al morir (como en las ranuras). | `DEFAULT` |
| `.equipSound(sonido)` | Sonido al equiparlo. | - |
| `.equipMessage('...')` / `.unequipMessage('...')` | Mensaje en la barra de acción al ponérselo / quitárselo. | - |
| `.heal(cantidad, cadaTicks)` | Cura mientras se lleva. | - |
| `.lockBelowHealth(n)` | No se puede quitar con esa vida o menos. | - |
| `.onTick(ctx => ...)` / `.onEquip(ctx => ...)` / `.onUnequip(ctx => ...)` | Código propio (solo en el servidor). | - |
| `.canEquip(ctx => bool)` / `.canUnequip(ctx => bool)` | Si se puede poner / quitar. | - |

`ctx` tiene: `ctx.entity`, `ctx.player`, `ctx.stack`, `ctx.otherStack`, `ctx.slot`, `ctx.index`, `ctx.cosmetic`, `ctx.visible`, `ctx.level`, `ctx.clientSide`, `ctx.server`, `ctx.slotContext`.

```js
CuriosEvents.registry('items', event => {
  event.create('minecraft:gold_nugget')
    .slots('ring')
    .attribute('minecraft:generic.luck', 1)                              // add_value por defecto
    .attribute('minecraft:generic.movement_speed', 0.1, 'add_multiplied_base')
    .piglinNeutral()
    .equipSound('minecraft:item.armor.equip_gold')

  event.create('minecraft:phantom_membrane')
    .slots('back', 'belt')
    .effect('minecraft:slow_falling')                                    // se mantiene mientras se lleva
    .effect('minecraft:jump_boost', 1)                                   // amplificador 1 = Salto II
    .equipFromUse()                                                      // clic derecho para ponérselo

  event.create('minecraft:rabbit_foot')
    .slots('charm')
    .fortune(1)
    .looting(1)
    .slotModifier('ring', 2)                                             // dos ranuras de anillo más
    .dropRule('ALWAYS_KEEP')

  event.create('minecraft:carved_pumpkin')
    .slots('head')
    .enderMask()
    .powderSnowWalker()
    .equipMessage('Spooky!')                 // mensaje al ponérselo
    .unequipMessage('Back to normal')
    .heal(1, 100)                            // 1 de vida cada 100 ticks (5 s)
    .lockBelowHealth(6)                      // no se quita con 6 de vida o menos

  event.create('minecraft:clock')
    .slots('charm')
    .onEquip(ctx => ctx.player.tell('Tick tock'))              // al ponérselo (servidor)
    .onUnequip(ctx => ctx.player.tell('Time stops'))           // al quitárselo
    .onTick(ctx => {                                           // cada tick mientras se lleva
      ctx.entity.setAirSupply(ctx.entity.getMaxAirSupply())
    })
    .canEquip(ctx => ctx.player != null)                       // solo jugadores
    .canUnequip(ctx => !ctx.player.isCreative())               // en creativo no se quita
})
```

---

### Ranuras extra por jugador: `CuriosEvents.extras(...)` (server_scripts)

Se ejecuta para cada jugador al entrar y para los jugadores conectados después de `/reload`. Las cantidades son fijas (volver a entrar no suma más) y quitar una línea deshace ese cambio en la siguiente entrada o recarga. La ranura tiene que estar asignada al jugador (`CuriosEvents.registry('entities')` o las entidades de la propia ranura). `event.entity` es el jugador.

| Evento | Método |
|---|---|
| `CuriosEvents.extras('add_slots', ...)` | `event.add_slot(ranura, n)`: n ranuras más. |
| `CuriosEvents.extras('remove_slots', ...)` | `event.remove_slot(ranura, n)`: n ranuras menos. |

```js
CuriosEvents.extras('add_slots', event => {
  event.add_slot('belt', 2)                 // 2 ranuras de cinturón más
  event.add_slot('ring', 1)                 // 1 de anillo más
})

CuriosEvents.extras('remove_slots', event => {
  event.remove_slot('necklace', 1)          // una de collar menos
})
```

---

### Tags: `CuriosEvents.tags(...)` (server_scripts)

Qué se puede llevar dónde: los tags de ítems `#curios:<ranura>` (se recargan con `/reload`).

| Evento | Métodos |
|---|---|
| `CuriosEvents.tags('item', ...)` | `event.add_item_tag(tag, ...ítems)`, `event.remove_item_tag(tag, ...ítems)` |
| `CuriosEvents.tags('block', ...)` | `event.add_block_tag(tag, ...bloques)`, `event.remove_block_tag(tag, ...bloques)` |

```js
CuriosEvents.tags('item', event => {
  event.add_item_tag('curios:wings', 'minecraft:phantom_membrane')
  event.add_item_tag('curios:ring', 'minecraft:gold_nugget')
  event.remove_item_tag('curios:ring', 'minecraft:iron_nugget')
})

CuriosEvents.tags('block', event => {
  event.add_block_tag('kubejs:curio_pedestals', 'minecraft:stone')
  event.remove_block_tag('kubejs:curio_pedestals', 'minecraft:dirt')
})
```

---


---

<a id="enchanted"></a>


## Enchanted: Witchcraft

Recetas del horno de bruja (subproductos), la destilería, el kettle / witch cauldron y la rueca, y registro de tizas, poppets, brebajes y ritos.

**Mods necesarios:** Enchanted: Witchcraft 4.2.x.

| Parte | Carpeta |
|---|---|
| Registros (`EnchantedEvents.registry`, `StartupEvents.registry`) | `kubejs/startup_scripts/` |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

Nombres: `.displayName('...')` pone el nombre en `en_us`, `.lang('clave')` usa tu propia clave de traducción (`kubejs/assets/<ns>/lang/<idioma>.json`). Sin ninguno, el nombre en inglés se genera a partir del id.

---

### Registros (startup_scripts)

#### Tizas (`chalks`)

Registra el ítem de tiza y el bloque de glifo. Los glifos reutilizan las texturas de glifo de Enchanted, teñidas. Usa el id de la tiza en las formas de un rito para pedir círculos dibujados con ella.

| Método | Descripción | Por defecto |
|---|---|---|
| `.chalkColor(0xRRGGBB o 'RRGGBB')` | Color del glifo (ritual `F0F0F0`, nether `801818`, otherwhere `4F2F78`). | - |
| `.particle(id)` | Partícula opcional que sueltan los glifos. | ninguna |
| `.itemTexture('...')` | Textura del ítem. | `enchanted:item/ritual_chalk` |
| `.uses(n)` | Durabilidad de la tiza. | `40` |
| `.lang('clave')` | Clave de traducción propia. | - |

```js
EnchantedEvents.registry('chalks', event => {
  event.create('kubejs:frost_chalk')       // id del bloque y del ítem
    .lang('chalk.kubejs.frost')            // o .displayName('Frost Chalk')
    .chalkColor(0x7FD4FF)                  // color del glifo
    .particle('minecraft:snowflake')       // partícula opcional
    .itemTexture('kubejs:item/frost_chalk')
    .uses(40)                              // durabilidad
})

// Lo mismo desde el registro normal de bloques (tipo 'enchanted:chalk')
StartupEvents.registry('block', event => {
  // sin nombre: se genera "Blood Chalk" a partir del id
  event.create('kubejs:blood_chalk', 'enchanted:chalk').chalkColor('AA0000').particle('minecraft:crimson_spore')
})
```

#### Poppets (`poppets`)

Los "muñecos vudú": se vinculan con un taglock y se llevan en el inventario o en un poppet shelf.

| Método | Descripción | Por defecto |
|---|---|---|
| `.protects(tipo)` | Poppet de jugador: se gasta en vez de morir por ese daño. Id de tipo de daño, `'#tag'` o un preset de Enchanted (`earth`, `fire`, `hunger`, `magic`, `void`, `water`). Repetible. | - |
| `.protectsAll()` | Protege de cualquier daño. | - |
| `.effect(efecto, duración[, amplificador])` | Efecto extra al activarse (además del de Enchanted). | - |
| `.protectsItems('tool' \| 'armour' \| 'any', multiplicador)` | Poppet de ítems: repara una herramienta o armadura a punto de romperse, devolviéndole esa parte de durabilidad. | - |
| `.uses(n)` | Durabilidad. | `1` |
| `.colours(primario, secundario)` / `.colors(...)` | Colores en el poppet shelf. | - |
| `.texture('...')` | Textura. | `enchanted:item/poppet` |
| `.lang('clave')` | Clave de traducción propia. | - |

```js
EnchantedEvents.registry('poppets', event => {
  // Poppet de jugador: se gasta en vez de morir por el daño indicado
  event.create('kubejs:lightning_poppet')
    .lang('poppet.kubejs.lightning')
    .protects('minecraft:lightning_bolt')  // id de tipo de daño
    .protects('#minecraft:is_explosion')   // tag de tipo de daño
    .effect('minecraft:fire_resistance', 600)  // efecto extra al activarse
    .uses(2)                               // durabilidad
    .colours(0xFFFF55, 0x5555FF)           // colores en el poppet shelf
    .texture('kubejs:item/lightning_poppet')

  // Presets de Enchanted: earth, fire, hunger, magic, void, water
  event.create('kubejs:elemental_poppet').protects('fire').protects('water').protects('earth')

  // Poppet de ítems: repara herramientas y armaduras, devolviendo el 50 % de durabilidad
  event.create('kubejs:mending_poppet').protectsItems('any', 0.5).uses(3)

  // Protege de todo, con efecto de nivel 2
  event.create('kubejs:guardian_poppet')
    .protectsAll()
    .effect('minecraft:regeneration', 200, 1)  // efecto, duración, amplificador
    .colors(0xFFD700, 0xFFFFFF)                // igual que .colours()
})
```

#### Brebajes (`brews`)

Se beben y aplican sus efectos.

| Método | Descripción | Por defecto |
|---|---|---|
| `.effect(efecto, duración[, amplificador])` | Efecto (duración en ticks); repetible. | amplificador `0` |
| `.texture('...')` | Textura. | `enchanted:item/brew_of_love` |
| `.lang('clave')` | Clave de traducción propia. | - |

```js
EnchantedEvents.registry('brews', event => {
  event.create('kubejs:brew_of_haste')
    .lang('brew.kubejs.haste')             // o .displayName('Brew of Haste')
    .effect('minecraft:haste', 2400, 1)    // efecto, duración (ticks), amplificador
    .effect('minecraft:speed', 2400)
    .texture('kubejs:item/brew_of_haste')
})
```

#### Ritos (`rites`)

Magia de círculos. Se escriben en el data pack de KubeJS (registro `enchanted:circle_magic/rite`).

| Método | Descripción | Por defecto |
|---|---|---|
| `.name('...')` | Nombre en `en_us` (clave `rite.<ns>.<id>`). | el id con mayúsculas |
| `.lang('clave')` | Clave de traducción propia (se copia a `rite.<ns>.<id>` en todos los idiomas). | - |
| `.items([...])` | Ítems que se tiran en el círculo (`'2x ítem'`). | - |
| `.smallCircle(tiza)` / `.mediumCircle(tiza)` / `.largeCircle(tiza)` | Círculo pequeño, mediano o grande dibujado con esa tiza. | - |
| `.shape(forma, tiza)` | Cualquier forma (`'enchanted:small_circle'`, ...). | - |
| `.entities(...)` | Entidades que tienen que estar en el círculo. | - |
| `.power(n)` | Poder del altar para empezar. | - |
| `.tickPower(n)` | Poder que gasta cada tick. | - |
| `.weather('none' \| 'clear' \| 'raining' \| 'thundering')` | Clima necesario. | `none` |
| `.time(desde, hasta)` | Ventana de hora del día. | - |
| `.dimensions(...)` | Dimensiones permitidas. | todas |
| `.createItem([...])` | Efecto: crea esos ítems. | - |
| `.factory(tipo)` | Cualquier tipo de factory (efecto del rito). | - |
| `.factoryOption(clave, valor)` | Opción del factory. | - |
| `.commandStep('...', ...)` | Un paso de comandos por llamada. | - |
| `.command('...')` | Un solo comando. | - |
| `.commandDelay(ticks)` | Ticks entre pasos. | - |

```js
EnchantedEvents.registry('rites', event => {
  event.create('kubejs:rite_of_diamonds')
    .name('Rite of Diamonds')
    .items(['minecraft:coal_block', '2x minecraft:redstone', 'enchanted:attuned_stone_charged'])
    .smallCircle('enchanted:ritual_chalk')
    .mediumCircle('kubejs:frost_chalk')             // tiza propia de arriba
    .power(3000)                                    // poder del altar para empezar
    .createItem(['minecraft:diamond', '2x minecraft:emerald'])

  event.create('kubejs:rite_of_the_grove')
    .lang('rite.kubejs.grove')                      // clave de traducción propia
    .items(['enchanted:rowan_sapling', 'minecraft:bone_meal'])
    .largeCircle('enchanted:ritual_chalk')
    .entities('minecraft:sheep')                    // entidades que tienen que estar en el círculo
    .weather('raining')
    .time(0, 12000)                                 // ventana de hora del día
    .dimensions('minecraft:overworld')
    .tickPower(10)                                  // poder por tick
    .factory('enchanted:forest')                    // cualquier tipo de factory
    .factoryOption('radius', 25)
    .factoryOption('spacing', 7)

  event.create('kubejs:rite_of_command')
    .items(['minecraft:command_block'])
    .shape('enchanted:small_circle', 'enchanted:otherwhere_chalk') // igual que .smallCircle()
    .commandStep('say The rite is complete')        // un paso de comandos por llamada
    .commandDelay(20)                               // ticks entre pasos

  event.create('kubejs:rite_of_noon')
    .items(['minecraft:sunflower'])
    .smallCircle('enchanted:ritual_chalk')
    .command('time set noon')                       // un solo comando
})
```

---

### Recetas (server_scripts)

Las entradas de las máquinas de Enchanted son stacks con cantidad (`'3x ítem'`), no tags.

#### Subproductos del horno de bruja: `byproduct`

`event.recipes.enchanted.byproduct(resultado, ingrediente)` (el ítem que se funde). Sin métodos extra.

```js
event.recipes.enchanted.byproduct('enchanted:breath_of_the_goddess', 'minecraft:cherry_sapling')
```

#### Destilería: `distilling`

`event.recipes.enchanted.distilling([resultados], [ingredientes])`: hasta 4 resultados y 3 ingredientes.

| Método | Descripción | Por defecto |
|---|---|---|
| `.duration(ticks)` / `.time(ticks)` | Duración. | `300` |
| `.power(n)` | Poder del altar. | `750` |

```js
event.recipes.enchanted.distilling(['enchanted:tear_of_the_goddess', 'minecraft:slime_ball'], ['3x enchanted:clay_jar', 'minecraft:lapis_lazuli'])
  .duration(400).power(1000)
```

#### Kettle y witch cauldron: `kettle`, `witch_cauldron`

`event.recipes.enchanted.kettle(resultado, [ingredientes][, poder])`. `witch_cauldron` usa la misma forma.

| Método | Descripción | Por defecto |
|---|---|---|
| `.power(n)` | Poder del altar. | `0` |
| `.requiresBottle(bool)` / `.bottle(bool)` | Hacen falta botellas de vidrio para sacar el resultado (kettle). | `false` |
| `.cookColour(color)` / `.cookColor(color)` | Color mientras cocina. | `2D155E` |
| `.finalColour(color)` / `.finalColor(color)` | Color al terminar. | `4A1AAD` |

```js
event.recipes.enchanted.kettle('3x kubejs:brew_of_haste', ['minecraft:sugar', 'minecraft:redstone', 'enchanted:whiff_of_magic'], 1000)
  .requiresBottle(true)       // hacen falta botellas para sacar el resultado
  .cookColour(0xB046A5)       // color mientras cocina
  .finalColour(0xF78FEB)      // color al terminar
event.recipes.enchanted.witch_cauldron('kubejs:frost_chalk', ['enchanted:ritual_chalk', 'minecraft:snowball', 'minecraft:ice'], 2000)
event.recipes.enchanted.witch_cauldron('kubejs:blood_chalk', ['enchanted:ritual_chalk', 'minecraft:redstone', 'minecraft:crimson_fungus'])
  .power(2000)                // igual que el 3.er argumento
  .cookColor(0x550000)        // igual que .cookColour()
  .finalColor(0xAA0000)       // igual que .finalColour()
```

#### Rueca: `spinning` / `wheel`

`event.recipes.enchanted.spinning(resultado, [3 ingredientes][, poder])`. El serializador es `enchanted:wheel`; `spinning` es un alias.

| Método | Descripción | Por defecto |
|---|---|---|
| `.power(n)` | Poder del altar. | `0` |
| `.duration(ticks)` / `.time(ticks)` | Duración. | `300` |

```js
event.recipes.enchanted.spinning('kubejs:lightning_poppet', ['enchanted:poppet', 'minecraft:lightning_rod', 'enchanted:hint_of_rebirth'], 500)
  .duration(400)
event.recipes.enchanted.wheel('kubejs:mending_poppet', ['enchanted:sturdy_poppet', 'minecraft:experience_bottle', 'minecraft:anvil'])
  .power(750).time(200)
```

---


---

<a id="excessiveutilities"></a>


## Excessive Utilities

Recetas de las máquinas de Excessive Utilities (crusher, enchanter, resonator, world interaction upgrade), los combustibles de sus generadores (con energía y duración encadenadas), las recetas con forma especiales (QED, lingotes inestables, sigilo de división, pincel, cortavidrios, bola de nieve mágica) y los data maps de conversiones.

**Mods necesarios:** Excessive Utilities (`excessive_utilities`).

| Parte | Carpeta |
|---|---|
| Data maps (`ExcessiveUtilitiesEvents.registry`) | `kubejs/startup_scripts/` |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

### Formatos de valores

| Valor | Formato |
|---|---|
| Ítem de entrada | `'minecraft:cobblestone'`, `'#c:gems/lapis'` |
| Entrada con cantidad | `'9x #c:gems/lapis'` (izquierda / derecha del enchanter) |
| Ítem de salida | `'minecraft:gravel'`, `'2x minecraft:sand'`, `Item.of('minecraft:sand', 2)` |
| Fluido de entrada | `'250x #c:lava'`, `'100x minecraft:water'`, `Fluid.of('minecraft:lava', 250)` (mB) |
| Fluido de salida | `'1000x minecraft:water'`, `Fluid.of('minecraft:lava', 100)` (mB) |
| Bloque | `'minecraft:water'`, `'#minecraft:logs'` (condiciones del world interaction) |

---

### Data maps (startup_scripts)

`ExcessiveUtilitiesEvents.registry('<mapa>', event => { ... })`. Las entradas se combinan con los valores por defecto del mod: `event.add(idOTag, valor)` sobrescribe y `event.remove(idOTag)` borra (también los valores por defecto). A la izquierda van ids o tags (`'#...'`).

| Mapa | `event.add(idOTag, valor)` |
|---|---|
| `reversing_hoe_conversion` | Bloque -> estado de bloque en el que lo convierte la Reversing Hoe. |
| `nether_lava_dunk_conversion` | Ítem tirado a la lava en el Nether -> ítem en el que se convierte. |
| `inversion_ritual_enemy_weight` | Mob que aparece en el ritual de inversión -> peso. |

```js
// Reversing Hoe: bloque -> estado de bloque
ExcessiveUtilitiesEvents.registry('reversing_hoe_conversion', event => {
  event.add('minecraft:mossy_cobblestone', 'minecraft:cobblestone')
  event.add('#minecraft:leaves', 'minecraft:oak_sapling[stage=0]')
  event.remove('minecraft:farmland')
})

// Ítems tirados a la lava en el Nether -> ítem resultante
ExcessiveUtilitiesEvents.registry('nether_lava_dunk_conversion', event => {
  event.add('minecraft:blaze_powder', '2x minecraft:blaze_rod')
  event.add('#c:ingots/copper', 'minecraft:netherite_scrap')
  event.remove('#c:nuggets/gold')
})

// Mobs del ritual de inversión, con su peso
ExcessiveUtilitiesEvents.registry('inversion_ritual_enemy_weight', event => {
  event.add('minecraft:creeper', 8)
  event.add('minecraft:witch', 2.5)
  event.remove('minecraft:phantom')
})
```

---

### Máquinas (server_scripts)

#### Crusher: `crusher`

`event.recipes.excessive_utilities.crusher(salidaPrincipal, ingrediente[, salidaSecundaria, probabilidadSecundaria])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.secondaryOutput(ítem)` | Salida secundaria. | ninguna |
| `.secondaryChance(0..1)` / `.chance(0..1)` | Probabilidad de la secundaria (ponla si hay secundaria). | `0` |
| `.ticks(n)` / `.time(n)` | Duración. | `200` |
| `.fePerTick(n)` / `.energy(n)` | FE por tick. | `20` |

```js
event.recipes.excessive_utilities.crusher('minecraft:gravel', 'minecraft:cobblestone')
event.recipes.excessive_utilities.crusher('2x minecraft:sand', '#c:gravels', 'minecraft:flint', 0.25)
event.recipes.excessive_utilities.crusher('4x minecraft:bone_meal', '#c:bones')
  .secondaryOutput('minecraft:bone_meal')
  .secondaryChance(0.5)
  .ticks(100)
  .fePerTick(40)
event.recipes.excessive_utilities.crusher('minecraft:sand', 'minecraft:sandstone')
  .secondaryOutput('minecraft:quartz')
  .chance(0.1)                           // igual que .secondaryChance()
  .time(150)                             // igual que .ticks()
  .energy(30)                            // igual que .fePerTick()
```

#### Enchanter: `enchanter`

`event.recipes.excessive_utilities.enchanter(salida, izquierda, derecha[, fePorTick, ticks])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.fePerTick(n)` / `.energy(n)` | FE por tick. | `40` |
| `.ticks(n)` / `.time(n)` | Duración. | `600` |
| `.enchantingPower(n)` | Poder de estanterías necesario. | `15` |

```js
event.recipes.excessive_utilities.enchanter('excessive_utilities:block_of_enchanted_metal', '#c:storage_blocks/gold', '9x #c:gems/lapis')
event.recipes.excessive_utilities.enchanter('2x minecraft:experience_bottle', '2x minecraft:glass_bottle', 'minecraft:emerald', 20, 200)
event.recipes.excessive_utilities.enchanter('minecraft:enchanted_golden_apple', '8x minecraft:gold_block', 'minecraft:apple')
  .fePerTick(160)
  .ticks(1600)
  .enchantingPower(30)
```

#### Resonator: `resonator`

`event.recipes.excessive_utilities.resonator(salida, ingrediente, costeGP)`

| Método | Descripción | Por defecto |
|---|---|---|
| `.gpCost(n)` / `.gp(n)` | Grid power usado. | `1` |

```js
event.recipes.excessive_utilities.resonator('excessive_utilities:heating_coil', 'minecraft:copper_block', 16)
event.recipes.excessive_utilities.resonator('minecraft:amethyst_shard', 'minecraft:quartz').gpCost(8)
event.recipes.excessive_utilities.resonator('minecraft:prismarine_shard', 'minecraft:amethyst_shard').gp(4) // igual que .gpCost()
```

#### World Interaction Upgrade: `world_interaction_item` y `world_interaction_fluid`

- `event.recipes.excessive_utilities.world_interaction_item(salida[, sobre, adyacentes])`
- `event.recipes.excessive_utilities.world_interaction_fluid(fluidoSalida[, sobre, adyacentes])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.on(bloque)` | Bloque sobre el que está la máquina. | sin condición |
| `.adjacent([bloques])` | Bloques alrededor (repite un id para pedirlo varias veces). | ninguno |
| `.behind(bloque)` | Bloque detrás. | sin condición |

Los bloques pueden ser tags (`'#minecraft:logs'`).

```js
event.recipes.excessive_utilities.world_interaction_item('minecraft:cobblestone', 'minecraft:stone', ['minecraft:water', 'minecraft:lava'])
event.recipes.excessive_utilities.world_interaction_item('minecraft:obsidian')
  .on('minecraft:crying_obsidian')
  .adjacent(['minecraft:lava', 'minecraft:lava'])
  .behind('#minecraft:logs')
event.recipes.excessive_utilities.world_interaction_fluid('100x minecraft:lava', 'minecraft:magma_block', ['minecraft:lava'])
event.recipes.excessive_utilities.world_interaction_fluid(Fluid.of('minecraft:water', 250)).behind('minecraft:ice')
```

---

### Combustibles de los generadores

Todos aceptan:

| Método | Descripción | Por defecto |
|---|---|---|
| `.fePerTick(n)` / `.energy(n)` | FE por tick. | `40` |
| `.duration(ticks)` / `.ticks(ticks)` / `.time(ticks)` | Tiempo de combustión. | `400` |

#### `single_item_fuel`

`event.recipes.excessive_utilities.single_item_fuel(tipoDeGenerador, ingrediente)`. Generadores: `ender`, `explosive`, `pink`, `nether_star`, `frosty`, `halitosis`, `death`.

```js
event.recipes.excessive_utilities.single_item_fuel('death', 'minecraft:rotten_flesh')
  .fePerTick(40)
  .duration(200)
event.recipes.excessive_utilities.single_item_fuel('pink', '#c:dyes/pink')
  .energy(60)                            // igual que .fePerTick()
  .ticks(150)                            // igual que .duration()
```

#### `item_and_fluid_fuel`

`event.recipes.excessive_utilities.item_and_fluid_fuel(tipoDeGenerador, ingredienteÍtem, ingredienteFluido)`. Generadores: `slimy`, `heated_redstone`.

```js
event.recipes.excessive_utilities.item_and_fluid_fuel('slimy', 'minecraft:slime_block', '1000x #c:milk')
  .fePerTick(40)
  .duration(900)
event.recipes.excessive_utilities.item_and_fluid_fuel('heated_redstone', '#c:storage_blocks/redstone', '1000x #c:lava')
  .fePerTick(3200)
  .time(1125)                            // igual que .duration()
```

#### `magmatic_fuel` (Lava Generator)

`event.recipes.excessive_utilities.magmatic_fuel(ingredienteFluido)`

```js
event.recipes.excessive_utilities.magmatic_fuel('10x minecraft:water')
  .fePerTick(20)
  .duration(5)
```

---

### Recetas con forma (patrón + mapa de letras)

#### QED: `qed`

`event.recipes.excessive_utilities.qed(resultado, [patrón], { A: 'ítem' }[, ticksDeCristal])`. Necesita Ender Flux Crystals alrededor del QED.

| Método | Descripción | Por defecto |
|---|---|---|
| `.crystalTicks(n)` / `.ticks(n)` / `.time(n)` | Ticks de cristal necesarios. | `300` |

```js
event.recipes.excessive_utilities.qed('excessive_utilities:ender_flux_crystal', [
  ' E ',
  'EDE',
  ' E '
], {
  E: '#c:ender_pearls',
  D: '#c:gems/diamond'
}).crystalTicks(600)
```

#### Lingotes inestables: `shaped_unstable`

`event.recipes.excessive_utilities.shaped_unstable(resultado, [patrón], { A: 'ítem' })`

| Método | Descripción | Por defecto |
|---|---|---|
| `.stability('either' \| 'stable' \| 'unstable')` | Qué lingotes inestables se aceptan. | `'either'` |

```js
event.recipes.excessive_utilities.shaped_unstable('minecraft:beacon', ['UUU', 'UNU', 'OOO'], {
  U: 'excessive_utilities:unstable_ingot',
  N: 'minecraft:nether_star',
  O: 'minecraft:obsidian'
}).stability('unstable')
```

#### Sigilo de división: `shaped_division`

`event.recipes.excessive_utilities.shaped_division(resultado, [patrón], { A: 'ítem' })`

| Método | Descripción | Por defecto |
|---|---|---|
| `.inversion('either' \| 'inverted' \| 'uninverted')` | Estado exigido del sigilo. | `'either'` |

```js
event.recipes.excessive_utilities.shaped_division('excessive_utilities:unstable_ingot', ['I', 'S', 'D'], {
  I: '#c:ingots/iron',
  S: 'excessive_utilities:division_sigil',
  D: '#c:gems/diamond'
}).inversion('uninverted')
```

#### Recetas con herramienta especial: `keep_paintbrush`, `damage_glass_cutter`, `snow_globe`

`event.recipes.excessive_utilities.<tipo>(resultado, [patrón], { A: 'ítem' })`, sin métodos extra.

- `keep_paintbrush`: el pincel se queda en la cuadrícula.
- `damage_glass_cutter`: el cortavidrios recibe daño.
- `snow_globe`: usa la bola de nieve mágica.

```js
event.recipes.excessive_utilities.keep_paintbrush('8x minecraft:white_wool', ['WWW', 'WPW', 'WWW'], {
  W: '#minecraft:wool',
  P: 'excessive_utilities:paintbrush'
})
event.recipes.excessive_utilities.damage_glass_cutter('4x minecraft:glass_pane', ['G', 'C'], {
  G: '#c:glass_blocks',
  C: 'excessive_utilities:glass_cutter'
})
event.recipes.excessive_utilities.snow_globe('minecraft:snow_block', ['SSS', 'SGS', 'SSS'], {
  S: 'minecraft:snowball',
  G: 'excessive_utilities:magical_snow_globe'
})
```

---


---

<a id="extendedcrafting"></a>


## Extended Crafting

Recetas de todas las mesas (básica, avanzada, élite y definitiva), el ender crafter, el flux crafter, el crafting core de combinación y el compresor; registro de singularidades, catalizadores del compresor y componentes de crafteo.

Con Extended Crafting instalado también tienes el **KubeJS Recipe Maker** para crear recetas desde una interfaz en el juego: mira [Recipe Maker](#recipe-maker).

**Mods necesarios:** Extended Crafting 7.0.x (y Cucumber, que Extended Crafting ya pide).

| Parte | Carpeta |
|---|---|
| Registros (`ExtendedCraftingEvents.registry`, `StartupEvents.registry`) | `kubejs/startup_scripts/` |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

---

### Registros (startup_scripts)

#### Singularidades: `ExtendedCraftingEvents.registry('singularities', ...)`

Extended Crafting no tiene registro de singularidades (las lee de `config/extendedcrafting/singularities/*.json`). Las de KubeJS Infinity Extras se añaden a su lista en cada recarga de recetas, se sincronizan con los clientes, reciben una receta del compresor y se ven en JEI. Los ids sin espacio de nombres reciben `kubejs`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.name('Uranium')` | Nombre en `en_us` (clave `singularity.<ns>.<id>`). | el id con mayúsculas |
| `.lang('clave')` | Clave de traducción propia. | `singularity.<ns>.<id>` |
| `.colors(overlay, underlay)` | Los dos colores (números o textos `'RRGGBB'`). | - |
| `.color('808080')` | Un solo color; el underlay es un tono más oscuro. | - |
| `.ingredient('#c:ingots/uranium')` | Tag o id del ítem que se comprime. | - |
| `.items('a', 'b', ...)` | Varios ítems que se comprimen. | - |
| `.materialCount(n)` / `.count(n)` | Cantidad de material necesaria. | config `singularity_materials_required` |
| `.inUltimateSingularity(bool)` | Si entra en la singularidad definitiva. | `true` |
| `.catalyst('id')` | Catalizador de la receta del compresor. | valor de la config |
| `.powerCost(n)` / `.energy(n)` | Coste de energía de la receta del compresor. | valor de la config |
| `.powerRate(n)` | FE/t de la receta del compresor. | valor de la config |
| `.noRecipe()` | Sin receta automática del compresor (escríbela tú). | con receta |

```js
ExtendedCraftingEvents.registry('singularities', event => {
  event.create('uranium')                // id kubejs:uranium
    .name('Uranium')                     // nombre en_us
    .colors(0x4AA43A, 0x2B6122)          // overlay, underlay (números o textos 'RRGGBB')
    .ingredient('#c:ingots/uranium')     // tag o id que se comprime
    .materialCount(2000)
    .inUltimateSingularity(true)
    .catalyst('extendedcrafting:ultimate_catalyst')
    .powerCost(5000000)                  // alias .energy()
    .powerRate(5000)                     // FE/t

  event.create('kubejs:cobblestone')
    .lang('singularity.kubejs.cobble')   // clave de traducción propia
    .color('808080')                     // un color; el underlay es más oscuro
    .items('minecraft:cobblestone', 'minecraft:cobbled_deepslate')
    .count(10000)                        // igual que .materialCount()

  event.create('kubejs:special')
    .colors('FF00FF', '7F007F')
    .ingredient('minecraft:nether_star') // sin nombre: se genera "Special" a partir del id
    .inUltimateSingularity(false)
    .energy(8000000)                     // igual que .powerCost()
    .noRecipe()                          // sin receta automática del compresor
})
```

#### Catalizadores del compresor: `ExtendedCraftingEvents.registry('catalysts', ...)`

Los "núcleos" que van en la ranura de catalizador del compresor. Es un builder de ítem normal de KubeJS (`.displayName()`, `.texture()`, `.rarity()`, ...) con `.lang('clave')`. Textura por defecto: `extendedcrafting:item/basic_catalyst`. Sin `.lang()` ni `.displayName()`, el nombre sale del id.

```js
ExtendedCraftingEvents.registry('catalysts', event => {
  event.create('kubejs:uranium_catalyst')
    .lang('item.kubejs.uranium_core')      // clave de traducción propia
    .texture('kubejs:item/uranium_catalyst')
    .rarity('rare')
})
```

#### Componentes de crafteo: `ExtendedCraftingEvents.registry('components', ...)`

Igual que los catalizadores. Textura por defecto: `extendedcrafting:item/basic_component`.

```js
ExtendedCraftingEvents.registry('components', event => {
  event.create('kubejs:uranium_component')
    .displayName('Uranium Component')
})
```

#### Los mismos ítems desde el registro normal

Tipos `extendedcrafting:catalyst` y `extendedcrafting:component`:

```js
StartupEvents.registry('item', event => {
  event.create('kubejs:void_catalyst', 'extendedcrafting:catalyst')
  event.create('kubejs:void_component', 'extendedcrafting:component')
})
```

---

### Recetas (server_scripts)

#### Mesas: `shaped_table` y `shapeless_table`

- `event.recipes.extendedcrafting.shaped_table(resultado, [patrón], { A: 'ítem', ... })`
- `event.recipes.extendedcrafting.shapeless_table(resultado, [ingredientes])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.tier(n)` | `0` = cualquier mesa con espacio suficiente, `1` básica 3x3, `2` avanzada 5x5, `3` élite 7x7, `4` definitiva 9x9. | `0` |

```js
// Tier 0: cualquier mesa donde quepa el patrón (sin .tier())
event.recipes.extendedcrafting.shaped_table('minecraft:golden_apple', [
  'GGG',
  'GAG',
  'GGG'
], {
  G: '#c:ingots/gold',
  A: 'minecraft:apple'
})

event.recipes.extendedcrafting.shapeless_table('minecraft:cake', [
  'minecraft:milk_bucket', 'minecraft:sugar', 'minecraft:egg', 'minecraft:wheat'
])

// Tier 1: mesa básica (3x3)
event.recipes.extendedcrafting.shaped_table('extendedcrafting:basic_component', [
  'III',
  'IRI',
  'III'
], {
  I: '#c:ingots/iron',
  R: '#c:dusts/redstone'
}).tier(1)

// Tier 2: mesa avanzada (5x5)
event.recipes.extendedcrafting.shaped_table('minecraft:diamond_block', [
  'DDDDD',
  'D   D',
  'D N D',
  'D   D',
  'DDDDD'
], {
  D: 'minecraft:diamond',
  N: 'minecraft:nether_star'
}).tier(2)

// Tier 3: mesa élite (7x7)
event.recipes.extendedcrafting.shaped_table('minecraft:beacon', [
  'OOOOOOO',
  'OGGGGGO',
  'OG   GO',
  'OG N GO',
  'OG   GO',
  'OGGGGGO',
  'OOOOOOO'
], {
  O: 'minecraft:obsidian',
  G: 'minecraft:glass',
  N: 'minecraft:nether_star'
}).tier(3)

// Tier 4: mesa definitiva (9x9)
event.recipes.extendedcrafting.shaped_table('minecraft:dragon_egg', [
  'NNNNNNNNN',
  'NEEEEEEEN',
  'NE     EN',
  'NE  H  EN',
  'NE HSH EN',
  'NE  H  EN',
  'NE     EN',
  'NEEEEEEEN',
  'NNNNNNNNN'
], {
  N: 'minecraft:netherite_block',
  E: 'minecraft:end_stone_bricks',
  H: 'minecraft:dragon_head',
  S: 'minecraft:nether_star'
}).tier(4)

event.recipes.extendedcrafting.shapeless_table('2x minecraft:netherite_ingot', [
  'minecraft:netherite_scrap', 'minecraft:netherite_scrap', 'minecraft:netherite_scrap',
  'minecraft:netherite_scrap', '#c:ingots/gold', '#c:ingots/gold'
]).tier(1)
```

#### Crafting core (combinación): `combination`

`event.recipes.extendedcrafting.combination(resultado, entradaDelNúcleo, [ítemsDeLosPedestales])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.powerCost(n)` / `.energy(n)` | Energía total. | `100000` |
| `.powerRate(n)` | FE/t. | `500` |

```js
event.recipes.extendedcrafting.combination('minecraft:elytra', 'minecraft:phantom_membrane', [
  'minecraft:feather', 'minecraft:feather', 'minecraft:feather', 'minecraft:feather'
]).powerCost(500000).powerRate(1000)

event.recipes.extendedcrafting.combination('kubejs:void_catalyst', 'extendedcrafting:advanced_catalyst', [
  'kubejs:void_component', 'kubejs:void_component', 'kubejs:void_component', 'kubejs:void_component'
]).energy(1000000)                       // igual que .powerCost()
```

#### Compresor: `compressor`

`event.recipes.extendedcrafting.compressor(resultado, 'Nx entrada'[, catalizador])`. La cantidad de la entrada es la que pide el compresor.

| Método | Descripción | Por defecto |
|---|---|---|
| `.catalyst(ítem)` | Catalizador. | `extendedcrafting:ultimate_catalyst` |
| `.powerCost(n)` / `.energy(n)` | Energía total. | `5000000` |
| `.powerRate(n)` | FE/t. | `5000` |

```js
event.recipes.extendedcrafting.compressor('minecraft:nether_star', '64x minecraft:wither_skeleton_skull',
  'extendedcrafting:ultimate_catalyst')
  .powerCost(10000000)
  .powerRate(10000)

event.recipes.extendedcrafting.compressor('kubejs:uranium_catalyst', '1000x #c:ingots/uranium')
  .catalyst('extendedcrafting:basic_catalyst')
  .energy(2000000)                       // igual que .powerCost()

// Receta propia para una singularidad registrada con .noRecipe()
event.recipes.extendedcrafting.compressor(Item.of('extendedcrafting:singularity', '[extendedcrafting:singularity_id="kubejs:special"]'),
  '16x minecraft:nether_star', 'kubejs:uranium_catalyst')
  .powerCost(20000000)
```

#### Ender crafter: `shaped_ender_crafter` y `shapeless_ender_crafter`

| Método | Descripción | Por defecto |
|---|---|---|
| `.craftingTime(s)` / `.time(s)` | Tiempo de crafteo. | `20` (valor de la config de Extended Crafting) |

```js
event.recipes.extendedcrafting.shaped_ender_crafter('minecraft:ender_eye', [' P ', 'PBP', ' P '], {
  P: 'minecraft:ender_pearl',
  B: 'minecraft:blaze_powder'
}).craftingTime(40)
event.recipes.extendedcrafting.shapeless_ender_crafter('4x minecraft:end_stone', ['minecraft:stone', 'minecraft:ender_pearl']).time(20)
```

#### Flux crafter: `shaped_flux_crafter` y `shapeless_flux_crafter`

| Método | Descripción | Por defecto |
|---|---|---|
| `.powerRequired(n)` / `.power(n)` / `.energy(n)` | Energía total necesaria. | `100000` |
| `.powerRate(n)` | FE/t. | `1000` |

```js
event.recipes.extendedcrafting.shaped_flux_crafter('minecraft:beacon', ['GGG', 'GNG', 'OOO'], {
  G: 'minecraft:glass',
  N: 'minecraft:nether_star',
  O: 'minecraft:obsidian'
})
  .powerRequired(1000000)
  .powerRate(5000)
event.recipes.extendedcrafting.shapeless_flux_crafter('minecraft:redstone_block', ['minecraft:redstone', 'minecraft:redstone', 'minecraft:redstone', 'minecraft:glowstone_dust']).powerRequired(200000)
event.recipes.extendedcrafting.shapeless_flux_crafter('minecraft:glowstone', ['minecraft:glowstone_dust', 'minecraft:glowstone_dust']).power(50000) // igual que .powerRequired()
```

---


---

<a id="farmingforblockheads"></a>


## Farming for Blockheads

Entradas del mercado (Market) como recetas reales, y registro de categorías y presets del mercado.

**Mods necesarios:** Farming for Blockheads 21.1.9 o superior (`.sortIndex()` en las entradas pide la 21.1.14+).

| Parte | Carpeta |
|---|---|
| Categorías y presets (`FarmingForBlockheadsEvents.registry`) | `kubejs/startup_scripts/` (cambiar algo pide reiniciar el juego) |
| Entradas del mercado (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

Las categorías y los presets son archivos de data pack del mod (`data/<ns>/market_categories`, `data/<ns>/market_presets`); se generan en el data pack de KubeJS en cada recarga.

---

### Categorías del mercado: `FarmingForBlockheadsEvents.registry('market_categories', ...)`

Los botones de filtro de la izquierda del Market. Ids del mod: `farmingforblockheads:seeds` (10), `:saplings` (20), `:flowers` (30), `:other` (40). Usar un id existente lo sobrescribe.

| Método | Descripción | Por defecto |
|---|---|---|
| `.icon(ítem)` | Ítem que se ve en el botón. | - |
| `.tooltip('...')` / `.name('...')` / `.displayName('...')` | Texto al pasar el ratón = nombre `en_us` generado. | generado desde el id |
| `.lang('clave')` | Clave de traducción propia. | - |
| `.sortIndex(n)` | Orden de los botones. | - |

```js
FarmingForBlockheadsEvents.registry('market_categories', event => {
  event.create('kubejs:gems')            // los nombres sin espacio de nombres reciben "kubejs"
    .icon('minecraft:diamond')           // ítem del botón
    .tooltip('Gems & Minerals')          // texto al pasar el ratón
    .sortIndex(50)                       // orden

  // Clave propia: añade "category.kubejs.mob_drops" en kubejs/assets/kubejs/lang/<idioma>.json
  event.create('kubejs:mob_drops')
    .icon('minecraft:bone')
    .lang('category.kubejs.mob_drops')
    .sortIndex(60)

  event.create('kubejs:tools')
    .icon('minecraft:iron_pickaxe')
    .name('Tools')                       // igual que .tooltip()
    .sortIndex(70)

  event.create('kubejs:food')
    .icon('minecraft:bread')
    .displayName('Food')                 // igual que .tooltip()

  // Reutilizar un id existente lo sobrescribe (aquí: icono nuevo para "Other", que conserva su nombre)
  event.create('farmingforblockheads:other')
    .icon('minecraft:composter')
    .sortIndex(40)
})
```

---

### Presets del mercado: `FarmingForBlockheadsEvents.registry('market_presets', ...)`

Precio por defecto compartido y un interruptor para un grupo de entradas. El addon siempre trae `kjsinfinityextras:default` (activado, 1 esmeralda), que usan las entradas sin preset.

| Método | Descripción | Por defecto |
|---|---|---|
| `.enabled(bool)` | Se vende por defecto (la config aún puede desactivarlo). Con `false` solo sale si se activa en la config del mod. | - |
| `.payment(ingrediente[, cantidad])` | Ítem o `#tag` y cantidad. | cantidad `1` |
| `.paymentTooltip('...')` | Texto opcional en la ranura del precio. | - |

```js
FarmingForBlockheadsEvents.registry('market_presets', event => {
  event.create('kubejs:gems')
    .enabled(true)
    .payment('minecraft:emerald', 8)       // ingrediente + cantidad

  event.create('kubejs:cheap')
    .payment('#c:nuggets/gold')            // cantidad 1
    .paymentTooltip('Any gold nugget')     // texto en el precio

  event.create('kubejs:disabled_group')
    .enabled(false)                         // solo si se activa en la config del mod
})
```

---

### Entradas del mercado: `market` (server_scripts)

Son recetas reales del tipo `farmingforblockheads:market` (se ven en JEI).

`event.recipes.farmingforblockheads.market(resultado[, categoría[, preset[, pago]]])`: categoría por defecto `farmingforblockheads:other`, preset por defecto `kjsinfinityextras:default`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.payment(ítem)` / `.price(ítem)` / `.cost(ítem)` | Precio propio (`'2x ítem'`, `'#tag'`). | el del preset |
| `.paymentTooltip('...')` | Texto en el precio. | - |
| `.icon(ítem)` | Icono propio de la entrada. | el resultado |
| `.sortIndex(n)` / `.sort_index(n)` | Orden dentro de la pestaña (21.1.14+). | - |

```js
ServerEvents.recipes(event => {
  // cuesta 8 esmeraldas (el precio del preset)
  event.recipes.farmingforblockheads.market('minecraft:diamond', 'kubejs:gems', 'kubejs:gems')

  // precio propio como 4.º argumento
  event.recipes.farmingforblockheads.market('2x minecraft:emerald', 'kubejs:gems', 'kubejs:gems', '3x minecraft:gold_ingot')

  // 1 esmeralda (preset por defecto), precio con un método encadenado
  event.recipes.farmingforblockheads.market('minecraft:bone', 'kubejs:mob_drops')
    .payment('2x minecraft:rotten_flesh')

  // precio con texto, icono propio y orden dentro de la pestaña
  event.recipes.farmingforblockheads.market('minecraft:sugar_cane', 'farmingforblockheads:seeds', 'minecraft:seeds')
    .payment('4x #c:crops/wheat')
    .paymentTooltip('Any wheat')
    .icon('minecraft:paper')
    .sortIndex(5) // 21.1.14+

  // solo el resultado: categoría "other", preset por defecto, precio del preset
  event.recipes.farmingforblockheads.market('minecraft:cactus')

  event.recipes.farmingforblockheads.market('minecraft:string', 'kubejs:mob_drops').price('minecraft:spider_eye') // igual que .payment()
  event.recipes.farmingforblockheads.market('minecraft:feather', 'kubejs:mob_drops').cost('2x minecraft:wheat_seeds') // igual que .payment()

  // Quitar entradas como cualquier receta
  event.remove({ type: 'farmingforblockheads:market', output: 'minecraft:melon_seeds' })
})
```

---


---

<a id="ftbchunks"></a>


## FTB Chunks

Eventos al entrar y salir de tierras reclamadas, y el binding `FTBChunksExtras` (consultar y reclamar chunks, cargarlos a la fuerza, límites de reclamo por jugador y protección).

FTB XMod Compat ya trae (y aquí no se repite): `FTBChunksEvents.before('claim' | 'unclaim' | 'load' | 'unload', e => ...)` (cancelar / `e.setCustomResult(clave)`) y `FTBChunksEvents.after(...)`. KubeJS Infinity Extras añade el grupo `FTBChunksExtrasEvents` y el binding `FTBChunksExtras`.

**Mods necesarios:** FTB Chunks 2101.1.x y FTB XMod Compat 21.1.x.

**Carpeta:** `kubejs/server_scripts/`.

Las posiciones son posiciones de bloque (`[x, y, z]` o un `BlockPos`); se usa el chunk que las contiene.

---

### Eventos: `FTBChunksExtrasEvents`

`enteredClaim(event => ...)` y `leftClaim(event => ...)`: el jugador entra o sale de tierra reclamada.

| Propiedad | Valor |
|---|---|
| `event.player` | El jugador. |
| `event.team` / `event.teamName` / `event.teamId` | El equipo dueño, su nombre y su id. |
| `event.chunk` | El chunk reclamado. |
| `event.memberOrAlly` | Si el jugador es miembro o aliado del equipo. |

```js
FTBChunksExtrasEvents.enteredClaim(event => {
  if (!event.memberOrAlly) {
    event.player.setStatusMessage(Text.yellow(`Entering ${event.teamName}'s land`))
  }
})

FTBChunksExtrasEvents.leftClaim(event => {
  event.player.setStatusMessage(Text.gray(`Leaving ${event.teamName}'s land`))
})
```

---

### Binding: `FTBChunksExtras`

#### Consultas y acciones de reclamo

| Función | Descripción |
|---|---|
| `isClaimed(mundo, pos)` | Si el chunk está reclamado. |
| `getClaim(mundo, pos)` | El `ClaimedChunk` (o `null`). |
| `getOwnerName(mundo, pos)` / `getOwnerId(mundo, pos)` | Nombre / id del equipo dueño. |
| `isForceLoaded(mundo, pos)` | Si está cargado a la fuerza. |
| `isMemberOrAlly(mundo, pos, jugador)` | Si el jugador es miembro o aliado del dueño. |
| `allowsPvp(mundo, pos)` / `allowsExplosions(mundo, pos)` / `allowsMobGriefing(mundo, pos)` | Ajustes del reclamo. |
| `claim(jugador, pos)` | Reclama como el jugador (se aplican límites y reglas, salta `FTBChunksEvents.before('claim')`). Devuelve `'success'` o un id de problema como `'ftbchunks.claim_result.not_enough_power'`. |
| `unclaim(jugador, pos)` | Quita el reclamo como el jugador. |
| `forceLoad(jugador, pos)` / `unforceLoad(jugador, pos)` | Carga a la fuerza / deja de cargar. |
| `adminUnclaim(mundo, pos)` | Quita el reclamo de cualquier equipo. |

```js
BlockEvents.rightClicked('minecraft:lodestone', event => {
  let player = event.player
  let level = event.level
  let pos = event.block.pos

  if (FTBChunksExtras.isClaimed(level, pos)) {
    player.tell(`Owned by ${FTBChunksExtras.getOwnerName(level, pos)} (${FTBChunksExtras.getOwnerId(level, pos)}), force loaded: ${FTBChunksExtras.isForceLoaded(level, pos)}`)
    player.tell(`pvp: ${FTBChunksExtras.allowsPvp(level, pos)}, explosions: ${FTBChunksExtras.allowsExplosions(level, pos)}, griefing: ${FTBChunksExtras.allowsMobGriefing(level, pos)}`)
    if (FTBChunksExtras.isMemberOrAlly(level, pos, player)) {
      console.info(FTBChunksExtras.getClaim(level, pos))
    }
  } else {
    // reclamar como el jugador: se aplican límites y reglas
    let result = FTBChunksExtras.claim(player, pos)
    player.tell(result == 'success' ? 'Chunk claimed!' : Text.translate(result))
  }
})

BlockEvents.rightClicked('minecraft:crying_obsidian', event => {
  let player = event.player
  let pos = event.block.pos
  if (player.crouching) {
    FTBChunksExtras.unforceLoad(player, pos)   // deja de cargar
    FTBChunksExtras.unclaim(player, pos)       // quita el reclamo
  } else {
    FTBChunksExtras.forceLoad(player, pos)     // carga a la fuerza
  }
})

BlockEvents.rightClicked('minecraft:bedrock', event => {
  FTBChunksExtras.adminUnclaim(event.level, event.block.pos) // quita el reclamo de cualquier equipo
})
```

#### Límites de reclamo y carga (bonus personal, como `/ftbchunks admin extra_claim_chunks`)

| Función | Descripción |
|---|---|
| `getExtraClaimChunks(jugador)` / `setExtraClaimChunks(jugador, n)` / `addExtraClaimChunks(jugador, n)` | Chunks de reclamo extra. |
| `getExtraForceLoadChunks(jugador)` / `setExtraForceLoadChunks(jugador, n)` / `addExtraForceLoadChunks(jugador, n)` | Chunks de carga extra. |
| `getMaxClaimChunks(jugador)` / `getClaimedCount(jugador)` | Máximo de reclamo / usados. |
| `getMaxForceLoadChunks(jugador)` / `getForceLoadedCount(jugador)` | Máximo de carga / usados. |

```js
FTBQuestsEvents.completed('#land_expansion', event => {
  event.onlineMembers.forEach(player => {
    FTBChunksExtras.addExtraClaimChunks(player, 10)
    FTBChunksExtras.addExtraForceLoadChunks(player, 2)
    player.tell(`You can now claim ${FTBChunksExtras.getMaxClaimChunks(player)} chunks (${FTBChunksExtras.getClaimedCount(player)} used)`)
  })
})

PlayerEvents.loggedIn(event => {
  let player = event.player
  FTBChunksExtras.setExtraClaimChunks(player, 5)              // fija el bonus
  FTBChunksExtras.setExtraForceLoadChunks(player, 1)
  console.info(FTBChunksExtras.getExtraClaimChunks(player))
  console.info(FTBChunksExtras.getExtraForceLoadChunks(player))
  console.info(`${FTBChunksExtras.getForceLoadedCount(player)}/${FTBChunksExtras.getMaxForceLoadChunks(player)} force loaded`)
})
```

#### Protección

| Función | Descripción |
|---|---|
| `isProtected(jugador, pos, tipo)` | Si la protección impide la acción: `'edit_block'`, `'interact_block'`, `'right_click_item'`, `'edit_fluid'`, `'interact_entity'`, `'attack_nonliving_entity'`. |
| `setBypassProtection(jugador, bool)` / `getBypassProtection(jugador)` | El mismo indicador que `/ftbchunks admin bypass_protection`. |

```js
ItemEvents.rightClicked('minecraft:blaze_rod', event => {
  let player = event.player
  if (FTBChunksExtras.isProtected(player, player.blockPosition(), 'edit_block')) {
    player.tell(Text.red('You can not use this here'))
    event.cancel()
  }
})

ItemEvents.rightClicked('minecraft:command_block', event => {
  let player = event.player
  FTBChunksExtras.setBypassProtection(player, !FTBChunksExtras.getBypassProtection(player)) // alterna el bypass
})
```

---


---

<a id="ftbechoes"></a>


## FTB Echoes

FTB Echoes no tiene soporte propio de KubeJS ni tipos de receta. KubeJS Infinity Extras añade:

- `FTBEchoesExtrasEvents.echoes(e => ...)`: definiciones de ecos (`data/<ns>/echo_definitions`) desde scripts; `/reload` funciona.
- `FTBEchoesExtras`: progreso, recompensas, stock de la tienda, pantalla del eco, moneda y game stages.

Los índices de las etapas empiezan en 0.

**Mods necesarios:** FTB Echoes 21.1.x (y FTB Library y FTB Teams).

**Carpeta:** `kubejs/server_scripts/`.

---

### Definiciones de ecos: `FTBEchoesExtrasEvents.echoes(event => { ... })`

`event.create(id)` crea un eco (el id es también el del archivo de datos: reemplaza un eco con el mismo id). `event.remove(id)` quita uno.

#### Métodos del eco

| Método | Descripción |
|---|---|
| `.title(texto)` | Título. |
| `.villager(tipo, profesión, nivel[, sombrero])` | Aldeano proyectado (con `false` se oculta el sombrero). |
| `.noModel()` | Sin aldeano proyectado. |
| `.allComplete(texto)` | Texto cuando todas las etapas están hechas. |
| `.stage(s => ...)` | Añade una etapa (repetible). |

#### Métodos de la etapa (`s => s...`)

| Método | Descripción |
|---|---|
| `.title(texto)` | Título de la etapa. |
| `.hideTitleInLore()` | Oculta el título en la historia. |
| `.requiredStage(stage)` | Game stage necesario para completarla (los stages de KubeJS valen). |
| `.text(texto)` | Texto de la historia (`\n` para saltos de línea). |
| `.image(textura[, ancho, alto[, alineación]])` | Imagen (`'left'`, `'center'`, `'right'`). |
| `.audio(sonido[, texto])` | Audio con un botón opcional. |
| `.notReady(texto)` / `.ready(texto)` / `.completed(texto)` | Textos según el estado. |
| `.shop(nombre, t => ...)` | Entrada de la tienda. |
| `.reward(r => ...)` | Recompensa de la etapa. |

#### Entradas de la tienda (`t => t...`)

| Método | Descripción |
|---|---|
| `.item(ítem)` | Ítem que se compra. |
| `.command(comando[, permiso[, silencioso]])` | Comando en vez de ítem (necesita `.icon()`). |
| `.icon(icono)` | Icono de la entrada. |
| `.cost(n)` | Precio en moneda. |
| `.description(texto)` | Descripción. |
| `.maxClaims(n)` | Compras máximas. |
| `.perPlayerMaxClaims()` | El máximo es por jugador en vez de por equipo. |
| `.maxStage(n)` | Solo disponible hasta esa etapa. |

#### Recompensas (`r => r...`)

| Método | Descripción |
|---|---|
| `.item(ítem)` | Ítem. |
| `.experience(n)` | Experiencia. |
| `.currency(n)` | Moneda. |
| `.command(comando[, permiso[, silencioso]])` | Comando. |
| `.commandDescription(texto)` | Descripción del comando. |
| `.description(texto)` | Descripción. |
| `.manualClaim()` | Se reclama desde la pantalla del eco en vez de automáticamente. |

```js
FTBEchoesExtrasEvents.echoes(event => {
  event.create('kubejs:the_wanderer')           // también el id del archivo: reemplaza un eco con el mismo id
    .title(Text.gold('The Wanderer'))
    .villager('minecraft:savanna', 'minecraft:cartographer', 3) // aldeano proyectado
    .allComplete(Text.lightPurple('The Wanderer has nothing more to teach you.'))
    .stage(stage => stage
      .title('First Steps')
      .requiredStage('wanderer_1')                // game stage necesario
      .text('Every journey begins with a single step.\nFind some iron.')
      .image('ftblibrary:icons/player', 32, 32, 'center')
      .audio('music_disc.mellohi', 'Listen')
      .notReady('Come back once you have found iron.')
      .ready('Well done, traveller!')
      .completed('You found the iron.')
      .shop('maps', shop => shop
        .item('3x minecraft:map')
        .cost(2)
        .description('Blank maps for your travels')
        .maxClaims(5)
        .perPlayerMaxClaims())
      .shop('bonus_xp', shop => shop
        .command('/xp add @s 100', 2)              // las entradas de comando necesitan icono
        .icon('ftblibrary:icons/settings')
        .description('100 XP')
        .cost(4)
        .maxStage(1))                              // solo hasta la etapa 1
      .reward(reward => reward
        .item('minecraft:compass')
        .experience(10)
        .currency(2)
        .description('A compass to guide you')))
    .stage(stage => stage
      .title('Into the Unknown')
      .hideTitleInLore()                           // sin título en la historia
      .requiredStage('wanderer_2')
      .text('Now cross the Nether.')
      .image('ftblibrary:icons/fire')              // imagen sin tamaño
      .audio('music_disc.pigstep')                 // audio sin texto
      .notReady('The Nether awaits.')
      .ready('You survived!')
      .reward(reward => reward
        .command('/give @s minecraft:ender_pearl 4', 2, true) // permiso, silencioso
        .commandDescription('4 Ender Pearls')
        .manualClaim()))                           // se reclama desde la pantalla del eco

  event.create('kubejs:the_hermit')
    .title('The Hermit')
    .villager('minecraft:taiga', 'minecraft:librarian', 2, false) // sin sombrero
    .stage(stage => stage.text('...'))

  event.create('kubejs:the_voice')
    .title('The Voice')
    .noModel()                                     // sin aldeano proyectado
    .stage(stage => stage.text('You hear a voice.'))

  event.remove('ftbechoes:test_echo1')
})

// Dar los game stages que piden las etapas
PlayerEvents.inventoryChanged('minecraft:iron_ingot', event => event.player.stages.add('wanderer_1'))
```

---

### Binding: `FTBEchoesExtras`

| Función | Descripción |
|---|---|
| `getEchoIds()` / `exists(id)` | Ids de los ecos / si existe. |
| `getStageCount(id)` | Número de etapas. |
| `getRequiredGameStage(id, etapa)` | Game stage que pide una etapa. |
| `getCurrentStage(jugador, id)` | Etapas completadas. |
| `isStageCompleted(jugador, id, etapa)` / `isCompleted(jugador, id)` | Si una etapa / el eco entero está completado. |
| `tryCompleteStage(jugador, id)` | Completa la etapa actual como el botón de la pantalla (pide el game stage, da las recompensas automáticas). |
| `setStage(jugador, id, etapasCompletadas)` / `reset(jugador, id)` | Fija / reinicia el progreso (sin dar recompensas). |
| `isRewardClaimed(jugador, id, etapa)` / `claimReward(jugador, id, etapa)` | Recompensa reclamada / reclamarla. |
| `resetReward(jugador, id, etapa)` / `resetAllRewards(jugador, id)` | Deja sin reclamar una / todas. |
| `resetShopStock(jugador, id)` | Repone la tienda. |
| `open(jugador, id[, página])` | Abre la pantalla del eco (`'lore'` o `'shop'`). |
| `getCurrency(jugador)` / `giveCurrency(jugador, n)` / `takeCurrency(jugador, n)` | Moneda. |
| `getCurrencyProvider()` | Proveedor de moneda en uso. |
| `hasGameStage(jugador, s)` / `addGameStage(jugador, s)` / `removeGameStage(jugador, s)` | Game stages. |
| `getStageProvider()` | Proveedor de game stages en uso. |

```js
ItemEvents.rightClicked('minecraft:spyglass', event => {
  let player = event.player
  let echo = 'kubejs:the_wanderer'

  if (player.crouching) {
    FTBEchoesExtras.open(player, echo, 'shop')     // abre la tienda
    return
  }

  let done = FTBEchoesExtras.getCurrentStage(player, echo)
  player.tell(`${done}/${FTBEchoesExtras.getStageCount(echo)} stages done, currency: ${FTBEchoesExtras.getCurrency(player)}`)

  // completa la etapa actual como el botón de la pantalla
  if (FTBEchoesExtras.tryCompleteStage(player, echo)) player.tell('Stage completed!')
})

ItemEvents.rightClicked('minecraft:recovery_compass', event => {
  let player = event.player
  let echo = 'kubejs:the_wanderer'

  FTBEchoesExtras.open(player, echo)               // pantalla del eco
  console.info(FTBEchoesExtras.getEchoIds())
  console.info(FTBEchoesExtras.exists(echo))
  console.info(FTBEchoesExtras.getRequiredGameStage(echo, 0))
  console.info(FTBEchoesExtras.isStageCompleted(player, echo, 0))
  console.info(FTBEchoesExtras.isCompleted(player, echo))
  console.info(FTBEchoesExtras.isRewardClaimed(player, echo, 0))
  FTBEchoesExtras.claimReward(player, echo, 1)
  FTBEchoesExtras.resetReward(player, echo, 1)
  FTBEchoesExtras.resetAllRewards(player, echo)
  FTBEchoesExtras.resetShopStock(player, echo)
  FTBEchoesExtras.setStage(player, echo, 1)        // 1 etapa completada (sin recompensas)
  FTBEchoesExtras.giveCurrency(player, 5)
  FTBEchoesExtras.takeCurrency(player, 2)
  console.info(FTBEchoesExtras.getCurrencyProvider())
  FTBEchoesExtras.addGameStage(player, 'wanderer_2')
  console.info(FTBEchoesExtras.hasGameStage(player, 'wanderer_2'))
  FTBEchoesExtras.removeGameStage(player, 'wanderer_2')
  console.info(FTBEchoesExtras.getStageProvider())
})

PlayerEvents.loggedIn(event => {
  FTBEchoesExtras.reset(event.player, 'kubejs:the_voice') // reinicia el progreso
})
```

---


---

<a id="ftbquests"></a>


## FTB Quests

Eventos extra (reclamar recompensas, entregar ítems, abrir cajas de botín) y el binding `FTBQuestsExtras` (abrir el libro, reclamar y dar recompensas, progreso de equipos sin jugadores conectados, cajas de botín y búsquedas).

FTB XMod Compat ya trae (y aquí no se repite): el binding `FTBQuests` (`getObject`, `getData`, `getFile`, ...), `player.data.ftbquests.complete(id)` / `reset(id)` / `addProgress(id, n)` / `isCompleted(id)` / `isStarted(id)` / `getRelativeProgress(id)` / `locked`, y `FTBQuestsEvents.customTask` / `customReward` / `completed` / `started` / `customFilterItem`. KubeJS Infinity Extras añade el grupo `FTBQuestsExtrasEvents` y el binding `FTBQuestsExtras`.

**Mods necesarios:** FTB Quests 2101.1.x y FTB XMod Compat 21.1.x.

**Carpeta:** `kubejs/server_scripts/`.

Los ids de los objetos son los ids hexadecimales del editor de misiones (clic derecho > Copy ID) como texto, o `'#tag'`.

---

### Eventos: `FTBQuestsExtrasEvents`

#### `rewardClaim([recompensa o '#tag'], event => ...)`

Una recompensa está a punto de reclamarse (botón, reclamar todo, auto-reclamo). `event.cancel()` la deja sin reclamar.

| Propiedad | Valor |
|---|---|
| `event.player` | El jugador. |
| `event.reward` / `event.rewardId` / `event.rewardType` | La recompensa, su id y su tipo. |
| `event.quest` / `event.chapter` | La misión y el capítulo. |
| `event.teamReward` | Si es una recompensa de equipo. |

```js
FTBQuestsExtrasEvents.rewardClaim('#nether_reward', event => {
  if (!event.player.stages.has('nether_unlocked')) {
    event.player.tell(Text.red('Enter the Nether before claiming this reward!'))
    event.cancel() // se queda sin reclamar
  }
})

FTBQuestsExtrasEvents.rewardClaim(event => {
  console.info(`${event.player.username} claims ${event.rewardType} reward ${event.rewardId} of quest ${event.quest.title.string} (chapter ${event.chapter.title.string}, team: ${event.teamReward})`)
})
```

#### `grantItem(event => ...)`

Una recompensa de ítem (o un Loot Crate Opener) está a punto de dar un ítem. `event.cancel()` lo impide.

| Propiedad | Valor |
|---|---|
| `event.player` / `event.playerId` | El jugador (puede ser nulo si es automático) y su UUID. |
| `event.level` | El mundo. |
| `event.item` | El ítem. |
| `event.opener` | El Loot Crate Opener, si lo hay. |
| `event.automated` | Si lo da un Loot Crate Opener. |

```js
FTBQuestsExtrasEvents.grantItem(event => {
  if (event.automated && event.item.id == 'minecraft:nether_star') {
    event.cancel() // nada de estrellas del Nether por Loot Crate Openers
  }
})
```

#### `openLootCrate([caja], event => ...)`

Una caja de botín está a punto de abrirse. `event.cancel()` lo impide.

| Propiedad / método | Valor |
|---|---|
| `event.player` / `event.playerId` / `event.level` | Jugador, su UUID y el mundo. |
| `event.crate` / `event.crateId` | La caja y su id. |
| `event.opener` / `event.automated` / `event.simulated` | Opener, si es automático, si es una simulación. |
| `event.setFailureMessage(texto)` | Mensaje que se muestra al cancelar. |

```js
FTBQuestsExtrasEvents.openLootCrate('boss_crate', event => {
  if (event.player && !event.player.stages.has('boss_killed')) {
    event.setFailureMessage(Text.red('This crate is sealed until you defeat the boss'))
    event.cancel()
  }
})
```

---

### Binding: `FTBQuestsExtras`

| Función | Descripción |
|---|---|
| `openBook(jugador[, id])` | Abre el libro de misiones en un capítulo o misión (sin id: la última página). |
| `claimReward(jugador, recompensa[, avisar])` | Reclama si está lista (misión hecha, sin reclamar); con `false` sin el aviso. |
| `claimAllRewards(jugador[, misiónOCapítulo])` | Reclama todas (de todo el archivo o de una misión o capítulo); devuelve cuántas. |
| `giveReward(jugador, recompensa)` | La da ya, sin mirar el estado de la misión. |
| `isRewardClaimed(jugador, recompensa)` | Si está reclamada. |
| `isRewardReadyToClaim(jugador, recompensa)` | Si se puede reclamar. |
| `resetReward(jugador, recompensa)` | La deja sin reclamar. |
| `hasUnclaimedRewards(jugador, id)` | Si quedan recompensas sin reclamar en una misión, capítulo o archivo. |
| `areDependenciesComplete(jugador, misión)` | Si las dependencias de la misión están hechas. |
| `completeForTeam(equipo, id)` / `resetForTeam(equipo, id)` | Completa / reinicia para un equipo (nombre corto, UUID del equipo o de un miembro). |
| `isCompletedForTeam(equipo, id)` | Si está completada para el equipo. |
| `getRelativeProgressForTeam(equipo, id)` | Progreso en %. |
| `lootCrate(id)` | Ítem de la caja de botín (stack vacío si no existe). |
| `getLootCrateIds()` | Ids de las cajas de botín. |
| `getChapterIds()` / `getQuestIds(capítulo)` / `getTaskIds(misión)` / `getRewardIds(misión)` | Listas de ids. |
| `findByTag(tag)` | Todos los capítulos, misiones, tareas y recompensas con ese tag. |
| `getTitle(id)` | Título del objeto. |
| `getObjectType(id)` | Tipo del objeto. |
| `exists(id)` | Si existe. |

```js
ItemEvents.rightClicked('minecraft:book', event => {
  FTBQuestsExtras.openBook(event.player, '1A2B3C4D5E6F7A8B') // un capítulo / misión
})

ItemEvents.rightClicked('minecraft:writable_book', event => {
  FTBQuestsExtras.openBook(event.player)                     // la última página
})

PlayerEvents.chat(event => {
  let player = event.player
  let msg = event.message

  if (msg == '!claimall') {
    let n = FTBQuestsExtras.claimAllRewards(player)          // todo el archivo
    player.tell(`Claimed ${n} rewards`)
    event.cancel()
  }

  if (msg == '!claimchapter') {
    FTBQuestsExtras.claimAllRewards(player, '1A2B3C4D5E6F7A8B') // un capítulo o misión
    event.cancel()
  }

  if (msg == '!quests') {
    FTBQuestsExtras.getChapterIds().forEach(chapter => {
      player.tell(`${FTBQuestsExtras.getTitle(chapter)}: ${FTBQuestsExtras.getQuestIds(chapter).length} quests`)
    })
    event.cancel()
  }
})

PlayerEvents.loggedIn(event => {
  let player = event.player
  let reward = '0F1E2D3C4B5A6978'
  let quest = '1A2B3C4D5E6F7A8B'

  // Recompensas
  FTBQuestsExtras.claimReward(player, reward)                // solo si está lista
  FTBQuestsExtras.claimReward(player, reward, false)         // sin el aviso
  FTBQuestsExtras.giveReward(player, reward)                 // ya, sin mirar la misión
  console.info(FTBQuestsExtras.isRewardClaimed(player, reward))
  console.info(FTBQuestsExtras.isRewardReadyToClaim(player, reward))
  FTBQuestsExtras.resetReward(player, reward)
  console.info(FTBQuestsExtras.hasUnclaimedRewards(player, quest))
  console.info(FTBQuestsExtras.areDependenciesComplete(player, quest))

  // Cajas de botín
  if (!player.stages.has('starter_crate')) {
    player.stages.add('starter_crate')
    let crate = FTBQuestsExtras.lootCrate('starter')         // vacío si la caja no existe
    if (!crate.empty) player.give(crate)
  }
  console.info(FTBQuestsExtras.getLootCrateIds())

  // Búsquedas
  console.info(FTBQuestsExtras.findByTag('main_story'))
  console.info(FTBQuestsExtras.getTaskIds(quest))
  console.info(FTBQuestsExtras.getRewardIds(quest))
  console.info(FTBQuestsExtras.getObjectType(quest))
  console.info(FTBQuestsExtras.exists(quest))
})

// Progreso de equipo sin jugadores conectados: nombre corto del equipo, UUID del equipo o de un miembro
ServerEvents.commandRegistry(event => {
  const Commands = event.commands
  // /reset_red_team (solo operadores)
  event.register(Commands.literal('reset_red_team')
    .requires(source => source.hasPermission(2))
    .executes(ctx => {
      FTBQuestsExtras.resetForTeam('RedTeam', '1A2B3C4D5E6F7A8B')
      FTBQuestsExtras.completeForTeam('RedTeam', '#tutorial')
      console.info(FTBQuestsExtras.isCompletedForTeam('RedTeam', '#tutorial'))
      console.info(FTBQuestsExtras.getRelativeProgressForTeam('RedTeam', '1A2B3C4D5E6F7A8B') + '%')
      return 1
    }))
})
```

---


---

<a id="ftbstuff"></a>


## FTB Stuff & Things

FTB Stuff & Things ya trae esquemas de KubeJS para `jar`, `temperature_source`, `hammer`, `crook`, `fusing_machine`, `supercooler`, `sluice` y `wooden_basin` (`event.recipes.ftbstuff.<tipo>(...)`). KubeJS Infinity Extras solo añade el que falta: el **Dripper**.

**Mods necesarios:** FTB Stuff & Things 21.1.x.

**Carpeta:** `kubejs/server_scripts/`.

---

### Dripper: `dripper`

`event.recipes.ftbstuff.dripper(salida, entrada, fluido[, probabilidad])`

- `salida`: estado de bloque que se pone cuando funciona (`'minecraft:mud'`, `'minecraft:campfire[lit=true]'`).
- `entrada`: bloque debajo del Dripper (id de bloque, estado de bloque o `'#tag'`).
- `fluido`: fluido dentro del Dripper; se gasta en cada intento.

| Método | Descripción | Por defecto |
|---|---|---|
| `.chance(0..1)` | Probabilidad de que funcione. | `1` |
| `.consumeFluidOnFail(bool)` / `.consume_fluid_on_fail(bool)` | También gasta el fluido cuando la tirada falla. | `false` |

```js
ServerEvents.recipes(event => {
  event.recipes.ftbstuff.dripper('minecraft:mud', 'minecraft:dirt', Fluid.of('minecraft:water', 50))
    .chance(0.25)               // 0..1
    .consumeFluidOnFail(true)   // gasta el fluido aunque falle la tirada
    .id('kubejs:dripper/dirt_to_mud')

  event.recipes.ftbstuff.dripper('minecraft:clay', '#minecraft:sand', Fluid.of('minecraft:water', 100), 0.1)
    .id('kubejs:dripper/sand_to_clay')

  event.recipes.ftbstuff.dripper('minecraft:crying_obsidian', 'minecraft:obsidian', Fluid.of('minecraft:lava', 250))
    .chance(0.05)
    .id('kubejs:dripper/crying_obsidian')

  // Quitar las recetas del Dripper del mod
  event.remove({ type: 'ftbstuff:dripper' })
})
```

---


---

<a id="ftbunearthed"></a>


## FTB Unearthed

FTB Unearthed ya trae el esquema de KubeJS para sus recetas (`event.recipes.ftbunearthed.unearther(...)`), así que KubeJS Infinity Extras no añade esquema. Añade el binding `FTBUnearthedExtras`: el nivel del unearther del jugador (cepillado manual) y los Worker Tokens.

**Mods necesarios:** FTB Unearthed 21.1.x.

**Carpeta:** `kubejs/server_scripts/`.

---

### Binding: `FTBUnearthedExtras`

| Función | Descripción |
|---|---|
| `getLevel(jugador)` | Nivel del unearther del jugador (1..5), el de `/ftbunearthed getlevel`. |
| `setLevel(jugador, n)` | Fija el nivel (como `/ftbunearthed setlevel`). |
| `addLevel(jugador, n)` | Suma niveles (limitado a 1..5). |
| `workerToken(profesión[, tipo[, nivel]])` | Worker Token para el Unearther: profesión, tipo de aldeano opcional (`null` para saltarlo) y nivel opcional (1..5). |
| `getWorkerProfession(token)` / `getWorkerType(token)` / `getWorkerLevel(token)` | Datos del token. |
| `getWorkerXpProgress(token)` | Progreso de experiencia en %. |
| `addWorkerXp(token, n)` | Suma experiencia; devuelve `true` si sube de nivel. |

```js
// Nivel del unearther del jugador
PlayerEvents.advancement('minecraft:story/mine_diamond', event => {
  if (FTBUnearthedExtras.getLevel(event.player) < 3) {
    FTBUnearthedExtras.setLevel(event.player, 3)
    event.player.tell(Text.gold('Your brushing skill improved to level 3!'))
  }
})

ItemEvents.rightClicked('minecraft:amethyst_shard', event => {
  FTBUnearthedExtras.addLevel(event.player, 1) // limitado a 1..5
  event.player.tell(`Unearther level: ${FTBUnearthedExtras.getLevel(event.player)}`)
})

// Worker Tokens: profesión, tipo de aldeano opcional, nivel opcional (1..5)
PlayerEvents.loggedIn(event => {
  if (!event.player.stages.has('got_worker')) {
    event.player.stages.add('got_worker')
    event.player.give(FTBUnearthedExtras.workerToken('minecraft:mason'))
    event.player.give(FTBUnearthedExtras.workerToken('minecraft:farmer', 'minecraft:savanna'))
    event.player.give(FTBUnearthedExtras.workerToken('minecraft:cleric', null, 3))
  }
})

// Leer y subir de nivel los tokens
ItemEvents.rightClicked('ftbunearthed:worker_token', event => {
  let token = event.item
  if (event.player.crouching) {
    let levelledUp = FTBUnearthedExtras.addWorkerXp(token, 100)
    event.player.tell(levelledUp ? 'The worker levelled up!' : `XP progress: ${FTBUnearthedExtras.getWorkerXpProgress(token)}%`)
    event.cancel()
  } else {
    event.player.tell(`${FTBUnearthedExtras.getWorkerProfession(token)} (${FTBUnearthedExtras.getWorkerType(token)}), level ${FTBUnearthedExtras.getWorkerLevel(token)}`)
  }
})
```

---


---

<a id="hephaestus"></a>


## Hephaestus Forge

Recetas de fundición (melting, alloying, mesa y cuenca de colado, fundición de entidades) y registro de fluidos fundidos, combustibles, moldes y bloques de la fundición (paredes, suelos, cristal, tanques, desagües, tolvas y controladores).

Para materiales de herramientas, partes y modificadores mira [Hephaestus Tools](#hephaestustools).

**Mods necesarios:** Hephaestus 1.0.x (y Athena, que Hephaestus ya pide).

| Parte | Carpeta |
|---|---|
| Registros (`HephaestusEvents.registry`, `StartupEvents.registry`) | `kubejs/startup_scripts/` |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

---

### Registros (startup_scripts)

`HephaestusEvents.registry('<categoría>', event => { ... })`

| Categoría | Qué registra |
|---|---|
| `fluids` | Fluidos fundidos como los del mod (fluido + fluido en movimiento + bloque + cubo, textura fundida teñida). |
| `fuels` | Combustibles del melter y de la fundición con un calor (en datos: una receta de melting que nombra el fluido como combustible). |
| `casts` | Moldes para la mesa de colado (y receta opcional para crear el molde). |
| `walls` | Bloques de pared, suelo y cristal de la fundición (tags `c:smeltery_wall` / `c:smeltery_floor`). |
| `tanks` | Tanques de la fundición (tanques reales de Hephaestus: 4000 mB, conservan el fluido y lo muestran). |
| `drains` | Desagües y tolvas de la fundición (block entities reales de Hephaestus). |
| `controllers` | Controladores de la fundición (controlador real de Hephaestus: estructura, fundición, aleación, interfaz). |

- Los ids sin espacio de nombres reciben `kubejs`.
- Nada sale con textura que falte: todo usa por defecto las texturas y modelos de Hephaestus.
- Cada nombre tiene una entrada `en_us` generada desde `.displayName()` o desde el id; `.lang('clave')` usa tu propia clave de traducción (`kubejs/assets/<ns>/lang/<idioma>.json`).

#### Fluidos fundidos (`fluids`)

Misma clase de tipo de fluido y propiedades que los metales fundidos de Hephaestus (se mueven como la lava, densidad 2000, viscosidad 10000, luz 10, no se puede nadar ni ahogarse). Llámalos `molten_<material>` para que Hephaestus Tools convierta el fluido en el material de herramienta `hephaestus_tools:<material>` al colar partes.

| Método | Descripción | Por defecto |
|---|---|---|
| `.color(0xRRGGBB o 'RRGGBB')` | Tinte de la textura fundida y del cubo. | `E06A1A` |
| `.temperature(K)` | Temperatura en kelvin. | `1000` |
| `.lightLevel(0-15)` | Nivel de luz. | `10` |
| `.density(n)` | Densidad. | `2000` |
| `.viscosity(n)` | Viscosidad (más alta = más lento). | `10000` |
| `.fuel(calor)` | También es combustible del melter y la fundición con ese calor (ver `fuels`). | no |
| `.texture(quieta, enMovimiento)` | Texturas propias sin teñir. | textura fundida teñida |
| `.displayName('...')` | Nombre en inglés. | el id con mayúsculas |
| `.lang('clave')` | Clave de traducción propia; el cubo se llama "<esa traducción> Bucket". | - |

También funciona cualquier opción de fluido de KubeJS (`.noBucket()`, `.noBlock()`, `.type(t => ...)`, ...).

```js
HephaestusEvents.registry('fluids', event => {
  event.create('kubejs:molten_mithril')    // fluido kubejs:molten_mithril, cubo kubejs:molten_mithril_bucket
    .color(0x7FD3E6)                       // tinte (número o 'RRGGBB')
    .temperature(1700)                     // kelvin
    .lightLevel(12)                        // 0-15
    .density(2500)
    .viscosity(9000)                       // más alto = más lento
    .fuel(1400)                            // también combustible con 1400 de calor
    .displayName('Molten Mithril')

  event.create('kubejs:molten_starmetal')
    .lang('fluid.kubejs.molten_starmetal') // clave de traducción propia
    .color('3A2A7A')

  event.create('kubejs:molten_ember')
    .texture('hephaestus:fluid/molten/blaze/still', 'hephaestus:fluid/molten/blaze/flowing') // texturas sin teñir
    .noBucket()                            // cualquier opción de fluido de KubeJS
})
```

#### Combustibles (`fuels`)

Hephaestus no tiene lista de combustibles: un fluido es combustible cuando una receta de melting lo nombra como combustible, y su calor es la temperatura más alta de esas recetas. Esto genera esa receta (por defecto el cubo del fluido se funde en 1000 mB de él), así que el fluido alimenta el melter (tanque de debajo) y la fundición (tanque de combustible) con ese calor. Los combustibles existentes solo pueden calentarse más así (la lava se queda con la más alta de sus recetas). El id es el del fluido.

| Método | Descripción | Por defecto |
|---|---|---|
| `.temperature(n)` / `.heat(n)` | Calor del combustible. | `1000` |
| `.melts(ítem o #tag)` | Lo que funde la receta generada. | el cubo del fluido |
| `.result(fluido, mB)` | Fluido que da. | 1000 mB del propio combustible |
| `.time(ticks)` | Tiempo de fundido. | `100` |

```js
HephaestusEvents.registry('fuels', event => {
  event.create('minecraft:water')          // id = el fluido
    .temperature(400)                      // alias .heat()
    .melts('minecraft:ice')                // ítem / #tag que funde la receta generada
    .result('minecraft:water', 250)        // fluido que da
    .time(60)                              // ticks

  event.create('kubejs:molten_starmetal')
    .heat(1800)                            // cubo -> 1000 mB; da 1800 de calor
})
```

#### Moldes (`casts`)

Ítems simples que sirven de molde en las recetas de colado (como `hephaestus:ingot_cast`). Textura por defecto: `hephaestus:item/blank_cast`. Funciona cualquier opción de ítem de KubeJS.

| Método | Descripción | Por defecto |
|---|---|---|
| `.madeFrom(ítem o #tag)` | Genera la receta para crear el molde (el ítem patrón se gasta). | sin receta |
| `.madeWith(fluido, mB)` | Fluido de esa receta. | 90 mB de `hephaestus:molten_copper` |
| `.coolingTime(ticks)` | Tiempo de enfriado de esa receta. | `60` |
| `.lang('clave')` | Clave de traducción propia. | - |

```js
HephaestusEvents.registry('casts', event => {
  event.create('kubejs:wire_cast')
    .madeFrom('#c:wires')                  // genera la receta de creación del molde
    .madeWith('hephaestus:molten_gold', 90)
    .coolingTime(80)
    .displayName('Wire Cast')

  event.create('kubejs:blade_cast')
    .lang('item.kubejs.blade_cast')        // clave de traducción propia
    .texture('hephaestus:item/plate_cast') // cualquier textura
})
```

#### Paredes, suelos y cristal (`walls`)

Hephaestus comprueba la estructura con tags de bloque (`c:smeltery_wall` también acepta bloques de suelo). Textura por defecto: seared bricks. Funciona cualquier opción de bloque de KubeJS.

| Método | Descripción | Por defecto |
|---|---|---|
| `.wall()` | Pared (tag `c:smeltery_wall`). | sí |
| `.floor()` | Suelo (tag `c:smeltery_floor`, también vale como pared). | - |
| `.glass()` | Transparente; textura por defecto `hephaestus:block/smeltery/seared_glass`. | - |
| `.lang('clave')` | Clave de traducción propia. | - |

```js
HephaestusEvents.registry('walls', event => {
  event.create('kubejs:scorched_bricks')
    .wall()                                // pared (por defecto)
    .texture('hephaestus:block/smeltery/seared/fancy_bricks')
    .displayName('Scorched Bricks')

  event.create('kubejs:scorched_floor')
    .floor()                               // suelo
    .texture('hephaestus:block/smeltery/seared/paver')
    .hardness(4)

  event.create('kubejs:scorched_glass')
    .glass()                               // transparente
    .lang('block.kubejs.scorched_glass')
})
```

#### Tanques (`tanks`)

Tanques reales de Hephaestus (4000 mB, conservan el fluido al romperlos, brillan y muestran el fluido). Cuentan como tanque y como pared (tags `c:smeltery_tanks` y `c:smeltery_wall`).

| Método | Descripción | Por defecto |
|---|---|---|
| `.style('ingot' \| 'fuel' \| 'ingot_gauge' \| 'fuel_gauge')` | Modelo de Hephaestus. | `'ingot'` |
| `.fuel()` | Atajo de `.style('fuel')`. | - |
| `.texture('side' \| 'top', textura)` | Cambia una textura del modelo. | las de Hephaestus |

```js
HephaestusEvents.registry('tanks', event => {
  event.create('kubejs:scorched_ingot_tank')
    .style('ingot_gauge')
    .displayName('Scorched Ingot Gauge')

  event.create('kubejs:scorched_fuel_tank')
    .fuel()                                // atajo de .style('fuel')
    .texture('side', 'hephaestus:block/smeltery/tank/casting_tank') // claves 'side', 'top'
})
```

#### Desagües y tolvas (`drains`)

Bloques reales de Hephaestus: desagüe (entrada/salida de fluidos, grifos) y tolva (entrada de ítems). El desagüe formado muestra el fluido de la fundición.

| Método | Descripción | Por defecto |
|---|---|---|
| `.drain()` | Desagüe (claves de textura `'bricks'`, `'drain'`, `'back'`). | sí |
| `.chute()` | Tolva (claves de textura `'top'`, `'side'`, `'bricks'`, `'back'`). | - |
| `.bricks(textura)` | Igual que `.texture('bricks', ...)`. | seared bricks |
| `.lang('clave')` | Clave de traducción propia. | - |

```js
HephaestusEvents.registry('drains', event => {
  event.create('kubejs:scorched_drain')
    .drain()                               // desagüe (por defecto)
    .bricks('hephaestus:block/smeltery/seared/fancy_bricks') // = .texture('bricks', ...)

  event.create('kubejs:scorched_chute')
    .chute()                               // tolva
    .texture('back', 'hephaestus:block/smeltery/seared/tile')
    .lang('block.kubejs.scorched_chute')
})
```

#### Controladores (`controllers`)

Controlador real de Hephaestus (comprobación de estructura, fundición, aleación, interfaz y renderizado). Claves de textura `'front'`, `'bricks'`, `'back'`; acepta `.bricks()`, `.lang()` y cualquier opción de bloque de KubeJS.

```js
HephaestusEvents.registry('controllers', event => {
  event.create('kubejs:scorched_controller')
    .bricks('hephaestus:block/smeltery/seared/fancy_bricks')
    .hardness(4)                           // cualquier opción de bloque de KubeJS
    .displayName('Scorched Smeltery Controller')
})
```

#### Los mismos builders en los registros normales

Tipos: fluido `hephaestus:molten`; ítem `hephaestus:cast`; bloques `hephaestus:smeltery_wall`, `hephaestus:smeltery_tank`, `hephaestus:smeltery_drain`, `hephaestus:smeltery_controller`.

```js
StartupEvents.registry('fluid', event => {
  event.create('kubejs:molten_aether', 'hephaestus:molten').color(0xE8E0A0)
})
StartupEvents.registry('item', event => {
  event.create('kubejs:ring_cast', 'hephaestus:cast').madeFrom('minecraft:gold_nugget')
})
StartupEvents.registry('block', event => {
  event.create('kubejs:dark_bricks', 'hephaestus:smeltery_wall').texture('hephaestus:block/smeltery/seared/tile')
  event.create('kubejs:dark_tank', 'hephaestus:smeltery_tank').style('fuel_gauge')
  event.create('kubejs:dark_drain', 'hephaestus:smeltery_drain')
  event.create('kubejs:dark_controller', 'hephaestus:smeltery_controller')
})
```

---

### Recetas (server_scripts)

Los fluidos son `Fluid.of('id', cantidad)`. Un lingote son 90 mB, una pepita 10 y un bloque 810. Quitar recetas funciona como siempre:

```js
event.remove('hephaestus:smeltery/alloying/brass')
```

#### Melting (melter y fundición): `melting`

`event.recipes.hephaestus.melting(fluidoResultado, ingrediente[, temperatura, tiempo])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.fuel(fluido)` | Combustible que se gasta. | `Fluid.of('minecraft:lava', 50)` |
| `.temperature(n)` / `.temp(n)` | Calor necesario (también el calor que da ese combustible). | `800` |
| `.time(ticks)` | Tiempo de fundido. | `100` |
| `.damageable(bool)` | Las herramientas y armaduras dan menos fluido cuanto más dañadas están. | `false` |

```js
event.recipes.hephaestus.melting(Fluid.of('hephaestus:molten_iron', 90), '#c:ingots/iron')
event.recipes.hephaestus.melting(Fluid.of('hephaestus:molten_gold', 810), '#c:storage_blocks/gold', 1060, 200)
event.recipes.hephaestus.melting(Fluid.of('hephaestus:molten_copper', 270), 'minecraft:copper_door')
  .fuel(Fluid.of('hephaestus:molten_blaze', 25))   // el blaze fundido pasa a ser combustible con 1200 de calor
  .temperature(1200)
  .time(150)
event.recipes.hephaestus.melting(Fluid.of('hephaestus:molten_iron', 360), 'minecraft:iron_chestplate')
  .damageable(true)
event.recipes.hephaestus.melting(Fluid.of('hephaestus:molten_iron', 10), '#c:nuggets/iron').temp(700) // igual que .temperature()
```

#### Alloying (fundición): `alloying`

`event.recipes.hephaestus.alloying(fluidoSalida, [fluidosEntrada][, temperatura])` con `.temperature(n)` / `.temp(n)` (por defecto `800`).

```js
event.recipes.hephaestus.alloying(Fluid.of('hephaestus:molten_bronze', 360),
  [Fluid.of('hephaestus:molten_copper', 270), Fluid.of('hephaestus:molten_tin', 90)], 700)
event.recipes.hephaestus.alloying(Fluid.of('hephaestus:molten_electrum', 180),
  [Fluid.of('hephaestus:molten_gold', 90), Fluid.of('hephaestus:molten_silver', 90)])
  .temperature(1000)
```

#### Mesa de colado: `casting_table`

`event.recipes.hephaestus.casting_table(resultado, fluido[, molde, tiempoDeEnfriado])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.cast(ingrediente)` | Ítem que tiene que estar en la mesa (no se gasta por defecto). | sin molde |
| `.castConsumed(bool)` / `.consumeCast(bool)` | El molde se gasta (así se hacen los propios moldes). | `false` |
| `.coolingTime(ticks)` / `.time(ticks)` | Tiempo de enfriado. | `60` |

```js
event.recipes.hephaestus.casting_table('minecraft:iron_ingot', Fluid.of('hephaestus:molten_iron', 90), 'hephaestus:ingot_cast', 100)
event.recipes.hephaestus.casting_table('2x minecraft:gold_nugget', Fluid.of('hephaestus:molten_gold', 20), 'hephaestus:nugget_cast')
  .coolingTime(33)
event.recipes.hephaestus.casting_table('hephaestus:gear_cast', Fluid.of('hephaestus:molten_copper', 90))
  .cast('#c:gears')
  .castConsumed(true)
event.recipes.hephaestus.casting_table('minecraft:magma_cream', Fluid.of('hephaestus:molten_blaze', 45))  // sin molde
event.recipes.hephaestus.casting_table('hephaestus:plate_cast', Fluid.of('hephaestus:molten_copper', 90))
  .cast('#c:plates')
  .consumeCast(true)                     // igual que .castConsumed()
  .time(80)                              // igual que .coolingTime()
```

#### Cuenca de colado: `casting_basin`

`event.recipes.hephaestus.casting_basin(resultado, fluido[, tiempo])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.cast(ingrediente)` | Bloque que tiene que estar en la cuenca (opcional). | sin molde |
| `.castConsumed(bool)` / `.consumeCast(bool)` | El molde se gasta. | `false` |
| `.time(ticks)` / `.coolingTime(ticks)` | Tiempo. | `200` |

```js
event.recipes.hephaestus.casting_basin('minecraft:iron_block', Fluid.of('hephaestus:molten_iron', 810), 200)
event.recipes.hephaestus.casting_basin('minecraft:gilded_blackstone', Fluid.of('hephaestus:molten_gold', 90))
  .cast('minecraft:blackstone')
  .castConsumed(true)                    // el bloque de piedra negra se gasta
  .time(120)
```

#### Fundición de entidades: `entity_melting`

`event.recipes.hephaestus.entity_melting(fluidoResultado, entidad[, dañoPorGolpe])`: mobs dentro de una fundición en marcha.

| Método | Descripción | Por defecto |
|---|---|---|
| `.damage(n)` | Daño por golpe. | `2` |

```js
event.recipes.hephaestus.entity_melting(Fluid.of('hephaestus:molten_blaze', 90), 'minecraft:blaze')
event.recipes.hephaestus.entity_melting(Fluid.of('hephaestus:molten_iron', 36), 'minecraft:iron_golem', 4)
event.recipes.hephaestus.entity_melting(Fluid.of('minecraft:lava', 45), 'minecraft:magma_cube')
  .damage(3)
```

#### Recetas para el contenido registrado

```js
event.recipes.hephaestus.melting(Fluid.of('kubejs:molten_mithril', 90), '#c:ingots/mithril', 1200)
  .fuel(Fluid.of('hephaestus:molten_blaze', 50))
event.recipes.hephaestus.casting_table('kubejs:mithril_ingot', Fluid.of('kubejs:molten_mithril', 90), 'hephaestus:ingot_cast')
event.recipes.hephaestus.casting_basin('kubejs:mithril_block', Fluid.of('kubejs:molten_mithril', 810))
event.recipes.hephaestus.casting_table('minecraft:chain', Fluid.of('hephaestus:molten_iron', 100), 'kubejs:wire_cast')
// Moldes: un molde en blanco + la forma
event.shapeless('kubejs:blade_cast', ['hephaestus:blank_cast', 'minecraft:iron_sword'])
// Fundición propia con ladrillos del Nether
event.shaped('4x kubejs:scorched_bricks', ['NN', 'NN'], { N: 'minecraft:nether_bricks' })
event.shaped('kubejs:scorched_controller', ['NNN', 'NMN', 'NNN'], { N: 'kubejs:scorched_bricks', M: 'minecraft:magma_block' })
```

---


---

<a id="hephaestustools"></a>


## Hephaestus Tools

Registro de materiales de herramientas, tiers de minado, rasgos (traits), rasgos por tipo de herramienta y modificadores (mejoras) de Hephaestus Tools.

**Mods necesarios:** Hephaestus Tools 1.0.x (y Player Animation Library en el cliente). [Hephaestus Forge](#hephaestus) es opcional: hace falta para las recetas de colado y fundido de partes de los materiales.

| Parte | Carpeta |
|---|---|
| Registros (`HephaestusToolsEvents.registry`) | `kubejs/startup_scripts/` |
| Recetas de partes (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

`HephaestusToolsEvents.registry('<categoría>', event => { ... })`

| Categoría | Qué registra |
|---|---|
| `materials` | Materiales: ítem, color, estadísticas por ranura de parte, rasgos, animación, fluido fundido (datos). |
| `tiers` | Tiers de minado (datos). |
| `traits` | Rasgos hechos de efectos (datos). |
| `tool_traits` | Rasgos que tiene toda herramienta de un tipo (datos). |
| `modifiers` | Modificadores (mejoras) de la Arsenal Table / Workbench con estadísticas por nivel. |

- Los ids sin espacio de nombres reciben `hephaestus_tools`: el mod busca ahí los ids sueltos, y una parte colada con el fluido `<ns>:molten_<x>` es del material `hephaestus_tools:<x>`.
- Crear un id que ya existe (`'iron'`, `'magnetic'`, ...) lo reemplaza.
- Cada nombre tiene una entrada `en_us` generada desde `.name()` o desde el id; `.lang('clave')` copia tu propia clave de traducción (`kubejs/assets/<ns>/lang/<idioma>.json`) a la clave que usa el mod.
- Las partes y herramientas se tiñen con el color del material: los materiales nuevos no necesitan texturas.
- Las herramientas y los tipos de parte están fijos en el mod (diseño de las mesas), así que no se pueden añadir.

---

### Tiers de minado (`tiers`)

Bloques que la herramienta no puede minar (tag de bloque) + nivel de minado (gana el tier más alto).

| Método | Descripción | Por defecto |
|---|---|---|
| `.miningLevel(n)` | Madera/oro 0, piedra 1, hierro 2, diamante 3, netherita 4, adamantita 5, auricalco 6. | - |
| `.incorrectFor('#tag')` | Tag de bloques que no puede minar. | el tag vanilla o del mod de ese nivel |
| `.name('...')` | Nombre en `en_us` (clave `tooltip.hephaestus_tools.tier.<id>`). | el id con mayúsculas |
| `.lang('clave')` | Clave de traducción propia. | - |

```js
HephaestusToolsEvents.registry('tiers', event => {
  event.create('hephaestus_tools:mithril')
    .miningLevel(4)
    .incorrectFor('#minecraft:incorrect_for_netherite_tool')
    .name('Mithril')

  event.create('hephaestus_tools:starmetal')
    .miningLevel(5)                                     // tag por defecto: hephaestus_tools:incorrect_for_adamantite_tool
    .lang('tier.kubejs.starmetal')                      // clave de traducción propia
})
```

---

### Rasgos (`traits`)

Un rasgo es una lista de efectos. Las cantidades admiten un número o un valor por nivel (`[1, 2, 3]`).

#### Métodos del rasgo

| Método | Descripción | Por defecto |
|---|---|---|
| `.maxLevel(n)` | Nivel máximo (los niveles de varias partes se suman). | `1` |
| `.name('...')` | Nombre en `en_us` (clave `trait.<ns>.<id>`). | el id con mayúsculas |
| `.lang('clave')` | Clave de traducción propia del nombre. | - |
| `.description('...')` | Descripción en `en_us` que sale con Mayús (clave `...<id>.desc`). | - |
| `.descriptionLang('clave')` | Clave de traducción propia de la descripción. | - |
| `.statAdd(estadística, cantidad)` | Suma a una estadística: `durability`, `mining_speed`, `attack_damage`, `attack_speed`. | - |
| `.statMultiply(estadística, cantidad)` | Multiplica una estadística (`0.1` = +10 %). | - |
| `.breakSpeed(cantidad[, e => ...])` | Velocidad de minado extra. | - |
| `.bonusDamage(cantidad[, e => ...])` | Daño extra. | - |
| `.repairOverTime(intervalo[, cantidad[, roto]])` | Repara durabilidad cada `intervalo` ticks (con `roto = true` también estando rota). | cantidad `1` |
| `.pullItems(intervalo, radio, fuerza[, e => ...])` | Imán de ítems (por defecto solo en la mano). | en la mano |
| `.behead(probabilidad[, entidad, cabeza, ...])` | Cabezas de mobs vanilla (y de jugadores) con esa probabilidad; después, parejas entidad / cabeza. | - |
| `.indestructible()` | Nunca pierde durabilidad. | - |
| `.effect(tipo, e => ...)` | Cualquier tipo de efecto con sus campos (también ids completos de efectos de otros mods). | - |

También existe `.effectJson(...)`, que recibe el JSON del efecto en bruto; usa mejor `.effect()` con métodos encadenados.

#### Opciones de un efecto (`e => e...`)

| Método | Descripción |
|---|---|
| `.amount(n)` | Cantidad (número o lista por nivel). |
| `.multiply()` | Multiplicador en vez de valor fijo. |
| `.add()` / `.operation('add')` | Valor fijo (o la operación por nombre). |
| `.scale(tipo[, por debajo de])` | Escala: `depth` (por debajo de Y), `cold` (por debajo de una temperatura), `wear`, `durability_left`, `target_armor`. |
| `.max(n)` | Tope de la cantidad escalada. |
| `.condition(tipo[, valor])` | Condición: `equipped` (ranura), `target_in_tag` (tag de entidad), `target_wet`. |
| `.conditionField(clave, valor)` | Añade campos a la condición. |
| `.noCondition()` | Sin condición (por ejemplo `pullItems` en cualquier parte del inventario). |
| `.set(clave, valor)` | Pone un campo cualquiera del efecto. |

También existe `.conditionJson(...)` con el JSON de la condición en bruto.

```js
HephaestusToolsEvents.registry('traits', event => {
  event.create('hephaestus_tools:arcane')
    .maxLevel(3)                                        // los niveles de varias partes se suman
    .name('Arcane')
    .description('Faster in the deep, stronger against the undead.') // descripción con Mayús
    .statAdd('attack_speed', 0.2)
    .statMultiply('durability', [0.1, 0.2, 0.3])        // +10% / +20% / +30% por nivel
    .breakSpeed(0.005, e => e                           // velocidad de minado extra
      .multiply()                                       // multiplicador en vez de valor fijo
      .scale('depth', 0)                                // escala con la profundidad por debajo de Y 0
      .max(0.6))                                        // tope de la cantidad escalada
    .bonusDamage(2.0, e => e
      .condition('target_in_tag', 'minecraft:undead'))  // solo contra no muertos

  event.create('hephaestus_tools:siphoning')
    .lang('trait.kubejs.siphoning')                     // claves de traducción propias
    .descriptionLang('trait.kubejs.siphoning.desc')
    .repairOverTime(60)                                 // 1 de durabilidad cada 60 ticks
    .repairOverTime(200, 2, true)                       // 2 cada 200 ticks, también rota
    .pullItems(10, 4.0, 0.1)                            // imán: intervalo, radio, fuerza (en la mano)
    .pullItems(20, 8.0, 0.05, e => e.noCondition())     // ... o en cualquier parte del inventario

  event.create('hephaestus_tools:headhunter')
    .behead(0.1)                                        // cabezas vanilla (y de jugadores) con 10 %
    .behead([0.2, 0.4], 'minecraft:wither_skeleton', 'minecraft:wither_skeleton_skull') // probabilidad por nivel y parejas entidad / cabeza
    .bonusDamage(1.5)                                   // daño extra fijo
    .bonusDamage(0.1, e => e.scale('target_armor').max(3)) // como pierce
    .breakSpeed(3, e => e.scale('cold', 0.75))          // como temperate

  event.create('hephaestus_tools:eternal')
    .indestructible()                                   // nunca pierde durabilidad
    .effect('stat_add', e => e.set('stat', 'mining_speed').amount(2)) // cualquier tipo de efecto con sus campos
    .effect('hephaestus_tools:break_speed', e => e      // también ids completos
      .amount(1.0)
      .condition('hephaestus_tools:target_wet'))

  event.create('hephaestus_tools:offhand_bonus')
    .bonusDamage(1.0, e => e
      .add()                                            // valor fijo (por defecto)
      .condition('equipped')
      .conditionField('slot', 'offhand'))               // campo extra de la condición
    .breakSpeed(0.5, e => e.operation('add'))           // operación por nombre

  // Reemplazar un rasgo del mod
  event.create('hephaestus_tools:dense')
    .statMultiply('durability', 0.6)
})
```

---

### Materiales (`materials`)

El id tiene que ser `hephaestus_tools:<x>` para que el fluido `<ns>:molten_<x>` cuele sus partes.

#### Métodos del material

| Método | Descripción | Por defecto |
|---|---|---|
| `.ingredient(ítem o #tag)` | Lo que hace partes en la Arsenal Table. | - |
| `.color(0xRRGGBB o 'RRGGBB')` | Tinte de partes y herramientas. | - |
| `.name('...')` | Nombre en `en_us` (clave `material.<ns>.<id>`). | el id con mayúsculas |
| `.lang('clave')` | Clave de traducción propia. | - |
| `.head(h => ...)` | Estadísticas de la cabeza. | - |
| `.handle(h => ...)` | Estadísticas del mango. | - |
| `.binding(b => ...)` | Estadísticas de la unión. | - |
| `.stats(durabilidad, velocidad, daño, tier)` | Atajo para la cabeza. | - |
| `.animation('sweep' \| 'pulse', color[, duración, pausa])` | Animación del brillo (ticks). | - |
| `.animationShape(ancho, fuerza)` | Ancho del barrido (0.5-64) y fuerza (0-1). | - |
| `.fluid(id)` | Genera las 12 recetas de colado de partes y las de fundido de partes (Hephaestus Forge). | sin recetas |
| `.temperature(n)` | Temperatura del fundido de partes. | `900` |
| `.fuel(fluido)` | Combustible que muestran esas recetas. | lava (<= 1000) / blaze fundido |
| `.noPartCasting()` | Solo las recetas de fundido, sin colado de partes. | con colado |

#### Estadísticas por ranura (`h => h...`)

Todas las ranuras aceptan todas las estadísticas.

| Método | Descripción |
|---|---|
| `.durability(n)` | Durabilidad. |
| `.miningSpeed(n)` | Velocidad de minado. |
| `.attackDamage(n)` | Daño de ataque. |
| `.attackSpeed(n)` | Velocidad de ataque. |
| `.tier(id o 0-7)` | Tier de minado (de script o del mod, o su posición 0-7). |
| `.enchantability(n)` | Encantabilidad. |
| `.durabilityMult(n)` | Multiplicador de durabilidad (mango). |
| `.speedMult(n)` | Multiplicador de velocidad de minado. |
| `.damageMult(n)` | Multiplicador de daño. |
| `.attackSpeedMult(n)` | Multiplicador de velocidad de ataque. |
| `.trait(id[, nivel])` | Rasgo (nivel 1 por defecto); repetible. |
| `.noTraits()` | Sin rasgos (si no, la unión hereda los de la cabeza). |
| `.headShare(n)` | Parte de las estadísticas de la cabeza que se lleva (mango: `0.15` por defecto). |

```js
HephaestusToolsEvents.registry('materials', event => {
  event.create('hephaestus_tools:mithril')
    .ingredient('#c:ingots/mithril')                    // ítem o #tag que hace partes
    .color(0x7FD3E6)                                    // tinte (número o 'RRGGBB')
    .name('Mithril')
    .head(h => h                                        // estadísticas de la cabeza
      .durability(900)
      .miningSpeed(9.0)
      .attackDamage(3.5)
      .attackSpeed(1.1)
      .tier('mithril')                                  // id de tier o posición 0-7
      .enchantability(18)
      .trait('arcane'))                                 // un rasgo (nivel 1)
    .handle(h => h                                      // mango: multiplicadores
      .durabilityMult(0.15)
      .speedMult(0.05)
      .damageMult(0.05)
      .attackSpeedMult(0.1)
      .trait('arcane', 2)                               // rasgo con nivel
      .headShare(0.2))                                  // parte de las estadísticas de la cabeza
    .binding(b => b
      .durability(120)
      .noTraits())                                      // sin rasgos (si no, hereda los de la cabeza)
    .animation('sweep', 0xFFFFFF, 30, 40)               // 'sweep' o 'pulse', color, duración, pausa (ticks)
    .animationShape(4.0, 0.8)                           // ancho del barrido y fuerza
    .fluid('kubejs:molten_mithril')                     // genera las recetas de colado y fundido de partes
    .temperature(1200)                                  // temperatura del fundido de partes
    .fuel('hephaestus:molten_blaze')                    // combustible de esas recetas

  event.create('hephaestus_tools:starmetal')
    .ingredient('minecraft:nether_star')
    .color('3A2A7A')
    .lang('material.kubejs.starmetal')                  // clave de traducción propia
    .stats(2000, 12.0, 5.0, 'starmetal')                // atajo: durabilidad, velocidad, daño, tier de la cabeza
    .animation('pulse', 0xFF66FF)
    .fluid('kubejs:molten_starmetal')
    .noPartCasting()                                    // solo las recetas de fundido

  // Reemplazar un material del mod
  event.create('hephaestus_tools:iron')
    .ingredient('minecraft:iron_ingot')
    .color(14211288)
    .head(h => h.durability(300).miningSpeed(6.5).attackDamage(2).tier('iron').enchantability(14).trait('magnetic'))
    .handle(h => h.durabilityMult(0.1))
    .binding(b => b.durability(80))
})
```

---

### Rasgos por tipo de herramienta (`tool_traits`)

El id es el ítem de la herramienta.

| Método | Descripción | Por defecto |
|---|---|---|
| `.trait(id[, nivel])` | Añade un rasgo. | nivel `1` |
| `.replace()` | Reemplaza la lista del mod en vez de añadir. | añade |

```js
HephaestusToolsEvents.registry('tool_traits', event => {
  event.create('hephaestus_tools:sword')
    .trait('hephaestus_tools:headhunter')              // nivel 1
    .trait('hephaestus_tools:arcane', 2)

  event.create('hephaestus_tools:cleaver')
    .replace()                                          // reemplaza la lista del mod (quita el decapitado)
    .trait('hephaestus_tools:headhunter', 1)
})
```

---

### Modificadores (`modifiers`)

Mejoras que se aplican en la Arsenal Table / Workbench. El coste se duplica en cada nivel. Las estadísticas son por nivel.

| Método | Descripción | Por defecto |
|---|---|---|
| `.roles('mining', 'combat', 'harvest')` | Tipos de herramienta que lo aceptan. | todos |
| `.maxLevel(n)` | Nivel máximo (10 o más añade los costes extra del mod por encima del nivel 5). | `5` |
| `.cost(ítem, costeBase)` | Ítem y coste base. | 4 diamantes |
| `.icon(textura)` | Icono en la mesa. | - |
| `.durability(n)` / `.durabilityMultiplier(n)` | Durabilidad fija / multiplicador. | - |
| `.miningSpeed(n)` / `.miningSpeedMultiplier(n)` | Velocidad de minado fija / multiplicador. | - |
| `.attackDamage(n)` / `.attackDamageMultiplier(n)` | Daño fijo / multiplicador. | - |
| `.attackSpeed(n)` / `.attackSpeedMultiplier(n)` | Velocidad de ataque fija / multiplicador. | - |
| `.enchantability(n)` | Encantabilidad. | - |
| `.fortune(n)` | Fortuna. | - |
| `.looting(n)` | Botín. | - |
| `.harvestTier(id)` | Sube el tier de minado. | - |
| `.indestructible()` | Indestructible (descripción generada: "Indestructible."). | - |
| `.name('...')` | Nombre en `en_us`. | el id con mayúsculas |
| `.lang('clave')` | Clave de traducción propia del nombre. | - |
| `.description('...')` | Descripción en `en_us`. | generada desde las estadísticas |
| `.descriptionLang('clave')` | Clave de traducción propia de la descripción. | - |

```js
HephaestusToolsEvents.registry('modifiers', event => {
  event.create('hephaestus_tools:mithril_coating')
    .roles('mining', 'combat')
    .maxLevel(3)
    .cost('kubejs:mithril_ingot', 2)                    // ítem, coste base
    .icon('hephaestus_tools:textures/gui/arsenal_table/recipe_icons/upgrades/reach.png')
    .durability(150)                                    // por nivel
    .durabilityMultiplier(0.05)
    .miningSpeed(1.5)
    .miningSpeedMultiplier(0.05)
    .attackDamage(0.5)
    .attackDamageMultiplier(0.05)
    .attackSpeed(0.1)
    .attackSpeedMultiplier(0.02)
    .enchantability(2)
    .harvestTier('mithril')                             // sube el tier de minado
    .name('Mithril Coating')
    .description('Mithril-plated: tougher, faster and sharper.')

  event.create('hephaestus_tools:lucky')
    .roles('mining', 'harvest')
    .fortune(1)
    .looting(1)
    .lang('modifier.kubejs.lucky')                      // claves de traducción propias
    .descriptionLang('modifier.kubejs.lucky.desc')

  event.create('hephaestus_tools:everlasting')
    .maxLevel(1)
    .cost('minecraft:nether_star', 1)
    .indestructible()                                   // descripción generada: "Indestructible."
})
```

---

### Recetas de partes (server_scripts)

Las partes son ítems con el componente `hephaestus_tools:part_material`. Una receta que hace una parte de un material:

```js
ServerEvents.recipes(event => {
  event.stonecutting('hephaestus_tools:tool_handle[hephaestus_tools:part_material="hephaestus_tools:mithril"]', 'kubejs:mithril_ingot')
})
```

---


---

<a id="hostilenetworks"></a>


## Hostile Neural Networks

Registro de predicciones generalizadas, data models de entidades y de bloques y tiers de modelo, y helpers para crear los ítems por modelo (predicciones y data models) en recetas. HNN no tiene tipos de receta propios: sus recetas de crafteo son vanilla.

**Mods necesarios:** Hostile Neural Networks 1.21.1-6.6.x (y Placebo, que HNN ya pide).

| Parte | Carpeta |
|---|---|
| Registros (`HostileNetworksEvents.registry`, `StartupEvents.registry`) | `kubejs/startup_scripts/` |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

### Traducciones

Nada de esto muestra nunca una clave en bruto. Cada nombre que pones con `.name()` / `.displayName()` / `.trivia()` se convierte en una entrada `en_us` generada. Para traducirlo (o usar tu propia clave desde el principio), pon la clave en `kubejs/assets/<ns>/lang/<idioma>.json` y usa `.lang('tu.clave')` (`.triviaLang('tu.clave')` para el trivia). Tus archivos de idioma siempre ganan a las entradas generadas.

| Qué | Clave |
|---|---|
| Nombres de modelo | `<ns>.hostilenetworks.model.<ruta>` (por ejemplo `kubejs.hostilenetworks.model.warden`) |
| Trivia | `<ns>.hostilenetworks.trivia.<ruta>` |
| Nombres de tier | `hostilenetworks.tier.<nombre>` (fijo en HNN) |
| Predicciones | `item.<ns>.<ruta>` (como cualquier ítem de KubeJS) |

---

### Predicciones generalizadas (`predictions`)

Ítems simples como `hostilenetworks:overworld_prediction` / `nether_prediction` / `end_prediction`. Son lo que produce el `.baseDrop()` de un data model en cada simulación. Sin `.texture()` usan la textura gris de predicción de HNN teñida con `.color()`. Funciona cualquier método normal de ítem de KubeJS.

| Método | Descripción | Por defecto |
|---|---|---|
| `.color(0xRRGGBB)` | Tinte de la textura de predicción de HNN. | - |
| `.displayName('...')` | Nombre en `en_us`. | el id con mayúsculas |
| `.lang('clave')` | Clave de traducción propia. | - |
| `.texture('...')` | Textura propia (sin tinte salvo que uses `.color()`). | textura de HNN |

```js
HostileNetworksEvents.registry('predictions', event => {
  event.create('kubejs:sculk_prediction')       // los nombres sin espacio de nombres reciben "kubejs"
    .color(0x0F4C5C)                           // tinte de la textura de predicción
    .displayName('Generalized Sculk Prediction')

  event.create('kubejs:ocean_prediction')
    .color(0x2E8BC0)
    .lang('item.kubejs.ocean_prediction.custom') // clave propia
    .rarity('uncommon')                        // cualquier método normal de ítem de KubeJS

  event.create('kubejs:void_prediction').texture('kubejs:item/void_prediction') // textura propia
})

// El mismo tipo en el registro normal de ítems
StartupEvents.registry('item', event => {
  event.create('kubejs:ancient_prediction', 'hostilenetworks:prediction')
    .color(0xC9A15A)
    .displayName('Generalized Ancient Prediction')
})
```

---

### Data models (`data_models` y `block_data_models`)

Se escriben en el data pack de KubeJS (`data/<ns>/data_models/<ruta>.json`), así que se recargan con `/reload`, se sincronizan con los clientes y se ven en JEI (simulation chamber / loot fabricator) como los de HNN. Usar el id de un modelo de HNN lo reemplaza; `event.remove(id)` lo desactiva (los nombres sueltos usan el espacio de nombres `hostilenetworks`).

#### Métodos comunes

| Método | Descripción | Por defecto |
|---|---|---|
| `.name('...')` | Nombre mostrado (entrada `en_us` generada). | el nombre de la entidad / bloque |
| `.lang('clave')` / `.nameKey('clave')` | Clave de traducción propia del nombre. | - |
| `.color(c)` / `.nameColor(c)` | Color del nombre: `0xRRGGBB`, `'#RRGGBB'`, `'RRGGBB'` o un nombre como `'dark_aqua'`. | blanco |
| `.simCost(fe)` | FE/t en la simulation chamber. | `256` |
| `.input(ítem o '#tag')` | Ítem gastado por simulación. | `hostilenetworks:prediction_matrix` |
| `.baseDrop(ítem[, cantidad])` | Lo que siempre se produce. | `hostilenetworks:overworld_prediction` |
| `.trivia('...')` | Trivia del Deep Learner (entrada `en_us` generada). | - |
| `.triviaLang('clave')` / `.triviaKey('clave')` | Clave de traducción propia del trivia. | - |
| `.fabDrop(ítem[, cantidad])` | Salida del loot fabricator (también `'Nx ítem'`). | - |
| `.fabDrops(...)` | Varias salidas a la vez. | - |
| `.optionalFabDrop(ítem[, cantidad])` | Salida que se salta si falta el mod. | - |
| `.requiredData(tier, n)` | Datos necesarios por tier (respeta el orden de los tiers). | los del tier |
| `.dataGained(tier, n)` | Datos por muerte por tier. | los del tier |
| `.displayScale(n)` | Escala en las interfaces (0-5). | `1` (bloques `3`) |
| `.displayOffset(x, y, z)` | Desplazamiento (cada uno -5..5). | `0, 0, 0` |
| `.displayNbt('{...}')` | NBT de la entidad mostrada (SNBT). | - |
| `.attunementFlag(flag, bool)` | Predicado de entidad `flags.<flag>`. Dos modelos para una entidad necesitan attunements en LOS DOS. | - |
| `.attunementField(clave, valor)` | Otros campos del predicado. | - |
| `.attunable(bool)` | Si se puede sintonizar. | `true` en cuanto hay attunement |

También existe `.attunement(...)`, que recibe el predicado entero como objeto; usa mejor `.attunementFlag()` / `.attunementField()`.

#### Modelos de entidad (`data_models`)

| Método | Descripción |
|---|---|
| `.entity(id)` | Obligatorio: el tipo de entidad que entrena el modelo. |
| `.variants(...)` / `.variant(id)` | Más tipos de entidad para el mismo modelo. |

```js
HostileNetworksEvents.registry('data_models', event => {
  event.create('kubejs:warden')
    .entity('minecraft:warden')                // obligatorio
    .variants('minecraft:elder_guardian')      // más entidades para el mismo modelo
    .name('Deep Dark Horror')
    .color('#0F4C5C')
    .simCost(1024)                             // FE/t en la simulation chamber
    .input('hostilenetworks:prediction_matrix')// ítem o '#tag' por simulación
    .baseDrop('kubejs:sculk_prediction')       // siempre se produce
    .trivia('It can smell you. It can hear you. It is coming.')
    .fabDrop('minecraft:echo_shard', 4)        // salidas del loot fabricator
    .fabDrop('8x minecraft:sculk')             // atajo 'Nx ítem'
    .optionalFabDrop('deeperdarker:soul_crystal', 2) // se salta si falta el mod
    .requiredData('basic', 10)                 // datos necesarios por tier
    .requiredData('advanced', 60)
    .dataGained('basic', 2)                    // datos por muerte por tier
    .displayScale(0.6)
    .displayOffset(0, -0.2, 0)

  event.create('kubejs:guardian')
    .entity('minecraft:guardian')
    .lang('kubejs.model.guardian')             // clave propia del nombre
    .triviaLang('kubejs.trivia.guardian')      // clave propia del trivia
    .color('aqua')
    .baseDrop('kubejs:ocean_prediction', 2)    // con cantidad
    .fabDrops('minecraft:prismarine_shard', 'minecraft:prismarine_crystals', 'minecraft:cod')

  event.create('kubejs:baby_zombie')
    .entity('minecraft:zombie')
    .color('dark_green')
    .fabDrops('minecraft:rotten_flesh', 'minecraft:carrot', 'minecraft:potato')
    .triviaLang('hostilenetworks.trivia.zombie') // reutiliza una clave existente
    .displayNbt('{IsBaby:1b}')                 // NBT de la entidad mostrada
    .attunementFlag('is_baby', true)           // predicado flags.is_baby
    .attunable(true)

  // Reemplazar un modelo de HNN usando su id
  event.create('hostilenetworks:zombie')
    .entity('minecraft:zombie')
    .variants('minecraft:husk', 'minecraft:drowned', 'minecraft:zombie_villager')
    .color('#3B6B2E')
    .simCost(64)
    .fabDrop('16x minecraft:rotten_flesh')
    .attunementFlag('is_baby', false)

  event.create('kubejs:charged_creeper')
    .entity('minecraft:creeper')
    .variant('minecraft:creeper')              // una variante por llamada
    .nameKey('kubejs.model.charged_creeper')   // igual que .lang()
    .triviaKey('kubejs.trivia.charged_creeper')// igual que .triviaLang()
    .nameColor('#55FFFF')                      // igual que .color()
    .attunementField('nbt', '{powered:1b}')    // otro campo del predicado

  // Desactivar un modelo de HNN
  event.remove('hostilenetworks:bat')
})
```

#### Modelos de bloque (`block_data_models`)

Se entrenan minando. Siguen la opción "block data models" de la config de HNN salvo con `.ignoreConfig()`.

| Método | Descripción |
|---|---|
| `.block(id[, ítemMostrado])` | Obligatorio; con el segundo argumento se muestra otro ítem. |
| `.variant(id[, ítemMostrado])` / `.variants(...)` | Más bloques. |
| `.requiresNoSilkTouch()` | Solo cuenta minar sin Toque de seda. |
| `.upgradeCondition(tipo)` | Cualquier tipo de condición de botín para que cuente. |
| `.upgradeConditionField(clave, valor)` | Campos de esa condición. |
| `.attunementBlocks(...)` | Predicado de bloque (`.attunementField('nbt', snbt)` para el resto). |
| `.ignoreConfig()` | Se carga aunque los block data models estén desactivados. |

```js
HostileNetworksEvents.registry('block_data_models', event => {
  event.create('kubejs:ancient_debris')
    .block('minecraft:ancient_debris')         // obligatorio
    .variant('minecraft:netherite_block', 'minecraft:netherite_ingot') // más bloques (ítem mostrado opcional)
    .variants('minecraft:crying_obsidian')
    .name('Ancient Debris')
    .color('#5C3A2E')
    .simCost(2560)
    .baseDrop('kubejs:ancient_prediction')
    .fabDrop('minecraft:netherite_scrap', 2)
    .requiresNoSilkTouch()                     // solo sin Toque de seda
    .upgradeCondition('minecraft:random_chance') // cualquier tipo de condición de botín
    .upgradeConditionField('chance', 0.5)      // ... y sus campos
    .displayScale(3)
    .ignoreConfig()                            // se carga aunque estén desactivados

  event.create('kubejs:mossy_stone')
    .block('minecraft:mossy_cobblestone', 'minecraft:moss_block') // muestra otro ítem
    .attunementBlocks('minecraft:mossy_cobblestone') // predicado de bloque
    .trivia('Moss grows on the stones nobody looks at.')

  event.remove('hostilenetworks:blocks/coal_ore')
})
```

---

### Tiers de modelo (`model_tiers`)

`data/hostilenetworks/model_tiers/<nombre>.json`. HNN ordena los tiers por datos necesarios: el de 0 es el primero (faulty) y el más alto es el tier máximo (self_aware). Los del mod: faulty 0, basic 6, advanced 54, superior 354, self_aware 1254. Los nombres de tier siempre viven en el espacio de nombres `hostilenetworks`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.requiredData(n)` | Datos para llegar al tier (su lugar en el orden). | `0` |
| `.dataGained(n)` | Datos por muerte en este tier. | `1` |
| `.color(c)` | Color del tier. | `'white'` |
| `.accuracy(n)` | Predicciones por simulación (0-64). | `0.5` |
| `.canSim(bool)` | Si puede simular. | `true` |
| `.displayName('...')` | Nombre en `en_us`. | el nombre con mayúsculas |
| `.lang('clave')` | Copia el texto `en_us` de tu clave (HNN lee `hostilenetworks.tier.<nombre>`). | - |
| `event.remove(nombre)` | Desactiva un tier. | - |

`self_aware` (el tier máximo del mod) gana 0 datos por muerte, así que los tiers por encima solo se alcanzan si le das datos.

```js
HostileNetworksEvents.registry('model_tiers', event => {
  event.create('transcendent')
    .requiredData(5000)
    .dataGained(0)
    .color('aqua')
    .accuracy(2.0)                             // predicciones por simulación
    .canSim(true)
    .displayName('Transcendent')

  event.create('ascended')
    .requiredData(2500)
    .dataGained(1)
    .color(0xFF55FF)
    .accuracy(1.5)
    .lang('kubejs.tier.ascended')              // texto copiado de tu clave

  // self_aware tiene que ganar datos para llegar a los tiers de encima
  event.create('self_aware')
    .requiredData(1254)
    .dataGained(2)
    .color('gold')
    .accuracy(1)

  // Reemplazar un tier del mod
  event.create('basic')
    .requiredData(8)
    .dataGained(4)
    .color('green')
    .accuracy(0.1)

  event.remove('superior')                     // desactiva un tier
})
```

---

### Recetas (server_scripts)

Las recetas de crafteo de HNN son vanilla, y las predicciones generalizadas son ítems simples que sirven en cualquier receta. Los ítems por modelo de HNN ("Zombie Prediction", data models) son un solo ítem cada uno con el modelo guardado en un componente de datos, así que se crean con `HostileNetworksItems` (los nombres sueltos usan el espacio de nombres `hostilenetworks`):

| Función | Devuelve |
|---|---|
| `HostileNetworksItems.prediction(modelo[, cantidad])` | Predicción de ese modelo. |
| `HostileNetworksItems.dataModel(modelo[, datos])` | Data model de ese modelo con esos datos. |

```js
ServerEvents.recipes(event => {
  // Prediction matrix más barata
  event.shapeless('4x hostilenetworks:prediction_matrix', ['minecraft:glass', 'minecraft:redstone', 'minecraft:lapis_lazuli'])

  // Las predicciones generalizadas son ítems normales
  event.shaped('minecraft:sculk_catalyst', ['PPP', 'PBP', 'PPP'], {
    P: 'kubejs:sculk_prediction',
    B: 'minecraft:bone_block'
  })

  event.shapeless(HostileNetworksItems.dataModel('kubejs:warden', 6), ['hostilenetworks:blank_data_model', 'minecraft:echo_shard'])
  event.shapeless(HostileNetworksItems.prediction('zombie', 4), ['hostilenetworks:overworld_prediction', 'minecraft:rotten_flesh']) // 4 Zombie Predictions
  event.shapeless(HostileNetworksItems.dataModel('kubejs:guardian'), ['hostilenetworks:blank_data_model', 'minecraft:prismarine_shard']) // sin datos
  event.shapeless(HostileNetworksItems.prediction('kubejs:warden'), ['hostilenetworks:overworld_prediction', 'minecraft:sculk']) // 1 predicción
})
```

---


---

<a id="jei"></a>


## Integración con JEI

Todos los eventos de los plugins de JEI llevados a los scripts (`JEIEvents`): categorías propias, recetas, catalizadores, manejadores de transferencia, áreas de clic y acceso al runtime; eventos para quitar categorías y recetas ANTES de que JEI las procese; y el binding `JEIHelpers` con dibujos, entidades y temporizadores para las categorías propias.

**Mods necesarios:** JEI (obligatorio para KubeJS Infinity Extras).

**Carpeta:** `kubejs/client_scripts/`. JEI solo existe en el cliente, así que el grupo `JEIEvents` y el binding `JEIHelpers` no están en los scripts de servidor ni de startup.

### Cuándo se ejecutan

Los `JEIEvents` se ejecutan cada vez que JEI carga: al entrar en un mundo, después de `/reload` (JEI recarga con las recetas nuevas) y con `/kube_jei reload`. Orden de una carga:

`denyCategories`, `denyRecipes`, `configure`, `registerItemSubtypes`, `registerFluidSubtypes`, `registerIngredients`, `registerExtraIngredients`, `registerIngredientAliases`, `registerModInfo`, `registerAdvancedSearch`, `registerCategories`, `registerVanillaCategoryExtensions`, `registerCatalysts`, `registerAdvanced`, `registerRecipes`, `registerTransferHandlers`, `registerGuiHandlers`, `registerRuntime`, `runtimeAvailable` (y `runtimeUnavailable` cuando JEI se para).

Todos los eventos tienen `e.jeiHelpers`, `e.guiHelper`, `e.ingredientManager` (nulo antes de `registerCategories`), `e.earlyDeny` y `e.recipeType(id)`. Los eventos de registro tienen además `e.registration`: el objeto exacto que JEI le pasa a un `IModPlugin`, para todo lo que no cubren los atajos.

Los `RecipeViewerEvents` de KubeJS (`addEntries`, `removeEntries`, `addInformation`, `groupEntries`, `registerSubtypes`, `removeCategories`, `removeRecipes`) siguen funcionando: úsalos para entradas de ítems y páginas de información. Los eventos `deny` de abajo son la versión "temprana" de `removeCategories` / `removeRecipes`.

### Formatos de valores

| Valor | Formato |
|---|---|
| Id de categoría | `'minecraft:smelting'`, `'create:crushing'`, `'kubejs:grinding'`. Un id sin espacio de nombres (`'grinding'`) es la categoría de script `kubejs:grinding` si existe, si no `minecraft:grinding`. `/kube_jei categories` lista todos los ids (clic para copiar). |
| Ítem | `'minecraft:furnace'`, `Item.of('minecraft:diamond', 2)` |
| Ingrediente | `'minecraft:cobblestone'`, `'#c:ingots/iron'` |
| Fluido | `Fluid.of('minecraft:water', 1000)` |
| Texto | `Text.of('Hello').gold()`, `Text.translate('my.key')` |

### Comandos (cliente, sin permisos)

| Comando | Qué hace |
|---|---|
| `/kube_jei reload` | Recarga los client scripts y reinicia JEI (todos los listeners de `JEIEvents` se vuelven a ejecutar). |
| `/kube_jei reload all` | Además ejecuta el `/reload` del servidor (server scripts, recetas, tags) si tienes permiso; JEI se reinicia solo cuando llegan las recetas nuevas. |
| `/kube_jei categories` | Lista todos los ids de categorías de JEI. |

Después de editar los scripts usa `/kube_jei reload` (`/kubejs reload client_scripts` no reinicia JEI).

---

### Quitar contenido antes de que JEI lo procese

KubeJS Infinity Extras envuelve cada plugin de JEI. Mientras un plugin registra, las categorías denegadas se quitan de `addRecipeCategories` (JEI nunca las conoce: ni mapas de recetas, ni catalizadores, ni manejadores de transferencia, ni áreas de clic), y las recetas denegadas se filtran de `addRecipes` antes de que JEI construya sus diseños y búsquedas. También se saltan los catalizadores, manejadores, áreas de clic, decoradores y recipe manager plugins de las categorías denegadas. Esto es más barato que ocultar después de cargar. Si una versión futura de JEI rompe el envoltorio, las mismas reglas pasan a ocultar cuando JEI ha cargado (se anota en `latest.log`); `JEIHelpers.isEarlyDeny()` dice qué modo está activo.

#### `JEIEvents.denyCategories(e => ...)`

| Método | Descripción |
|---|---|
| `e.deny(...ids)` | Categorías por id. |
| `e.denyNamespace(ns)` | Todas las categorías de un mod (espacio de nombres del id de categoría). |
| `e.denyIf(id => bool)` | Por función. |

```js
JEIEvents.denyCategories(e => {
  e.deny('minecraft:smoking', 'minecraft:blasting')            // por id
  e.denyNamespace('create')                                    // todas las de un mod
  e.denyIf(id => id.endsWith('_fuel') && id != 'minecraft:fuel') // por función
})
```

#### `JEIEvents.denyRecipes(e => ...)`

| Método | Descripción |
|---|---|
| `e.deny(categoría)` | Todas las recetas de una categoría (la categoría sigue registrada; JEI la oculta mientras esté vacía). |
| `e.deny(categoría, (id, receta) => bool)` | Recetas de una categoría que cumplan la función (`id` es `''` si la receta no tiene). |
| `e.denyId(...ids)` | Ids de receta, en todas las categorías. |
| `e.denyNamespace(ns)` | Todas las recetas con ese espacio de nombres en el id. |
| `e.denyIf((categoría, id, receta) => bool)` | Cualquier categoría, por función. |

```js
JEIEvents.denyRecipes(e => {
  e.deny('minecraft:campfire_cooking')                         // todas las recetas de una categoría
  e.deny('minecraft:smelting', (id, recipe) => id.includes('from_smelting_deepslate'))
  e.denyId('minecraft:iron_ingot_from_nuggets', 'minecraft:gold_ingot_from_nuggets')
  e.denyNamespace('somemod')                                   // recetas con ese espacio de nombres
  e.denyIf((category, id, recipe) => category == 'minecraft:stonecutting' && id.includes('cut_copper'))
})
```

---

### Configuración e ingredientes

| Evento | `e.registration` / métodos |
|---|---|
| `JEIEvents.configure` | `IJeiFeatures`; `e.disableInventoryEffectRendererGuiHandler()`. |
| `JEIEvents.registerItemSubtypes` | `ISubtypeRegistration` (para subtipos por componentes es mejor `RecipeViewerEvents.registerSubtypes('item', ...)`). |
| `JEIEvents.registerFluidSubtypes` | `ISubtypeRegistration`; `e.fluidHelper` es el `IPlatformFluidHelper` de JEI. |
| `JEIEvents.registerIngredients` | `IModIngredientRegistration` (tipos de ingrediente nuevos). |
| `JEIEvents.registerExtraIngredients` | `e.addItems(...ítems)`, `e.addFluids(...fluidos)`: stacks extra en la lista. |
| `JEIEvents.registerIngredientAliases` | `IIngredientAliasRegistration` (términos de búsqueda extra). |
| `JEIEvents.registerModInfo` | `IModInfoRegistration` (alias para la búsqueda `@mod`). |
| `JEIEvents.registerAdvancedSearch` | `IAdvancedSearchRegistration`. |
| `JEIEvents.registerVanillaCategoryExtensions` | `e.registration.craftingCategory` / `smithingCategory` / `brewingCategory`. |
| `JEIEvents.registerAdvanced` | `IAdvancedRegistration`: recipe manager plugins, decoradores, botones. |
| `JEIEvents.registerRuntime` | `IRuntimeRegistration` (reemplazar las capas de JEI). |

```js
JEIEvents.configure(e => {
  e.disableInventoryEffectRendererGuiHandler()
})

JEIEvents.registerExtraIngredients(e => {
  e.addItems(Item.of('minecraft:diamond_sword[damage=500]'))
  e.addFluids(Fluid.of('minecraft:lava', 1000))
})

JEIEvents.registerFluidSubtypes(e => {
  console.info(e.fluidHelper)                                  // IPlatformFluidHelper de JEI
})

JEIEvents.registerVanillaCategoryExtensions(e => {
  console.info(e.registration.craftingCategory)
})
```

---

### Categorías propias: `JEIEvents.registerCategories(e => ...)`

`e.create(id)` crea una categoría de script. `e.add(categoría)` añade un `IRecipeCategory` en bruto; `e.registration` es `IRecipeCategoryRegistration`.

Título: sin `.title()` ni `.lang()` se usa la clave `jei.category.<ns>.<ruta>`, y si no existe el id con mayúsculas ("Grinding"), así que no hace falta archivo de idioma.

#### Métodos del builder de categoría

| Método | Descripción | Por defecto |
|---|---|---|
| `.title(texto)` | Título fijo. | clave `jei.category.<ns>.<ruta>` |
| `.lang('clave')` | Clave de traducción propia. | - |
| `.icon(ítem)` | Icono. | el primer catalizador |
| `.iconDrawable(dibujo)` | Icono con un dibujo (`JEIHelpers.entity(...)`, `JEIHelpers.fluid(...)`, ...). | - |
| `.size(ancho, alto)` | Tamaño. | el del fondo, si no los límites de ranuras y dibujos |
| `.background(dibujo)` | Fondo. | - |
| `.noBorder()` | Sin el borde de JEI. | con borde |
| `.noSlotBackgrounds()` | Sin el fondo de las ranuras (por ejemplo si el fondo ya las dibuja). | con fondo |
| `.inputSlot(x, y)` | Ranura de entrada (se rellenan con las entradas en orden). | - |
| `.outputSlot(x, y)` | Ranura de salida. | - |
| `.fluidInputSlot(x, y, ancho, alto, capacidad)` | Ranura de fluido de entrada (capacidad en mB). | - |
| `.fluidOutputSlot(x, y, ancho, alto, capacidad)` | Ranura de fluido de salida. | - |
| `.shapeless()` | Muestra el icono de receta sin forma. | - |
| `.arrow(x, y)` / `.animatedArrow(x, y, ticks)` | Flecha de JEI (fija / que se llena cada `ticks`). | - |
| `.animatedFlame(x, y, ticks)` | Llama animada de JEI. | - |
| `.plus(x, y)` | Signo más de JEI. | - |
| `.drawable(dibujo, x, y)` | Cualquier dibujo. | - |
| `.text(texto, x, y[, color[, sombra]])` | Texto fijo. | - |
| `.tooltipArea(x, y, ancho, alto, ...líneas)` | Área con tooltip. | - |
| `.catalyst(ítem)` | Catalizador. | - |
| `.draw(ctx => ...)` | Dibujo propio cada frame, por receta. | - |
| `.tooltip(ctx => ...)` | Tooltip propio con el ratón sobre la receta (fuera de las ranuras). | - |
| `.layout(ctx => ...)` | Control total del diseño de ranuras. | ranuras declaradas |
| `.recipe(r => ...)` | Añade una receta aquí mismo (métodos de receta abajo). | - |
| `.recipeType(id)` | Muestra todas las recetas de un tipo de receta real. | - |
| `.recipeMapper((receta, out) => ...)` | Construye la receta mostrada (`receta` es el `RecipeHolder`; por defecto ingredientes -> entradas y resultado -> primera salida). | - |

#### Contexto de `.draw(ctx => ...)`

`ctx.recipe`, `ctx.graphics`, `ctx.mouseX` / `ctx.mouseY`, `ctx.width` / `ctx.height`, `ctx.slots`, `ctx.font`, y:

| Método | Descripción |
|---|---|
| `ctx.text(texto, x, y[, color[, sombra]])` | Texto. |
| `ctx.centeredText(texto, centroX, y, color)` | Texto centrado. |
| `ctx.rightText(texto, derechaX, y, color)` | Texto alineado a la derecha. |
| `ctx.item(ítem, x, y)` | Ítem. |
| `ctx.drawable(dibujo, x, y)` | Dibujo. |
| `ctx.fill(x, y, ancho, alto, argb)` | Rectángulo. |
| `ctx.isHovered(x, y, ancho, alto)` | Si el ratón está encima. |

#### Contexto de `.tooltip(ctx => ...)`

`ctx.isHovered(x, y, ancho, alto)` y `ctx.add(texto)`.

#### Contexto de `.layout(ctx => ...)`

`ctx.recipe`, `ctx.builder` (el `IRecipeLayoutBuilder` de JEI) y los atajos:

| Método | Descripción |
|---|---|
| `ctx.input(x, y, ingrediente)` | Ranura de entrada. |
| `ctx.output(x, y, ítem)` | Ranura de salida. |
| `ctx.fluid(entrada, x, y, ancho, alto, capacidad, fluido)` | Ranura de fluido (`entrada`: `true` / `false`). |
| `ctx.catalyst(x, y, ingrediente)` | Ranura de catalizador. |
| `ctx.shapeless()` | Icono de receta sin forma. |

#### Métodos de una receta de script

Valen en `.recipe(r => ...)` y en `e.add(categoría)` de `registerRecipes`.

| Método | Descripción |
|---|---|
| `.id(id)` | Id de la receta. |
| `.input(ingrediente)` / `.inputs(...ingredientes)` | Entradas. |
| `.output(ítem)` / `.outputs(...ítems)` | Salidas. |
| `.fluidInput(fluido)` / `.fluidOutput(fluido)` | Fluidos. |
| `.tooltip(texto)` | Línea de tooltip. |
| `.data(clave, valor)` | Dato propio, leído con `ctx.recipe.get(clave)`. |

En los contextos, `ctx.recipe.inputs`, `ctx.recipe.outputs`, `ctx.recipe.fluidInputs`, `ctx.recipe.fluidOutputs` y `ctx.recipe.id` devuelven lo que tiene la receta.

```js
JEIEvents.registerCategories(e => {
  // ---- Categoría entera por script
  e.create('kubejs:grinding')
    .icon('minecraft:grindstone')
    .size(120, 44)
    .inputSlot(10, 14)                           // se rellenan con las entradas en orden
    .inputSlot(28, 14)
    .outputSlot(94, 14)                          // se rellenan con las salidas en orden
    .animatedArrow(56, 14, 100)                  // flecha de JEI, se llena cada 100 ticks
    .text(Text.of('Grind!'), 4, 34, 0x606060)
    .tooltipArea(56, 14, 24, 17, Text.of('Takes 5 seconds'))
    .catalyst('minecraft:grindstone')
    .draw(ctx => {
      // cada frame, por receta
      let time = ctx.recipe.get('time')
      if (time) ctx.rightText(Text.of(`${time / 20}s`), 118, 34, 0x404040)
      if (ctx.isHovered(56, 14, 24, 17)) ctx.fill(56, 14, 24, 17, 0x30FFFFFF)
    })
    .tooltip(ctx => {
      // ratón sobre la receta (fuera de las ranuras)
      if (ctx.isHovered(0, 30, 50, 14)) ctx.add(Text.of('Hand-cranked').gray())
    })
    // también se pueden añadir recetas aquí mismo
    .recipe(r => r.id('kubejs:grinding/gravel').input('minecraft:cobblestone').output('minecraft:gravel').data('time', 100))

  // ---- Categoría con fluidos, una textura y una entidad
  e.create('kubejs:melting')
    .lang('jei.kubejs.melting')                  // tradúcela en kubejs/assets/kubejs/lang/en_us.json
    .iconDrawable(JEIHelpers.fluid(Fluid.of('minecraft:lava', 1000)))
    .size(140, 60)
    .inputSlot(6, 22)
    .fluidOutputSlot(110, 4, 16, 52, 4000)       // x, y, ancho, alto, capacidad en mB
    .drawable(JEIHelpers.animatedTicks(JEIHelpers.texture('minecraft:textures/gui/sprites/container/furnace/burn_progress.png', 0, 0, 24, 16).textureSize(24, 16), 80, 'left'), 30, 22)
    .drawable(JEIHelpers.animated(
      JEIHelpers.texture('minecraft:textures/gui/sprites/container/furnace/lit_progress.png', 0, 0, 14, 14).textureSize(14, 14),
      JEIHelpers.timer(200, 14, true), 'top'), 7, 42)
    .drawable(JEIHelpers.entity('minecraft:blaze', 18).spin(45), 60, 6)
    .catalyst('minecraft:cauldron')
    .noBorder()

  // ---- Categoría alimentada por un tipo de receta real
  e.create('kubejs:stonecutter_view')
    .title(Text.of('Stonecutter (compact)'))
    .icon('minecraft:stonecutter')
    .background(JEIHelpers.compound()
      .add(JEIHelpers.slot(), 0, 0)
      .add(JEIHelpers.arrow(), 24, 0)
      .add(JEIHelpers.outputSlot(), 54, -4)
      .size(84, 22))
    .noSlotBackgrounds()                         // el fondo ya dibuja las ranuras
    .inputSlot(1, 1)
    .outputSlot(59, 1)
    .recipeType('minecraft:stonecutting')
    .recipeMapper((recipe, out) => {
      out.input(recipe.value().getIngredients().get(0))
      out.output(recipe.value().getResultItem(Client.level.registryAccess()))
    })

  // ---- Control total del diseño
  e.create('kubejs:ritual')
    .icon('minecraft:enchanting_table')
    .size(100, 60)
    .layout(ctx => {
      let inputs = ctx.recipe.inputs
      for (let i = 0; i < inputs.size(); i++) ctx.input(4 + i * 18, 4, inputs.get(i))
      let outputs = ctx.recipe.outputs
      for (let i = 0; i < outputs.size(); i++) ctx.output(80, 22 + i * 18, outputs.get(i))
      ctx.catalyst(40, 40, 'minecraft:enchanting_table')
    })

  // ---- El resto de métodos
  e.create('kubejs:brewing_mix')
    .icon('minecraft:brewing_stand')
    .size(110, 40)
    .shapeless()                                 // icono de receta sin forma
    .inputSlot(2, 12)
    .plus(22, 13)                                // signo más
    .inputSlot(40, 12)
    .arrow(60, 12)                               // flecha fija
    .animatedFlame(62, 28, 200)                  // llama animada
    .fluidInputSlot(2, 30, 16, 8, 1000)          // ranura de fluido de entrada
    .outputSlot(90, 12)
    .text(Text.of('Mix'), 4, 2, 0xFFFFFF, true)  // con sombra
    .draw(ctx => {
      ctx.centeredText(Text.of('Brew'), 55, 32, 0x404040)
      ctx.text(Text.of('!'), 104, 2)
      ctx.item('minecraft:glass_bottle', 90, 28)
      ctx.drawable(JEIHelpers.flame(), 40, 30)
    })
    .recipe(r => r
      .inputs('minecraft:nether_wart', 'minecraft:sugar')
      .fluidInput(Fluid.of('minecraft:water', 250))
      .outputs('minecraft:potion', 'minecraft:glass_bottle')
      .tooltip(Text.of('Example')))

  e.create('kubejs:fluid_layout')
    .icon('minecraft:bucket')
    .size(60, 30)
    .layout(ctx => {
      ctx.shapeless()
      ctx.fluid(true, 4, 4, 16, 16, 1000, ctx.recipe.fluidInputs.get(0))  // fluido de entrada
      ctx.fluid(false, 40, 4, 16, 16, 1000, ctx.recipe.fluidOutputs.get(0)) // fluido de salida
    })
    .recipe(r => r.fluidInput(Fluid.of('minecraft:water', 1000)).fluidOutput(Fluid.of('minecraft:lava', 1000)))
})
```

---

### Catalizadores, recetas, transferencia y áreas de clic

#### `JEIEvents.registerCatalysts(e => ...)`

| Método | Descripción |
|---|---|
| `e.add(ítem, ...categorías)` | Catalizador de ítem de una o varias categorías. |
| `e.addFluid(fluido, ...categorías)` | Catalizador de fluido. |

```js
JEIEvents.registerCatalysts(e => {
  e.add('minecraft:furnace', 'kubejs:melting')
  e.add('minecraft:blast_furnace', 'grinding')     // 'grinding' = kubejs:grinding (categoría de script)
  e.addFluid(Fluid.of('minecraft:lava', 1000), 'kubejs:melting')
})
```

#### `JEIEvents.registerRecipes(e => ...)`

| Método | Descripción |
|---|---|
| `e.add(categoría)` | Nueva receta de una categoría de script (métodos de receta encadenados). |
| `e.addRaw(categoría, [objetos])` | Objetos en bruto de la clase que espera una categoría (avanzado). |

`e.registration` es `IRecipeRegistration` (`e.registration.vanillaRecipeFactory`, ...).

```js
JEIEvents.registerRecipes(e => {
  e.add('kubejs:grinding').input('minecraft:gravel').output('minecraft:sand').data('time', 60)
  e.add('kubejs:grinding').input('#c:ores/iron').input('minecraft:flint').output(Item.of('minecraft:raw_iron', 2))
    .tooltip(Text.of('Ore doubling').green())

  e.add('kubejs:melting').id('kubejs:melting/stone').input('#c:cobblestones').fluidOutput(Fluid.of('minecraft:lava', 250))

  e.add('kubejs:ritual').inputs('minecraft:diamond', 'minecraft:emerald', 'minecraft:gold_ingot').output('minecraft:nether_star')
})
```

#### `JEIEvents.registerTransferHandlers(e => ...)`

`e.add(claseDelMenú, tipoDeMenú, categoría, inicioRanurasReceta, númeroRanurasReceta, inicioInventario, númeroInventario)` (tipo de menú `''` si no tiene).

```js
JEIEvents.registerTransferHandlers(e => {
  e.add('net.minecraft.world.inventory.FurnaceMenu', 'minecraft:furnace', 'kubejs:melting', 0, 1, 3, 36)
})
```

#### `JEIEvents.registerGuiHandlers(e => ...)`

`e.clickArea(claseDePantalla, x, y, ancho, alto, ...categorías)`: hacer clic en esa zona de la pantalla abre las categorías.

```js
JEIEvents.registerGuiHandlers(e => {
  e.clickArea('net.minecraft.client.gui.screens.inventory.FurnaceScreen', 78, 32, 28, 23, 'kubejs:melting', 'minecraft:smelting')
})
```

---

### Runtime

#### `JEIEvents.runtimeAvailable(e => ...)` y `JEIEvents.runtimeUnavailable(e => ...)`

`e.runtime` es el `IJeiRuntime`; también `e.recipeManager`, `e.ingredientManager`, `e.jeiHelpers`, `e.categoryIds`, `e.earlyDeny`. Los cambios en runtime pasan después de cargar (para quitar contenido es mejor usar los eventos `deny`).

| Método | Descripción |
|---|---|
| `e.hideCategory(id)` / `e.showCategory(id)` | Oculta / muestra una categoría. |
| `e.showCategories(...ids)` | Abre JEI en esas categorías. |
| `e.showRecipes(ítem, salida)` | Abre las recetas del ítem (`true` = recetas que lo producen, `false` = usos). |
| `e.setFilterText(texto)` | Cambia el texto del filtro de JEI. |

`runtimeUnavailable` salta cuando JEI se para (al salir del mundo o al reiniciarse).

```js
JEIEvents.runtimeAvailable(e => {
  console.info(`JEI loaded with ${e.categoryIds.length} categories (early deny: ${e.earlyDeny})`)
  e.hideCategory('minecraft:brewing')
  e.showCategory('minecraft:brewing')
  e.showCategories('kubejs:grinding')
  e.showRecipes('minecraft:gravel', true)
  e.setFilterText('@kubejs')
})

JEIEvents.runtimeUnavailable(e => {
  console.info('JEI stopped')
})
```

---

### Binding `JEIHelpers` (cualquier client script, en cualquier momento)

| Función | Devuelve |
|---|---|
| `JEIHelpers.texture(ruta, u, v, ancho, alto)` | Región de una textura (`.textureSize(ancho, alto)`, por defecto 256x256). |
| `JEIHelpers.item(ítem)` | Icono de ítem (`.scale(f)`, `.noDecorations()`). |
| `JEIHelpers.fluid(fluido)` | Icono de fluido (16x16). |
| `JEIHelpers.text(texto)` | Texto (`.color(rgb)`, `.shadow()`). |
| `JEIHelpers.entity(tipo, escala)` | Entidad (`.size(ancho, alto)`, `.rotation(grados)`, `.pitch(grados)`, `.spin(grados/s)`, `.offset(x, y)`). |
| `JEIHelpers.compound()` | Dibujo compuesto: `.add(dibujo, x, y)`, `.size(ancho, alto)`. |
| `JEIHelpers.stack(a, b, ...)` | Dibujos superpuestos en 0, 0. |
| `JEIHelpers.blank(ancho, alto)` | Espacio vacío. |
| `JEIHelpers.timer(ticks, máx, cuentaAtrás)` | Temporizador en bucle (`.value`, `.maxValue`, `.progress`). |
| `JEIHelpers.animated(estático, temporizador, dirección)` | Revela una textura siguiendo un temporizador (`left`, `right`, `top`, `bottom`). |
| `JEIHelpers.animatedTicks(estático, ticks, dirección)` | Igual con un temporizador nuevo. |
| `JEIHelpers.arrow()` / `arrowFilled()` / `animatedArrow(ticks)` / `flame()` / `animatedFlame(ticks)` / `plus()` | Dibujos propios de JEI. |
| `JEIHelpers.slot()` / `outputSlot()` | Fondos de ranura de JEI. |
| `JEIHelpers.runtime()` / `jeiHelpers()` / `guiHelper()` | Objetos de JEI. |
| `JEIHelpers.recipeType(id)` | Tipo de receta de JEI de una categoría. |
| `JEIHelpers.categoryIds()` | Ids de todas las categorías. |
| `JEIHelpers.isEarlyDeny()` | Si los `deny` funcionan en modo temprano. |
| `JEIHelpers.itemType()` / `fluidType()` | Tipos de ingrediente de JEI (para llamadas de registro en bruto). |

```js
JEIEvents.registerCategories(e => {
  e.create('kubejs:helpers_demo')
    .icon('minecraft:painting')
    .size(160, 60)
    .drawable(JEIHelpers.item('minecraft:diamond').scale(2).noDecorations(), 2, 2)
    .drawable(JEIHelpers.text(Text.of('Demo')).color(0xFFAA00).shadow(), 40, 2)
    .drawable(JEIHelpers.entity('minecraft:pig', 15).size(30, 30).rotation(30).pitch(10).offset(0, 2), 120, 4)
    .drawable(JEIHelpers.stack(JEIHelpers.slot(), JEIHelpers.item('minecraft:apple')), 2, 40)
    .drawable(JEIHelpers.blank(10, 10), 24, 40)
    .drawable(JEIHelpers.arrowFilled(), 40, 40)
    .drawable(JEIHelpers.animatedArrow(60), 70, 40)
    .drawable(JEIHelpers.animatedFlame(120), 100, 40)
    .drawable(JEIHelpers.plus(), 120, 40)
})

JEIEvents.runtimeAvailable(e => {
  let timer = JEIHelpers.timer(100, 10, false)
  console.info(`${timer.value}/${timer.maxValue} (${timer.progress})`)
  console.info(JEIHelpers.runtime(), JEIHelpers.jeiHelpers(), JEIHelpers.guiHelper())
  console.info(JEIHelpers.recipeType('minecraft:smelting'))
  console.info(JEIHelpers.categoryIds().length, JEIHelpers.isEarlyDeny())
  console.info(JEIHelpers.itemType(), JEIHelpers.fluidType())
})
```

---


---

<a id="irregularimplements"></a>


## Irregular Implements

Recetas de la Imbuing Station.

El imbuing es el único tipo de receta del mod que se lee de datos. Sus otros serializadores (`apply_luminous_powder`, `apply_spectre_anchor`, `custom_crafting_table`, `divining_rod`, `set_diaphanous_block`, `invert_diaphanous_block`, `lubricate_boot`, `wash_boot`, `set_emerald_compass_player`, `set_golden_compass_position`, `set_portkey_disguise`) son recetas de crafteo especiales sin campos, y el mod no tiene registros de data pack ni data maps propios. Sus recetas de crafteo son vanilla (`event.shaped` / `event.shapeless`).

**Mods necesarios:** Irregular Implements (`irregular_implements`).

**Carpeta:** `kubejs/server_scripts/`.

### Formatos de valores

- Ítem de entrada: `'minecraft:vine'`, `'#c:slime_balls'`, `'minecraft:potion[potion_contents={potion:"minecraft:water"}]'`.
- Ítem de salida: `'irregular_implements:imbue_fire'`, `'2x minecraft:diamond'`.

---

### Imbuing Station: `imbuing`

`event.recipes.irregular_implements.imbuing(salida, ingredienteCentral, [ingredientesExteriores])`

- El ítem central va en la ranura del medio (el mod usa una botella de agua), pero vale cualquier ingrediente.
- De 1 a 3 ítems exteriores, en cualquier orden.
- Sin métodos extra.

```js
ServerEvents.recipes(event => {
  event.recipes.irregular_implements.imbuing('irregular_implements:imbue_experience',
    'minecraft:potion[potion_contents={potion:"minecraft:water"}]',
    ['minecraft:experience_bottle', '#c:gems/lapis', '#c:dusts/glowstone'])

  // Cualquier ingrediente sirve de centro, y valen menos ítems exteriores
  event.recipes.irregular_implements.imbuing('2x minecraft:glow_berries', 'minecraft:sweet_berries', ['#c:dusts/glowstone'])
  event.recipes.irregular_implements.imbuing('minecraft:enchanted_golden_apple', 'minecraft:golden_apple',
    ['#c:storage_blocks/gold', 'minecraft:nether_star'])
})
```

---


---

<a id="justdirethings"></a>


## Just Dire Things

Recetas de Just Dire Things: propagación de goo, fluid drop, mejoras de habilidad y paxel.

| Tipo | Qué hace | Categoría de JEI |
|---|---|---|
| `justdirethings:goospread` | Un bloque de goo convierte un bloque en otro. | "Goo Spread" |
| `justdirethings:goospread_tag` | Igual, con cualquier bloque de un tag de bloque como entrada. | "Goo Spread (Tag)" |
| `justdirethings:fluiddrop` | Tirar un ítem a un bloque fuente de fluido lo convierte en otro fluido. | "Fluid Drop" |
| `justdirethings:ability` | Mesa de herrería: herramienta/armadura + ítem de mejora. | "Ability Upgrade" |
| `justdirethings:paxel` | Mesa de herrería: pico + hacha + pala = paxel. | "Paxel" |

**No se puede cambiar desde scripts:** los tiers de goo (4 bloques fijos), la página de JEI Ore-to-Resource y los multiplicadores de combustible de los carbones (están fijos en el código). El tiempo de combustión de los carbones en el horno es el data map de ítems `furnace_fuels` de NeoForge.

Para las recetas del addon Just Dyna Things mira [Just Dyna Things](#justdynathings).

**Mods necesarios:** Just Dire Things (`justdirethings`).

**Carpeta:** `kubejs/server_scripts/`.

### Formatos de valores

- Los bloques son estados de bloque: `'minecraft:stone'` o `'minecraft:furnace[facing=north,lit=false]'`.
- La entrada tiene que ser ese estado exacto (las propiedades que no pongas usan el estado por defecto del bloque).
- El campo `id` que pide el mod se rellena solo con el id de la receta (puedes ponerlo con `.id(...)` de KubeJS).

Quitar recetas funciona como siempre:

```js
event.remove('justdirethings:budding_time_timeblock')
event.remove('justdirethings:time_fluid_block-fluiddrop')
```

---

### Propagación de goo: `goospread` y `goospread_tag`

- `event.recipes.justdirethings.goospread(salida, entrada)`
- `event.recipes.justdirethings.goospread_tag(salida, '#tag_de_bloque')`

| Método | Descripción | Por defecto |
|---|---|---|
| `.tier(1-4)` / `.tierRequirement(1-4)` | Tier de goo necesario. | `1` |
| `.duration(ticks)` / `.time(ticks)` / `.craftingDuration(ticks)` | Tiempo de conversión. | `2400` |

```js
ServerEvents.recipes(event => {
  event.recipes.justdirethings.goospread('minecraft:diamond_ore', 'minecraft:coal_ore')
    .tier(3)
    .duration(4800)
    .id('kubejs:goo_coal_to_diamond_ore')

  event.recipes.justdirethings.goospread('minecraft:mud', 'minecraft:dirt') // tier 1, 2400 ticks

  // Salida con propiedades de estado
  event.recipes.justdirethings.goospread('justdirethings:raw_coal_t2_ore[facing=north]', 'minecraft:coal_block')
    .tier(2)
    .time(3600)

  // Con tag: mismas opciones
  event.recipes.justdirethings.goospread_tag('minecraft:sand', '#minecraft:terracotta')
    .tierRequirement(2)                  // igual que .tier()
    .craftingDuration(1200)              // igual que .duration()
})
```

### Fluid drop: `fluiddrop`

`event.recipes.justdirethings.fluiddrop(salida, entrada, ítemCatalizador)`: la salida y la entrada son bloques fuente de fluido. Sin métodos extra.

```js
event.recipes.justdirethings.fluiddrop('justdirethings:refined_t2_fluid_block', 'minecraft:lava', 'justdirethings:coal_t2')
  .id('kubejs:lava_to_refined_t2')
```

### Mejora de habilidad: `ability`

`event.recipes.justdirethings.ability(base, añadido)`

| Método | Descripción | Por defecto |
|---|---|---|
| `.template(ingrediente)` | Plantilla de herrería opcional. | ninguna |

```js
event.recipes.justdirethings.ability('justdirethings:ferricore_pickaxe', 'justdirethings:upgrade_oreminer')
event.recipes.justdirethings.ability('justdirethings:blazegold_pickaxe', 'justdirethings:upgrade_smelter')
  .template('justdirethings:template_ferricore')
```

### Paxel: `paxel`

`event.recipes.justdirethings.paxel(resultado, plantilla, base, añadido)`: el mod usa pico, hacha y pala. Sin métodos extra.

```js
event.recipes.justdirethings.paxel('justdirethings:celestigem_paxel',
  'justdirethings:ferricore_pickaxe', 'justdirethings:ferricore_axe', 'justdirethings:ferricore_shovel')
```

---


---

<a id="justdynathings"></a>


## Just Dyna Things

Recetas del Paradox Mixer y del Reforger, y los data maps del mod (Thermo Generator y yunques de Ferricore, Blazegold y Eclipse Alloy). Just Dyna Things es un addon de Just Dire Things; las recetas de Just Dire Things (goospread, fluiddrop, ...) están en [Just Dire Things](#justdirethings).

| Tipo | Qué hace |
|---|---|
| `justdynathings:paradox_mixer` | Paradox Mixer: fluido + ítem catalizador -> fluido (con JEI). |
| `justdynathings:reforger` | Reforger: bloque (o tag de bloque) + catalizador -> bloque (o un bloque aleatorio de un tag) (con JEI). |

**No se puede cambiar desde scripts:** las páginas de combustible de JEI (salen de los tiers de carbón fijos de Just Dire Things).

**Mods necesarios:** Just Dyna Things (`justdynathings`) y Just Dire Things.

| Parte | Carpeta |
|---|---|
| Data maps (`JustDynaThingsEvents.registry`) | `kubejs/startup_scripts/` (cambiar algo pide reiniciar el juego) |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` |

---

### Data maps (startup_scripts)

`JustDynaThingsEvents.registry('<mapa>', e => { ... })`. En todos: `e.create(id o '#tag').<valor>(n)` añade o reemplaza una entrada y `e.remove(id)` quita una (también las del mod). Las entradas usan el nombre del propio bloque, fluido o ítem; no hay nada que traducir.

| Mapa | Tipo de entrada | Método | Valores de referencia |
|---|---|---|---|
| `thermo_heat_sources` | bloques | `.heatEfficiency(n)` | lava 1.0, hoguera 0.5, bloque de carbón T4 10.5 |
| `thermo_coolants` | fluidos | `.coolantEfficiency(n)` | agua 1.0, time fluid 5.0 |
| `ferricore_repair` | ítems | `.durability(n)` | lingote de hierro 64, lingote de ferricore 128 |
| `blazegold_repair` | fluidos | `.efficiency(n)` | lava 1.0, fluido refinado T4 7.5 |
| `eclipsealloy_repair` | fluidos | `.percentage(0-99)` (alias `.percentuage()`) | time fluid 10 |

```js
// Fuentes de calor del Thermo Generator (bloques)
JustDynaThingsEvents.registry('thermo_heat_sources', e => {
  e.create('minecraft:soul_fire').heatEfficiency(1.5)
  e.create('minecraft:soul_campfire').heatEfficiency(0.75)
  e.create('#minecraft:campfires').heatEfficiency(0.5)
  e.remove('minecraft:magma_block')
})

// Refrigerantes del Thermo Generator (fluidos)
JustDynaThingsEvents.registry('thermo_coolants', e => {
  e.create('justdirethings:refined_t2_fluid_source').coolantEfficiency(3.0)
})

// Ítems de reparación del yunque de Ferricore (ítems)
JustDynaThingsEvents.registry('ferricore_repair', e => {
  e.create('minecraft:iron_block').durability(576)
  e.create('#c:ingots/steel').durability(96)
})

// Fluidos de reparación del yunque de Blazegold (fluidos)
JustDynaThingsEvents.registry('blazegold_repair', e => {
  e.create('justdirethings:unrefined_t2_fluid_source').efficiency(1.5)
})

// Fluidos de reparación del yunque de Eclipse Alloy (fluidos)
JustDynaThingsEvents.registry('eclipsealloy_repair', e => {
  e.create('justdirethings:polymorphic_fluid_source').percentage(5)
  e.create('justdirethings:time_fluid_source').percentuage(12)   // igual que .percentage()
})
```

---

### Recetas (server_scripts)

Quitar recetas funciona como siempre:

```js
event.remove('justdynathings:reforger/stone_to_stone_with_diamond')
event.remove('justdynathings:paradox_mixer/time_fluid_source_from_polymorphic_fluid_source_with_time_crystal')
```

#### Paradox Mixer: `paradox_mixer`

`event.recipes.justdynathings.paradox_mixer(fluidoSalida, fluidoEntrada, ítemCatalizador)`. Sin métodos extra.

```js
ServerEvents.recipes(event => {
  event.recipes.justdynathings.paradox_mixer(
    Fluid.of('justdirethings:refined_t2_fluid_source', 1000),
    Fluid.of('minecraft:lava', 1000),
    'justdirethings:coal_t2'
  ).id('kubejs:paradox/lava_to_refined_t2')

  event.recipes.justdynathings.paradox_mixer(
    Fluid.of('justdirethings:time_fluid_source', 1000),
    Fluid.of('minecraft:water', 1000),
    '#c:gems/diamond'
  )
})
```

#### Reforger: `reforger`

`event.recipes.justdynathings.reforger(salida, entrada, catalizador)`. La salida y la entrada son un id de bloque o un tag de bloque (`'#c:ores_in_ground/stone'` en la salida = un bloque aleatorio del tag).

| Método | Descripción | Por defecto |
|---|---|---|
| `.chance(0-100)` / `.chanceToUse(0-100)` | Probabilidad (%) de que se gaste el catalizador. | `50` |

```js
event.recipes.justdynathings.reforger('minecraft:deepslate', 'minecraft:cobbled_deepslate', 'minecraft:flint')
  .chance(25)

event.recipes.justdynathings.reforger('#c:ores_in_ground/deepslate', 'minecraft:deepslate', 'justdirethings:celestigem')
  .chanceToUse(75)                       // igual que .chance()
  .id('kubejs:reforger/deepslate_ores')

event.recipes.justdynathings.reforger('justdirethings:raw_coal_t1_ore', '#minecraft:coal_ores', 'justdirethings:coal_t1')
```

---


---

<a id="recipe-maker"></a>


## KubeJS Recipe Maker

Con Extended Crafting instalado, KubeJS Infinity Extras añade un **KubeJS Recipe Maker**: una herramienta en el juego que escribe recetas de KubeJS sin tocar ningún script, como los Recipe Makers "Datapack" y "CraftTweaker" de Extended Crafting.

**Mods necesarios:** Extended Crafting (y los mods cuyas máquinas quieras usar).

**Dónde escribe:** `kubejs/server_scripts/generated_<espacio de nombres>.js`, listo para `/reload`.

---

### Cómo conseguirlo

La pestaña creativa de Extended Crafting tiene un tercer Recipe Maker junto a "Datapack" y "CraftTweaker", con el tooltip "Type: KubeJS". Es el mismo ítem `extendedcrafting:recipe_maker` con el componente `type: "KubeJS"`, así que también funciona con `/give`:

```
/give @s extendedcrafting:recipe_maker[extendedcrafting:recipe_maker={type:"KubeJS",shapeless:false}]
```

---

### Interfaz de creación de recetas

Haz clic derecho al aire con él (o en un bloque que no haga nada con él) para abrirla.

- **Categorías:** las flechas `< >` de arriba a la izquierda cambian entre "Extended Crafting", "Vanilla" y una categoría por cada mod soportado que esté instalado (AE2, NuclearCraft, Mekanism: More Machine, Mekanism Elements, Hephaestus, Twilight Forest, XyCraft Machines, Ad Astra, Excessive Utilities, Irregular Implements, Create Crafts & Additions, Farming for Blockheads, Enchanted, Agritech: Two / Evolved, Botany Pots, Just Dire Things, Just Dyna Things, FTB Stuff, Masterful Botany, Apotheosis). Los mods que no están instalados no salen.
- **Máquinas:** los botones de debajo eligen la máquina de la categoría (8 por página, con `< >` debajo para más). Pasa el ratón por un botón para ver la llamada que escribe.
  - Extended Crafting: mesas Basic 3x3, Advanced 5x5, Elite 7x7 y Ultimate 9x9, Ender Crafter, Flux Crafter (3x3), Combination (ranura del núcleo + hasta 49 ítems de pedestal) o Compressor (entrada + catalizador opcional), con Shaped/Shapeless y, en las mesas, "Exact tier" (`.tier(n)`) o "Any table".
  - Vanilla: crafteo con forma y sin forma, horno, alto horno, ahumador, hoguera, cortapiedras y mesa de herrería (`event.shaped`, `event.shapeless`, `event.smelting(...).xp(v).cookingTime(t)`, ...).
  - Máquinas de mods: las máquinas de ítems de cada mod, por ejemplo el inscriber de AE2 (Top / Middle / Bottom, "Mode: press / inscribe"), el charger, la transformación y el entropy manipulator.
- **Ranuras:** solo se ven las casillas que usa la máquina; las ranuras con nombre llevan una etiqueta encima. Pon ítems reales de tu inventario y el resultado (se conservan la cantidad y los componentes) en Output; las máquinas con varios resultados muestran hasta 4 ranuras de salida. Todo se devuelve al cerrar la interfaz o cuando una ranura deja de usarse.
- **Campos de la derecha:** vacío = valor por defecto del esquema (no se escribe). Se convierten en métodos encadenados, por ejemplo `.time(v).energy(v)`, `.cookingTime(v)`, `.powerRequired(v)`. Los fluidos y químicos se escriben como `"id cantidad"` (varios separados por comas cuando la máquina admite una lista) y se escriben como en el ejemplo del mod: `Fluid.of('minecraft:water', 1000)` o `'500x mekanism:oxygen'`.
- **Interruptores** (con forma / sin forma, modo, explosión, ...): los botones encima de Save.
- **Save:** escribe la receta (los patrones con forma se recortan a las filas y columnas usadas) en `kubejs/server_scripts/generated_<espacio de nombres del resultado>.js` (para resultados que solo son fluido o químico, el espacio de nombres de ese fluido o químico). La interfaz y el chat muestran el resultado o lo que falta.

---

### Leer una máquina existente

1. Rellena la cuadrícula de una mesa Basic / Advanced / Elite / Ultimate (o Auto), un Ender Crafter o un Flux Crafter, o pon el ítem central en un Crafting Core y los ingredientes en sus pedestales.
2. Lleva el KubeJS Recipe Maker en la mano principal y el RESULTADO de la receta en la otra mano (se conservan la cantidad y los componentes, por ejemplo `'4x minecraft:stone'`).
3. Agachado + clic derecho al aire cambia entre Shaped / Shapeless (igual que el maker de Extended Crafting).
4. Haz clic derecho en la mesa / crafter / núcleo. La receta se escribe (en el servidor, así que también funciona en un servidor dedicado; solo operadores o el dueño en un jugador) en `kubejs/server_scripts/generated_<espacio de nombres del resultado>.js`, dentro de su bloque `ServerEvents.recipes(event => { ... })` (el archivo y el bloque se crean si faltan), y el chat muestra el archivo (clic para copiar la ruta). Ejecuta `/reload` para cargarla.

Mismas reglas que los exportadores Datapack / CraftTweaker de Extended Crafting:

- El tamaño de la cuadrícula da el tier.
- Las opciones `useTags` / `useDataComponents` de `config/extendedcrafting-common.toml` deciden si un ingrediente pasa a `'#tag'` o a `'ítem[componente=valor]'` (coincidencia parcial).
- Las recetas de flux reciben el ritmo de energía configurado.
- Cada receta recibe un id en el espacio de nombres `kubejs` (`kubejs:<mod>/<tipo>/<ítem>`, con `_2`, `_3`... si ya existe) y nunca se escribe dos veces una receta idéntica.

Ejemplo de lo que escribe:

```js
ServerEvents.recipes(event => {
  event.recipes.extendedcrafting.shaped_table('minecraft:beacon', [
    'AAAAA',
    'ABBBA',
    'ABCBA',
    'ABBBA',
    'AAAAA'
  ], {
    A: 'minecraft:obsidian',
    B: 'minecraft:glass',
    C: 'minecraft:nether_star'
  }).tier(2).id('kubejs:extendedcrafting/shaped_table/beacon')
  event.recipes.extendedcrafting.combination('minecraft:elytra', 'minecraft:phantom_membrane', [
    'minecraft:feather',
    'minecraft:feather'
  ]).id('kubejs:extendedcrafting/combination/elytra')
})
```

Para escribir las recetas a mano mira [Extended Crafting](#extendedcrafting) y la página de cada mod.

---


---

<a id="masterfulbotany"></a>


## Masterful Botany

Recetas del infusor de maná (placa de aglomeración de Alfheim) y del ritual de runas.

Las recetas de altar rúnico, pétalos, infusión de maná e intercambio élfico de Masterful Botany usan los tipos propios de Botania: escríbelas con la API de KubeJS de Botania Revived (`BotaniaEvents.server`).

**Mods necesarios:** Masterful Botany 1.0.x y Botania Revived.

**Carpeta:** `kubejs/server_scripts/`.

---

### Infusor de maná: `infuser`

`event.recipes.masterfulbotany.infuser(salida, [ingredientes][, maná])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.mana(n)` | Maná necesario. | `500000` |
| `.fromColor(color)` / `.fromColour(color)` | Color al empezar la infusión. | `0x0000FF` |
| `.toColor(color)` / `.toColour(color)` | Color al terminar. | `0x00FF00` |

```js
ServerEvents.recipes(event => {
  event.recipes.masterfulbotany.infuser('minecraft:netherite_ingot', [
    'botania:terrasteel_ingot', 'minecraft:netherite_scrap', 'minecraft:netherite_scrap', 'botania:pixie_dust'
  ], 750000)
    .fromColor(0x3D2B1F)   // color al empezar
    .toColor(0xFF9900)     // color al terminar

  event.recipes.masterfulbotany.infuser('2x minecraft:echo_shard', ['minecraft:amethyst_shard', 'masterfulbotany:alfsteel_nugget'])
    .mana(200000)
    .fromColour(0x6A0DAD)  // igual que .fromColor()
    .toColour(0x0A5F5F)    // igual que .toColor()
})
```

### Ritual de runas: `rune_ritual`

`event.recipes.masterfulbotany.rune_ritual(salidas, ítemCentral, [entradas][, runas, maná])`: las entradas se tiran alrededor del centro. `x` y `z` son desplazamientos en bloques desde el centro.

| Método | Descripción | Por defecto |
|---|---|---|
| `.rune(runa, x, z)` | Runa que tiene que estar en esa posición (no se gasta). | - |
| `.consumedRune(runa, x, z)` | Runa que se gasta. | - |
| `.runeRing(runa, x, z)` | Anillo de cuatro runas: `(x,z)`, `(-x,-z)`, `(z,x)`, `(-z,-x)` (por ejemplo `(3,0)`, `(-3,0)`, `(0,3)`, `(0,-3)`). | - |
| `.mana(n)` | Maná necesario. | `0` |
| `.ticks(n)` / `.time(n)` | Duración del ritual. | `200` |
| `.inputs([...])` | Reemplaza las entradas. | las de la firma |
| `.specialInput(id)` | Entrada especial registrada por Masterful Botany (por ejemplo `masterfulbotany:wandering_trader`). | ninguna |
| `.specialOutput(id)` | Salida especial (por ejemplo `masterfulbotany:mjoellnir`); con ella las salidas pueden ser una lista vacía. | ninguna |

```js
event.recipes.masterfulbotany.rune_ritual('minecraft:totem_of_undying', 'botania:rune_mana', [
  'minecraft:emerald_block', 'botania:life_essence', 'minecraft:gold_block'
])
  .rune('botania:rune_spring', 2, 0)
  .rune('botania:rune_summer', -2, 0)
  .rune('botania:rune_autumn', 0, 2)
  .consumedRune('botania:rune_winter', 0, -2)     // se gasta
  .mana(100000)
  .ticks(300)                                     // duración del ritual

// Varias salidas y un anillo de cuatro runas
event.recipes.masterfulbotany.rune_ritual(['minecraft:elytra', 'minecraft:phantom_membrane'], 'masterfulbotany:fimbultyr_tablet', ['minecraft:feather'])
  .runeRing('botania:rune_air', 3, 0)             // (3,0) (-3,0) (0,3) (0,-3)
  .rune('masterfulbotany:asgard_rune', 2, 2)
  .consumedRune('botania:rune_wrath', -2, -2)
  .mana(250000)
  .time(400)                                      // igual que .ticks()

// Entrada y salida especiales registradas por Masterful Botany
event.recipes.masterfulbotany.rune_ritual([], 'masterfulbotany:fimbultyr_tablet', ['minecraft:emerald'])
  .inputs(['minecraft:emerald', 'minecraft:diamond'])  // reemplaza las entradas
  .runeRing('botania:rune_greed', 2, 2)
  .specialInput('masterfulbotany:wandering_trader')
  .specialOutput('masterfulbotany:mjoellnir')
  .mana(500000)
```

---


---

<a id="mekanism-generators"></a>


## Mekanism Generators (combustibles de los reactores)

Mekanism tiene fijos los combustibles de sus reactores (fissile fuel -> nuclear waste en el reactor de fisión; deuterio + tritio / D-T fuel en el de fusión). KubeJS Infinity Extras añade dos tipos de receta para que los scripts puedan añadir más. Los dos se ven en JEI y en el tooltip de los químicos.

| Receta | Tipo creado | Dónde se ve en JEI |
|---|---|---|
| `event.recipes.mekanismgenerators.fission(residuo, combustible)` | `kjsinfinityextras:fission_fuel` | En la categoría Fission Reactor de Mekanism (una entrada por refrigerante). |
| `event.recipes.mekanismgenerators.fusion(combustible)` | `kjsinfinityextras:fusion_fuel` | En la categoría "Fusion Reactor Fuel", junto al D-T fuel de Mekanism. |

**Mods necesarios:** Mekanism y Mekanism Generators.

**Carpeta:** `kubejs/server_scripts/` (las recetas se recargan con `/reload`).

### Formatos de valores

- Químico de entrada: `'1x mekanism:plutonium'`, `'5x #some:chemical_tag'`.
- Químico de salida: `'2x mekanism:spent_nuclear_waste'`.
- Un químico sin `<n>x` vale 1000 mB.
- Los químicos tienen que existir ya (los de Mekanism o los de otro mod).

---

### Reactor de fisión: `fission`

`event.recipes.mekanismgenerators.fission(residuo, combustible)`

El tanque de combustible del reactor acepta el combustible. Quemar `<cantidad del combustible>` mB da `<cantidad del residuo>` mB de residuo, así que solo importa la proporción (`'2x'` de residuo por `'1x'` de combustible = 2 mB de residuo por mB quemado).

| Método | Descripción | Por defecto |
|---|---|---|
| `.heat(julios)` | Calor por mB quemado. Más calor hierve más refrigerante por mB y calienta el reactor más rápido. | la config `energyPerFissionFuel` de Mekanism (1 000 000 J, igual que el fissile fuel) |

```js
ServerEvents.recipes(event => {
  // 2 mB de residuo por mB quemado, con 2,5 veces el calor del fissile fuel
  event.recipes.mekanismgenerators.fission('2x mekanism:spent_nuclear_waste', '1x mekanism:plutonium')
    .heat(2500000)

  // Mismo calor que el fissile fuel, nuclear waste normal 1:1
  event.recipes.mekanismgenerators.fission('1x mekanism:nuclear_waste', '1x mekanism:uranium_hexafluoride')
})
```

Una receta para el propio fissile fuel reemplaza el comportamiento de Mekanism (las entradas del fissile fuel de Mekanism siguen en JEI):

```js
// La mitad de calor y polonio como residuo
event.recipes.mekanismgenerators.fission('1x mekanism:polonium', '1x mekanism:fissile_fuel').heat(500000)
```

---

### Reactor de fusión: `fusion`

`event.recipes.mekanismgenerators.fusion(combustible)`

El combustible entra por tubería directamente al reactor (como el D-T fuel). Las cantidades de los químicos no se usan en las recetas de fusión.

| Método | Descripción | Por defecto |
|---|---|---|
| `.energy(multiplicador)` | Calor del plasma por mB quemado; el D-T fuel vale 1. | `1` |
| `.secondFuel(químico)` | Combustible en pareja, como deuterio + tritio. El combustible va al tanque de deuterio del reactor y el segundo al de tritio; el reactor inyecta 1 mB de cada uno como 2 mB del combustible. Un combustible en pareja no se puede meter por tubería directamente; dale su propia receta `fusion()` para eso. | sin pareja |

```js
ServerEvents.recipes(event => {
  // Antimateria: 8 veces el calor del D-T fuel
  event.recipes.mekanismgenerators.fusion('mekanism:antimatter')
    .energy(8)

  // Pareja hidrógeno + litio, con la mitad de calor
  event.recipes.mekanismgenerators.fusion('mekanism:hydrogen')
    .secondFuel('mekanism:lithium')
    .energy(0.5)
})
```

---


---

<a id="isotopelogistics"></a>


## Mekanism: Isotope Logistics

Helpers para crear cápsulas de radioisótopos llenas y leerlas desde cualquier script.

El mod no tiene tipos de receta, ni registros de data pack, ni data maps: el Radiological Encapsulator, el Isotopic Phase Controller y la Chemical Reconstitution Chamber funcionan con CUALQUIER químico radiactivo de Mekanism (la radiactividad es un atributo del químico). Sus recetas propias son crafteos vanilla (`event.shaped` / `event.shapeless`) y una `mekanism:metallurgic_infusing` (añádela con `event.custom(...)` o con cualquier addon de KubeJS para Mekanism).

Lo que añade KubeJS Infinity Extras es el binding `IsotopeLogistics`: el contenido de las cápsulas son componentes de datos, así que no se puede escribir como un id de ítem normal.

**Mods necesarios:** Mekanism y Mekanism: Isotope Logistics (`nuclearentangloporter`).

**Carpeta:** cualquiera (`startup_scripts`, `server_scripts` o `client_scripts`); el binding está en todos los tipos de script.

### Formato de químicos

`'mekanism:polonium'` (1000 mB) o `'500x mekanism:polonium'`.

---

### Funciones de `IsotopeLogistics`

| Función | Devuelve |
|---|---|
| `IsotopeLogistics.capsule(químico)` | Cápsula activa llena con el químico (siempre llena: `capsuleCapacity()` mB). |
| `IsotopeLogistics.capsule(químico, phaseLocked)` | Con `true`, una cápsula phase-locked (estabilizada). |
| `IsotopeLogistics.capsuleCapacity()` | Capacidad de la cápsula en mB (otras cantidades se ajustan a ella). |
| `IsotopeLogistics.contents(stack)` | El `ChemicalStack` de dentro de una cápsula. |
| `IsotopeLogistics.radiation(stack)` | La radiación de una cápsula. |
| `IsotopeLogistics.isActive(stack)` | Si es una cápsula activa. |
| `IsotopeLogistics.isPhaseLocked(stack)` | Si es una cápsula phase-locked. |

#### Cápsulas como resultado de recetas (server_scripts)

Las cápsulas funcionan como resultado; como ingrediente solo se compara el ítem.

```js
ServerEvents.recipes(event => {
  // Cápsula de polonio llena y phase-locked como resultado de crafteo
  event.shaped(IsotopeLogistics.capsule('1000x mekanism:polonium', true), [
    'LPL',
    'PCP',
    'LPL'
  ], {
    L: '#c:ingots/lead',
    P: 'mekanism:pellet_polonium',
    C: 'nuclearentangloporter:empty_containment_capsule'
  })

  // Cápsula activa (sin phase-lock)
  event.shapeless(IsotopeLogistics.capsule('mekanism:plutonium'), [
    'nuclearentangloporter:empty_containment_capsule', 'mekanism:pellet_plutonium'
  ])
})
```

#### Leer cápsulas en el juego

```js
ItemEvents.rightClicked('nuclearentangloporter:active_radioisotope_capsule', event => {
  const stack = event.item
  const chemical = IsotopeLogistics.contents(stack)
  event.player.tell(`${chemical.amount} mB of ${chemical.chemical}, ` +
    `${IsotopeLogistics.radiation(stack)} Sv/h, phase locked: ${IsotopeLogistics.isPhaseLocked(stack)}`)
  // Activa o no, y capacidad máxima
  event.player.tell(`active: ${IsotopeLogistics.isActive(stack)}, capacity: ${IsotopeLogistics.capsuleCapacity()} mB`)
})
```

---


---

<a id="nuclearcraft"></a>


## NuclearCraft: Neoteric

Recetas para todos los tipos de receta de NuclearCraft (procesadores, reactor de fisión, reactor de fusión, intercambiador de calor, turbina, nuclear blast, cámaras de partículas y kugelblitz) con métodos encadenados, y registro de placas, varillas, engranajes, ítems radiactivos, disipadores de calor, enfriadores del acelerador, combustibles de fisión, fluidos y refrigerantes.

Todas las recetas hechas aquí son recetas reales de NuclearCraft y se ven en sus categorías de JEI (salvo `accelerator_coolant`, que NuclearCraft no muestra en JEI).

**Mods necesarios:** NuclearCraft: Neoteric (`nuclearcraft`). La radiación usa la librería Nuclear Radiation (`nr`), que NuclearCraft ya incluye.

| Parte | Carpeta |
|---|---|
| Registros (`NuclearcraftEvents.registry`, `StartupEvents.registry`, eventos propios de NuclearCraft) | `kubejs/startup_scripts/` (cambiar algo pide reiniciar el juego) |
| Recetas (`ServerEvents.recipes`) | `kubejs/server_scripts/` (se recargan con `/reload`) |

NuclearCraft ya trae su propio plugin de KubeJS y sus eventos siguen funcionando (`NuclearCraftEvents.registerFissionFuel`, `registerHeatSink`, `registerParticleSource`, solo en startup):

```js
NuclearCraftEvents.registerHeatSink(event => {
  event.register('iridium', 190, ['#nuclearcraft:moderators', 'osmium_heat_sink'])
})
```

---

### Radiación (todos los registros)

Todos los builders de esta página aceptan estos dos métodos:

| Método | Descripción | Por defecto |
|---|---|---|
| `.radioactive(true)` | Hace el contenido radiactivo con el isótopo por defecto `nr:pu_239` y 3.57e21 átomos (más o menos un ítem de isótopo Pu-239). | no radiactivo |
| `.radiation('nr:co_60', 1e18)` | Isótopo exacto y número de átomos. Llámalo varias veces para varios isótopos. | - |

Isótopos disponibles: `nr:u_233`, `u_234`, `u_235`, `u_238`, `pu_238` a `pu_242`, `am_241` a `am_243`, `cm_243` a `cm_247`, `bk_247`, `bk_248`, `cf_249` a `cf_252`, `th_230`, `th_232`, `np_236`, `np_237`, `co_60`, `cs_137`, `sr_90`, `i_131`, `ir_192`, `po_210` y más (mira `nuclear_radiation/isotopes`).

```js
NuclearcraftEvents.registry('plates', event => {
  event.create('plutonium_plate').radioactive(true)                 // isótopo por defecto
})
NuclearcraftEvents.registry('rods', event => {
  event.create('thorium_rod').radiation('nr:th_232', 5e22)          // isótopo y átomos exactos
})
```

---

### Registros: `NuclearcraftEvents.registry('<categoría>', event => { ... })`

Categorías: `plates`, `rods`, `gears`, `radioactive`, `heat_sinks` (alias `heats`), `coolers`, `fuels`, `fluids`, `coolants` (alias `refrigerants`).

#### Placas (`plates`)

Registra la placa con los tags `c:plates` y `c:plates/<material>` y genera una receta del pressurizer `#c:ingots/<material>` -> placa (solo se carga si ese tag de lingote tiene algo). Textura por defecto: la placa de hierro de NuclearCraft.

| Método | Descripción | Por defecto |
|---|---|---|
| `.material('hot_steel')` | Material (para los tags y el lingote). | se saca del id (`osmium_plate` -> `osmium`) |
| `.ingot('#c:ingots/steel')` | Otra entrada para la receta del pressurizer. | `#c:ingots/<material>` |
| `.recipeTime(ticks)` | Tiempo de la receta generada. | el de NuclearCraft |
| `.recipeEnergy(rf)` | Energía por tick de la receta generada. | el de NuclearCraft |
| `.noRecipe()` | No genera la receta del pressurizer. | con receta |
| `.texture('kubejs:item/...')` | Textura propia (método normal de KubeJS). | placa de hierro de NC |
| `.color(0, 0xC04020)` | Tinte de KubeJS. | - |
| `.displayName('...')` | Nombre en inglés. | generado |

```js
NuclearcraftEvents.registry('plates', event => {
  event.create('osmium_plate')                    // material 'osmium' sacado del id
  event.create('kubejs:hot_steel_plate')
    .material('hot_steel')
    .ingot('#c:ingots/steel')                     // otra entrada del pressurizer
    .recipeTime(300).recipeEnergy(80)
    .color(0, 0xC04020)                           // tinte de KubeJS
    .displayName('Hot Steel Plate')
  event.create('plutonium_plate').radioactive(true)
  event.create('silly_plate').noRecipe().texture('kubejs:item/silly_plate')
})
```

#### Varillas y engranajes (`rods`, `gears`)

NuclearCraft no tiene varillas ni engranajes propios. Se registran con los tags `c:rods(/x)` y `c:gears(/x)`, sin recetas. Aceptan `.material()`, `.texture()`, `.radioactive()` y `.radiation()`.

```js
NuclearcraftEvents.registry('rods', event => {
  event.create('thorium_rod').radiation('nr:th_232', 5e22).texture('kubejs:item/thorium_rod')
})
NuclearcraftEvents.registry('gears', event => {
  event.create('tough_alloy_gear').material('tough_alloy').texture('kubejs:item/tough_alloy_gear')
})
```

#### Ítems radiactivos y radiación de contenido existente (`radioactive`)

Los ítems creados aquí son radiactivos por defecto (isótopo por defecto). Además:

| Método del evento | Descripción |
|---|---|
| `event.bindItem(ítem o #tag, isótopo, átomos)` | Da radiación a un ítem que ya existe. |
| `event.bindBlock(bloque o #tag, isótopo, átomos)` | Da radiación a un bloque que ya existe. |
| `event.bindFluid(fluido, isótopo, átomos)` | Da radiación a un fluido que ya existe. |

```js
NuclearcraftEvents.registry('radioactive', event => {
  event.create('glowing_shard')                          // isótopo por defecto
  event.create('cobalt_source').radiation('nr:co_60', 1e18)
  event.bindItem('minecraft:glowstone_dust', 'nr:sr_90', 1e17)   // id o #tag
  event.bindBlock('#c:storage_blocks/osmium', 'nr:u_238', 1e24)
  event.bindFluid('minecraft:lava', 'nr:cs_137', 1e15)
})
```

#### Disipadores de calor de fisión (`heat_sinks` / `heats`)

Registra el bloque `nuclearcraft:<nombre>_heat_sink`, un disipador real de NuclearCraft (validación del reactor, fission designer y reglas de colocación en JEI).

Reglas con la sintaxis de NuclearCraft: `>N` al menos, `=N` exactamente, `<N` menos de, `-N` entre, `^N` en esquina, `a|b` uno u otro; los ids sin espacio de nombres son de `nuclearcraft`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.heat(n)` | Calor que disipa. | - |
| `.rules('regla', ...)` | Reglas de colocación (una o varias). | - |
| `.texture('kubejs:block/...')` | Textura propia. | disipador de hierro de NC |
| `.displayName('...')` | Nombre en inglés. | generado |
| `event.modify(nombre, def => ...)` | Cambia un disipador que ya existe (`def` es la definición de NuclearCraft, por ejemplo `def.heat(70)`). | - |
| `event.remove(nombre)` | Desactiva un disipador que ya existe. | - |

```js
NuclearcraftEvents.registry('heat_sinks', event => {
  event.create('osmium')
    .heat(170)
    .rules('fission_reactor_solid_fuel_cell', '#nuclearcraft:moderators>2')
    .texture('kubejs:block/osmium_heat_sink')
    .displayName('Osmium Heat Sink')
  event.create('radium').heat(200).rules('osmium_heat_sink').radioactive(true)
  event.create('cobalt').heat(120).rules('water_heat_sink').radiation('nr:co_60', 1e18)
  event.modify('water', def => def.heat(70))      // cambia un disipador de NuclearCraft
  event.remove('obsidian')                        // desactiva un disipador de NuclearCraft
})
```

#### Enfriadores del acelerador de partículas (`coolers`)

Un `CoolerBlock` real de NuclearCraft, usado por los aceleradores lineal y en anillo.

| Método | Descripción | Por defecto |
|---|---|---|
| `.cooling(n)` / `.heat(n)` | Enfriamiento por tick (son el mismo método). | - |
| `.rules('regla', ...)` | Reglas de colocación. | - |
| `.texture('kubejs:block/...')` | Textura propia. | enfriador de hierro de NC |

```js
NuclearcraftEvents.registry('coolers', event => {
  event.create('osmium_cooler')
    .cooling(150)                                 // enfriamiento por tick
    .rules('water_cooler', '#nuclearcraft:rf_amplifiers>2')
    .texture('kubejs:block/osmium_cooler')
  event.create('iron_cooler_x')
    .heat(90)                                     // igual que .cooling()
    .radioactive(true)
})
```

#### Combustibles de fisión (`fuels`)

`event.create(grupo, nombre)`. NuclearCraft crea `fuel_<grupo>_<nombre>` (y las variantes `_ox`, `_ni`, `_za`, `_tr`), los combustibles agotados y los fluidos fundidos. KubeJS Infinity Extras genera las recetas `nuclearcraft:fission_reactor` para que el combustible arda en el reactor.

| Método | Descripción | Por defecto |
|---|---|---|
| `.forgeEnergy(n)` / `.energy(n)` | Energía en RF/t. | - |
| `.heat(n)` | Calor en H/t. | - |
| `.criticality(n)` | Criticidad. | - |
| `.depletion(s)` | Duración en segundos (la receta del reactor dura `depletion * 20` ticks). | - |
| `.efficiency(n)` | Eficiencia. | - |
| `.isotopes(a, b)` | Los dos isótopos del combustible. | - |
| `.recipeModifiers(tiempo, potencia, radiación)` | Modificadores de las recetas generadas. | - |
| `.noRecipes()` | No genera las recetas del reactor de fisión. | con recetas |
| `event.modify(grupo, nombre, def => ...)` | Cambia un combustible que ya existe. | - |
| `event.remove(grupo, nombre)` | Quita un combustible que ya existe. | - |

```js
NuclearcraftEvents.registry('fuels', event => {
  event.create('osmium', 'leo-190')
    .forgeEnergy(300)      // RF/t
    .heat(70)              // H/t
    .criticality(90)
    .depletion(200)        // segundos
    .efficiency(110)
    .isotopes(190, 192)
    .radioactive(true)
  event.create('iridium', 'lei-192')
    .energy(260)           // igual que .forgeEnergy()
    .heat(60)
    .recipeModifiers(1.0, 1.2, 1.0) // tiempo, potencia, radiación
    .noRecipes()           // sin recetas del reactor
  event.modify('uranium', 'leu-235', def => def.heat(55))
  event.remove('mixed', 'mix-241')
})
```

#### Fluidos (`fluids`)

Fluidos con texturas de NuclearCraft.

| Método | Descripción | Por defecto |
|---|---|---|
| `.liquid()` | Textura de líquido. | sí |
| `.molten()` | Textura de metal fundido. | - |
| `.gas()` | Textura de gas. | - |
| `.steam()` | Textura de vapor. | - |
| `.color(0xRRGGBB)` | Color. | - |
| `.temperature(K)` | Temperatura en kelvin. | - |
| `.noBucket()` | Sin cubo (método normal de KubeJS). | con cubo |

```js
NuclearcraftEvents.registry('fluids', event => {
  event.create('molten_osmium').molten().color(0x8899AA)
  event.create('radon').gas().color(0x88FF88).radioactive(true)
  event.create('heavy_brine').color(0x3366AA).temperature(290).noBucket()
  event.create('salt_water').liquid().color(0x3355CC)  // textura de líquido (por defecto)
  event.create('dense_steam').steam()                  // textura de vapor
})
```

#### Refrigerantes (`coolants` / `refrigerants`)

Registra `kubejs:<nombre>` (frío) y `kubejs:hot_<nombre>` (caliente) y las recetas que pidas. Sin ningún método se hace una receta de fission boiling con calor 100.

| Método | Descripción | Por defecto |
|---|---|---|
| `.fissionHeat(calorNecesario)` | Receta `nuclearcraft:fission_boiling` (refrigerante del reactor de fisión). | `100` si no hay otra receta |
| `.fusionCooling(ritmo)` | Receta `nuclearcraft:fusion_coolant`. | - |
| `.acceleratorHeat(calorPorMb[, K])` | Receta `nuclearcraft:accelerator_coolant` (con temperatura mínima opcional). | - |
| `.heatExchanger(calor)` | Receta `nuclearcraft:heat_exchanger` (caliente -> frío). | - |
| `.amount(mB)` | mB por operación. | `10` |
| `.color(0xRRGGBB)` | Color del fluido frío. | - |
| `.hotColor(0xRRGGBB)` | Color del fluido caliente. | - |
| `.displayName('...')` | Nombre en inglés. | generado |
| `.coldFluid(id o #tag)` | Usa un fluido frío que ya existe en vez de registrar uno. | se registra |
| `.hotFluid(id)` | Usa un fluido caliente que ya existe (un id, no un tag; se comprueba al arrancar). | se registra |
| `.cold(f => ...)` | Ajusta el builder del fluido frío (métodos de la sección Fluidos). | - |
| `.hot(f => ...)` | Ajusta el builder del fluido caliente. | - |

```js
NuclearcraftEvents.registry('coolants', event => {
  event.create('cryo_gel')
    .displayName('Cryo Gel')
    .color(0x66CCFF).hotColor(0xFF7733)
    .fissionHeat(150).fusionCooling(2000).acceleratorHeat(600, 20).heatExchanger(120)
  event.create('lithium_coolant')
    .coldFluid('#c:molten_lithium')       // usa un fluido frío que ya existe (id o #tag)
    .displayName('Lithium Coolant')       // el fluido caliente (kubejs:hot_lithium_coolant) sí se registra
    .hotColor(0xFF5522)
    .fissionHeat(300).amount(20)
  event.create('helium_mix')
    .hotFluid('nuclearcraft:hot_helium')  // usa un fluido caliente que ya existe
    .acceleratorHeat(500)                 // sin temperatura mínima
    .hot(f => f.gas())                    // ajusta el fluido caliente
})
NuclearcraftEvents.registry('refrigerants', event => {
  event.create('freon').color(0xEEEEFF).fusionCooling(1500).cold(f => f.gas())
})
```

#### Tipos de builder en el registro normal de KubeJS

Ítems `nuclearcraft:plate`, `nuclearcraft:rod`, `nuclearcraft:gear`, `nuclearcraft:radioactive`; bloque `nuclearcraft:cooler`; fluido `nuclearcraft:fluid`. Tienen los mismos métodos que arriba.

```js
StartupEvents.registry('item', event => {
  event.create('lead_plate_x', 'nuclearcraft:plate').material('lead')
  event.create('uranium_chunk', 'nuclearcraft:radioactive').radiation('nr:u_238', 2e24)
})
StartupEvents.registry('block', event => {
  event.create('tin_cooler_x', 'nuclearcraft:cooler').cooling(120).rules('lapis_cooler>2')
})
StartupEvents.registry('fluid', event => {
  event.create('molten_lead_x', 'nuclearcraft:fluid').molten().color(0x404060)
})
```

---

### Recetas (server_scripts)

Todas van dentro de `ServerEvents.recipes(event => { ... })`. Quitar recetas de NuclearCraft funciona como siempre:

```js
event.remove({ type: 'nuclearcraft:rock_crusher' })
```

#### Procesadores

Tipos: `alloy_smelter`, `analyzer`, `assembler`, `centrifuge`, `chemical_reactor`, `crystallizer`, `decay_hastener`, `electrolyzer`, `extractor`, `fluid_enricher`, `fluid_infuser`, `fuel_reprocessor`, `gas_scrubber`, `ingot_former`, `irradiator`, `isotope_separator`, `leacher`, `manufactory`, `melter`, `msr_controller`, `pressurizer`, `pump`, `rock_crusher`, `steam_turbine`, `subatomic_liquifier`, `supercooler` (y cualquier otro procesador universal de NuclearCraft).

`event.recipes.nuclearcraft.<tipo>(salidas, entradas[, tiempo[, energía]])`

- `salidas` / `entradas`: un valor o una lista que mezcla ítems y fluidos.
- Ítems: `'minecraft:iron_ingot'`, `'2x #c:dusts/copper'`, `Item.of('minecraft:diamond', 2)`.
- Fluidos: `Fluid.of('minecraft:water', 250)`, `Fluid.sizedIngredientOf('#c:steam', 100)` (tag de fluido).
- También vale la forma de 6 argumentos de NuclearCraft: `event.recipes.nuclearcraft.<tipo>(entradasÍtem, entradasFluido, salidasÍtem, salidasFluido, tiempo, energía)`.

| Método | Descripción | Por defecto |
|---|---|---|
| `.time(ticks)` | Tiempo de proceso (alias `processTime`). | `200` |
| `.energy(rf)` | Energía por tick (alias `energyPerTick`). | `50` |
| `.itemInputs(...)` | Reemplaza las entradas de ítems (alias `itemInput`, `items`). | de la firma |
| `.fluid(...)` / `.fluidInputs(...)` | Reemplaza las entradas de fluidos (alias `fluidInput`, `fluids`). | de la firma |
| `.itemOutputs(...)` | Reemplaza las salidas de ítems (alias `itemOutput`). | de la firma |
| `.fluidOutputs(...)` | Reemplaza las salidas de fluidos (alias `fluidOutput`). | de la firma |
| `.extraOutput(ítem)` | Añade una salida de ítem más (no reemplaza). | - |
| `.extraFluidOutput(fluido)` | Añade una salida de fluido más. | - |
| `.extraInput(ítem)` | Añade una entrada de ítem más. | - |
| `.extraFluid(fluido)` | Añade una entrada de fluido más. | - |

```js
event.recipes.nuclearcraft.alloy_smelter('4x minecraft:copper_ingot', ['3x #c:ingots/tin', 'minecraft:iron_ingot']).time(300).energy(60)
event.recipes.nuclearcraft.centrifuge([Fluid.of('minecraft:water', 800), Fluid.of('nuclearcraft:oxygen', 200)], Fluid.of('nuclearcraft:heavy_water', 1000)).energy(90)
event.recipes.nuclearcraft.crystallizer('2x minecraft:redstone', Fluid.of('minecraft:lava', 500))
event.recipes.nuclearcraft.extractor(['nuclearcraft:cocoa_solids', Fluid.of('nuclearcraft:cocoa_butter', 90)], 'minecraft:cocoa_beans')
event.recipes.nuclearcraft.fluid_infuser('minecraft:wet_sponge', ['minecraft:sponge', Fluid.of('minecraft:water', 1000)]).energy(60)
event.recipes.nuclearcraft.isotope_separator(['nuclearcraft:uranium_235', '8x nuclearcraft:uranium_238'], '9x #c:ingots/uranium').time(400)
event.recipes.nuclearcraft.manufactory('4x minecraft:stick', '#minecraft:planks').time(100).energy(20)
event.recipes.nuclearcraft.pressurizer('kubejs:osmium_plate', '#c:ingots/osmium')

// Opciones puestas más tarde en la cadena; .extraOutput añade en vez de reemplazar
event.recipes.nuclearcraft.melter([], 'minecraft:obsidian').fluidOutputs(Fluid.of('minecraft:lava', 250)).extraOutput('minecraft:cobblestone').time(400)

// Reemplazar entradas y salidas con métodos
event.recipes.nuclearcraft.assembler([], [])
  .itemInputs(['2x #c:ingots/copper', 'minecraft:quartz'])   // entradas de ítems
  .extraInput('#c:dusts/redstone')                           // una entrada de ítem más
  .itemOutputs('nuclearcraft:basic_processor')               // salidas de ítems
  .energy(75)

event.recipes.nuclearcraft.chemical_reactor([], [])
  .fluidInputs(Fluid.of('nuclearcraft:ammonia', 350))        // entradas de fluidos
  .extraFluid(Fluid.of('nuclearcraft:oxygen', 650))          // una entrada de fluido más
  .fluidOutputs(Fluid.of('nuclearcraft:nitric_oxide', 500))  // salidas de fluidos
  .extraFluidOutput(Fluid.of('minecraft:water', 250))        // una salida de fluido más
  .time(100)

event.recipes.nuclearcraft.leacher(Fluid.of('nuclearcraft:aluminum_slurry', 1000), '#c:ores/aluminum')
  .fluid(Fluid.of('nuclearcraft:aqua_regia_acid', 250))      // igual que .fluidInputs()
```

#### Reactor de fisión: `fission_reactor`

`event.recipes.nuclearcraft.fission_reactor(salida, entrada)`

| Método | Descripción | Por defecto |
|---|---|---|
| `.time(ticks)` | Tiempo (alias `processTime`). | `4800` |
| `.power(rf)` / `.energy(rf)` | Potencia en RF/t. | `240` |
| `.heat(h)` | Calor. | `50` |

```js
event.recipes.nuclearcraft.fission_reactor('nuclearcraft:depleted_fuel_uranium_leu_235', 'nuclearcraft:fuel_uranium_leu_235').time(4800).power(240).heat(50)
```

#### Refrigerante del reactor de fisión: `fission_boiling`

`event.recipes.nuclearcraft.fission_boiling(fluidoSalida, fluidoEntrada)`

| Método | Descripción | Por defecto |
|---|---|---|
| `.heat(n)` | Calor necesario (alias `heatRequired`). | `100` |

```js
event.recipes.nuclearcraft.fission_boiling(Fluid.of('nuclearcraft:hot_helium', 10), Fluid.of('nuclearcraft:helium', 10)).heat(400)
```

#### Reactor de fusión: `fusion_reactor`

`event.recipes.nuclearcraft.fusion_reactor(salidas, entradaA, entradaB)`

| Método | Descripción | Por defecto |
|---|---|---|
| `.energy(n)` | Energía. | `100000` |
| `.temperature(K)` | Temperatura óptima (alias `optimalTemperature`, `heat`). | `1e9` |
| `.time(ticks)` | Tiempo. | `200` |
| `.inputA(fluido)` / `.inputB(fluido)` / `.outputs([...])` | Cambian las entradas y salidas de la firma. | de la firma |

```js
event.recipes.nuclearcraft.fusion_reactor([Fluid.of('nuclearcraft:helium', 1000)], Fluid.of('nuclearcraft:deuterium', 1000), Fluid.of('nuclearcraft:tritium', 1000))
  .energy(352000).temperature(6.4e8).time(200)

// Entradas y salidas cambiadas con métodos
event.recipes.nuclearcraft.fusion_reactor([], Fluid.of('nuclearcraft:hydrogen', 1000), Fluid.of('nuclearcraft:hydrogen', 1000))
  .inputA(Fluid.of('nuclearcraft:deuterium', 1000))   // primera entrada
  .inputB(Fluid.of('nuclearcraft:deuterium', 1000))   // segunda entrada
  .outputs([Fluid.of('nuclearcraft:helium_3', 1000)]) // salidas
```

#### Refrigerante del reactor de fusión: `fusion_coolant`

`event.recipes.nuclearcraft.fusion_coolant(fluidoSalida, fluidoEntrada)`

| Método | Descripción | Por defecto |
|---|---|---|
| `.cooling(n)` | Ritmo de enfriamiento (alias `coolingRate`, `coolant`). | `1000` |

```js
event.recipes.nuclearcraft.fusion_coolant(Fluid.of('nuclearcraft:nitrogen', 10), Fluid.of('nuclearcraft:liquid_nitrogen', 10)).cooling(1800)
```

#### Intercambiador de calor: `heat_exchanger`

`event.recipes.nuclearcraft.heat_exchanger(fluidoSalida, fluidoEntrada)` con `.heat(n)` (por defecto `100`).

```js
event.recipes.nuclearcraft.heat_exchanger(Fluid.of('minecraft:water', 10), Fluid.of('nuclearcraft:exhaust_steam', 10)).heat(100)
```

#### Turbina: `turbine`

`event.recipes.nuclearcraft.turbine(fluidoSalida, fluidoEntrada)` con `.power(n)` (modificador de potencia, alias `powerModifier`; por defecto `1.0`).

```js
event.recipes.nuclearcraft.turbine(Fluid.of('nuclearcraft:low_pressure_steam', 10), Fluid.of('nuclearcraft:high_pressure_steam', 10)).power(1.2)
```

#### Nuclear blast (conversiones de la bomba): `nuclear_blast`

`event.recipes.nuclearcraft.nuclear_blast(salida, entrada)` con `.chance(0..1)` (por defecto `1`).

```js
event.recipes.nuclearcraft.nuclear_blast('minecraft:diamond_block', '#c:storage_blocks/coal').chance(0.25)
```

#### Cámaras de partículas: `decay_chamber`, `target_chamber`, `collision_chamber`

- `event.recipes.nuclearcraft.decay_chamber()`
- `event.recipes.nuclearcraft.target_chamber()` o `event.recipes.nuclearcraft.target_chamber(salidas, entradas)` con ítems y fluidos como en los procesadores (también acepta `.itemInputs()`, `.itemOutputs()`, etc.).
- `event.recipes.nuclearcraft.collision_chamber()`: un `.species()` por cada partícula que choca.

Una receta sin ningún `.species()` se marca como error en el log del servidor de KubeJS.

| Método | Descripción | Por defecto |
|---|---|---|
| `.species(id, cantidad)` | Añade una partícula de entrada. En decay y target hay una sola entrada: repetirlo añade otra especie aceptada. En collision cada llamada es una entrada más. | cantidad `1` |
| `.minEnergy(keV)` | Energía mínima de la última `.species()`. | - |
| `.maxEnergy(keV)` | Energía máxima de la última `.species()`. | - |
| `.minFocus(f)` | Foco mínimo de la última `.species()`. | - |
| `.particle(id, cantidad)` | Añade una partícula de salida. | foco `1.0` |
| `.focus(f)` | Foco de la última `.particle()`. | `1.0` |
| `.particleEnergy(keV)` | Energía de la última `.particle()`. | - |
| `.crossSection(n)` | Sección eficaz. | `1.0` |
| `.releasedEnergy(keV)` / `.releasedEnergyKev(keV)` | Energía liberada. | `0` |
| `.priority(n)` | Prioridad de la receta. | `0` |
| `.orderedInputs(bool)` | Si las entradas tienen que ir en orden (collision). | `false` |

```js
event.recipes.nuclearcraft.decay_chamber()
  .species('nuclearcraft:pion_plus', 1).minFocus(1.0)
  .particle('nuclearcraft:antimuon', 1).focus(1.0)
  .particle('nuclearcraft:muon_neutrino', 1).focus(1.0)
  .crossSection(0.99)
  .releasedEnergy(34000)

event.recipes.nuclearcraft.target_chamber('minecraft:gold_ingot', '#c:ingots/lead')
  .species('nuclearcraft:proton', 1000000).minEnergy(1000).maxEnergy(20000).minFocus(1.0)
  .particle('nuclearcraft:neutron', 1).focus(1.0)
  .crossSection(0.3)
  .releasedEnergy(500)

event.recipes.nuclearcraft.target_chamber()
  .itemInputs('#c:ingots/aluminum')
  .itemOutputs('nuclearcraft:silicon_gem')
  .species('nuclearcraft:alpha', 2500000).minEnergy(12000).maxEnergy(17500).minFocus(1.0)
  .particle('nuclearcraft:positron', 1)
  .particle('nuclearcraft:neutron', 1)
  .crossSection(0.4)
  .releasedEnergy(568)
  .priority(1)

event.recipes.nuclearcraft.collision_chamber()
  .species('nuclearcraft:proton', 1).minEnergy(1000).maxEnergy(10000).minFocus(1.0)
  .species('nuclearcraft:neutron', 1).minEnergy(1000).maxEnergy(10000).minFocus(1.0)
  .particle('nuclearcraft:deuteron', 1).focus(1.0).particleEnergy(2000) // energía de la partícula de salida
  .particle('nuclearcraft:photon', 1)
  .crossSection(0.5)
  .releasedEnergyKev(2200)               // igual que .releasedEnergy()
  .orderedInputs(false)
```

#### Refrigerante del acelerador: `accelerator_coolant`

`event.recipes.nuclearcraft.accelerator_coolant(fluidoSalida, fluidoEntrada)`

| Método | Descripción | Por defecto |
|---|---|---|
| `.heat(n)` | Calor por mB (alias `heatPerMb`). | `1000` |
| `.minTemperature(K)` | Temperatura mínima (alias `minimumTemperature`). | sin mínimo |

```js
event.recipes.nuclearcraft.accelerator_coolant(Fluid.of('nuclearcraft:nitrogen', 1), Fluid.of('nuclearcraft:liquid_nitrogen', 1))
  .heat(800)
  .minTemperature(77)
```

#### Cámara kugelblitz: `kugelblitz_chamber`

`event.recipes.nuclearcraft.kugelblitz_chamber(salida, entrada)`

| Método | Descripción | Por defecto |
|---|---|---|
| `.timeModifier(n)` | Modificador de tiempo. | `1.0` |
| `.powerModifier(n)` | Modificador de potencia. | `1.0` |

```js
event.recipes.nuclearcraft.kugelblitz_chamber('minecraft:ender_eye', 'minecraft:ender_pearl')
  .timeModifier(2.0)
  .powerModifier(1.5)
```

#### Hornos vanilla

Las carpetas `smelting` y `blasting` de NuclearCraft son recetas vanilla normales:

```js
event.smelting('nuclearcraft:lead_ingot', '#c:dusts/lead')
event.blasting('nuclearcraft:lead_ingot', '#c:dusts/lead')
```

#### Recetas para el contenido registrado

```js
// Las placas con lingote reciben su receta del pressurizer sola; las demás se añaden a mano
event.recipes.nuclearcraft.pressurizer('kubejs:plutonium_plate', '4x nuclearcraft:plutonium_239').time(300)
// Disipadores (espacio de nombres nuclearcraft) y enfriadores: un marco vacío relleno en el assembler
event.recipes.nuclearcraft.assembler('nuclearcraft:osmium_heat_sink', ['nuclearcraft:empty_heat_sink', '4x #c:dusts/osmium'])
event.recipes.nuclearcraft.assembler('kubejs:osmium_cooler', ['nuclearcraft:empty_cooler', '4x #c:dusts/osmium'])
// Combustible LEO-190 de osmio y sus variantes
event.recipes.nuclearcraft.assembler('3x nuclearcraft:fuel_osmium_leo_190', ['8x #c:ingots/osmium', 'nuclearcraft:plutonium_239'])
event.recipes.nuclearcraft.fluid_infuser('nuclearcraft:fuel_osmium_leo_190_ox', ['nuclearcraft:fuel_osmium_leo_190', Fluid.of('nuclearcraft:oxygen', 100)]).energy(60)
event.recipes.nuclearcraft.msr_controller('nuclearcraft:depleted_fuel_osmium_leo_190_tr', 'nuclearcraft:fuel_osmium_leo_190_tr').energy(0)
```

---


---

<a id="twilightforest"></a>


## The Twilight Forest

Recetas de Twilight Forest (mesa de descrafteo, secadero, herrería sin plantilla, reparación de cetros, modificadores del equipo de viajero y recetas especiales), un activador propio del portal y los data maps del mod (Crumble Horn, Transformation Powder, Ominous Fire y colores de los mapas).

**Mods necesarios:** The Twilight Forest (`twilightforest`).

| Parte | Carpeta |
|---|---|
| Recetas, activador del portal y data maps | `kubejs/server_scripts/` (todo se recarga con `/reload`) |
| Página de información en JEI (opcional) | `kubejs/client_scripts/` |

Nada va en `startup_scripts`.

### Formatos de valores

| Valor | Formato |
|---|---|
| Ítem de entrada | `'minecraft:arrow'`, `'#c:gems/emerald'` |
| Ítem de salida | `'twilightforest:beef_jerky'`, `'2x minecraft:leather'`, `Item.of('minecraft:leather', 2)` |
| Bloque / mob | `'minecraft:stone'`, `'#minecraft:logs'`, `'minecraft:pig'`, `'#minecraft:skeletons'` |

Quitar recetas del mod funciona como siempre:

```js
event.remove({ type: 'twilightforest:drying', output: 'twilightforest:monster_jerky' })
event.remove('twilightforest:uncrafting/written_book')
```

---

### Activador del portal: `portal_activator`

Por defecto el portal se enciende tirando un diamante (tag `#c:gems/diamond`) a un estanque de agua de 2x2 (o más) rodeado de flores o plantas. `event.recipes.twilightforest.portal_activator(ítem)` REEMPLAZA el activador por ese ítem o tag (el tag de ítems `twilightforest:portal/activator` se vuelve a enlazar después de cargar los datos). Varias llamadas se suman.

| Método | Descripción | Por defecto |
|---|---|---|
| `.keepDefault()` | Mantiene los activadores actuales (diamantes) y añade este. | reemplaza |

```js
ServerEvents.recipes(event => {
  event.recipes.twilightforest.portal_activator('minecraft:emerald')
  event.recipes.twilightforest.portal_activator('#c:gems/amethyst').keepDefault()
})
```

Alternativa con tags (usa una forma o la otra; las recetas `portal_activator()` ganan porque se aplican al final):

```js
ServerEvents.tags('item', event => {
  event.removeAll('twilightforest:portal/activator')
  event.add('twilightforest:portal/activator', 'minecraft:emerald')
})
```

Twilight Forest no tiene página de JEI para el portal. Esto añade una página de información al activador que haya (se lee del tag, así que sigue los cambios de `portal_activator()` o de los tags):

```js
// kubejs/client_scripts/twilightforest_jei.js
RecipeViewerEvents.addInformation('item', event => {
  event.add('#twilightforest:portal/activator', [
    'Throw this item into a 2x2 (or larger) pool of water surrounded by flowers or other small plants to open a portal to the Twilight Forest.'
  ])
})
```

---

### Mesa de descrafteo: `uncrafting`

`event.recipes.twilightforest.uncrafting([patrón], { A: 'ítem' }, entrada)`: lo que devuelve la Uncrafting Table (patrón + mapa, el resultado) para `entrada`; el ítem no necesita receta de crafteo. Se ve en la categoría "Uncrafting" de JEI de Twilight Forest.

| Método | Descripción | Por defecto |
|---|---|---|
| `.inputCount(n)` / `.count(n)` | Ítems necesarios. | `1` |
| `.cost(n)` / `.xp(n)` | Niveles de experiencia (`-1` = los calcula la mesa). | `-1` |

```js
event.recipes.twilightforest.uncrafting([
  'AAA',
  'A A',
  'AAA'
], {
  A: 'minecraft:arrow'
}, 'minecraft:tipped_arrow')
  .inputCount(8)
  .cost(4)
event.recipes.twilightforest.uncrafting(['GGG', 'GAG', 'GGG'], {
  G: 'minecraft:gold_block',
  A: 'minecraft:apple'
}, 'minecraft:enchanted_golden_apple')
  .xp(10)                                 // igual que .cost()
event.recipes.twilightforest.uncrafting(['T'], { T: 'twilightforest:torchberries' }, 'twilightforest:charm_of_life_1')
  .count(2)                               // igual que .inputCount()
```

El descrafteo también se controla con tags de ítems (`ServerEvents.tags`): `twilightforest:banned_uncraftables`, `twilightforest:banned_uncrafting_ingredients` y `twilightforest:uncrafting_ignores_cost`.

### Secadero: `drying`

`event.recipes.twilightforest.drying(resultado, entrada[, tiempo])`

| Método | Descripción | Por defecto |
|---|---|---|
| `.dryingTime(ticks)` / `.filterTime(ticks)` / `.time(ticks)` | Tiempo de secado. | `6000` (5 minutos) |

```js
event.recipes.twilightforest.drying('minecraft:leather', 'minecraft:rotten_flesh')
event.recipes.twilightforest.drying('2x minecraft:dried_kelp', 'minecraft:kelp', 1200)
event.recipes.twilightforest.drying('twilightforest:arctic_fur', '#minecraft:wool').dryingTime(2400)
event.recipes.twilightforest.drying('minecraft:paper', 'minecraft:sugar_cane').time(3000) // alias
```

### Herrería sin plantilla: `no_template_smithing`

`event.recipes.twilightforest.no_template_smithing(base, añadido)`: el resultado es el ítem base con componentes de datos extra (así se aplica la Emperor's Cloth). La base no puede tener ya esos componentes.

| Método | Descripción |
|---|---|
| `.component(tipo[, valor])` | Añade un componente de datos (repetible; sin valor = componente vacío). |

También existe `.additionalData(...)`, que recibe el mapa de componentes entero como objeto; usa mejor `.component()`.

```js
event.recipes.twilightforest.no_template_smithing('#minecraft:swords', 'minecraft:nether_star')
  .component('minecraft:enchantment_glint_override', true)
  .component('minecraft:rarity', 'epic')
event.recipes.twilightforest.no_template_smithing('#c:armors', 'twilightforest:emperors_cloth')
  .component('twilightforest:emperors_cloth')
```

### Reparación de cetros: `scepter_repair`

`event.recipes.twilightforest.scepter_repair(cetro, ingredientesDeReparación, durabilidad)`

- Un solo ingrediente: pon cuantos quieras junto al cetro; cada uno repara `durabilidad`.
- Varios ingredientes: hacen falta todos una vez (sin forma) y reparan `durabilidad` en total.

| Método | Descripción | Por defecto |
|---|---|---|
| `.addRepairIngredient(ítem)` | Añade un ingrediente más. | - |
| `.category('misc' \| 'building' \| 'redstone' \| 'equipment')` | Categoría del libro de recetas. | `misc` |
| `.equipmentCategory()` / `.buildingCategory()` / `.redstoneCategory()` | Atajos de `.category(...)`. | - |

```js
event.recipes.twilightforest.scepter_repair('twilightforest:lifedrain_scepter', 'minecraft:fermented_spider_eye', 20)
  .category('equipment')
event.recipes.twilightforest.scepter_repair('twilightforest:twilight_scepter', ['twilightforest:torchberries', 'minecraft:ender_pearl'], 50)
  .addRepairIngredient('#c:gems/diamond')
  .equipmentCategory()
event.recipes.twilightforest.scepter_repair('twilightforest:zombie_scepter', 'minecraft:rotten_flesh', 10)
  .buildingCategory()
event.recipes.twilightforest.scepter_repair('twilightforest:fortification_scepter', 'minecraft:shulker_shell', 25)
  .redstoneCategory()
```

### Modificadores del equipo de viajero

El patrón o los ingredientes tienen que llevar el ítem de viajero (botas, chaleco, gafas...) que recibe el modificador. Ids de modificador: `twilightforest:auto_repair`, `double_jump`, `high_jump`, `step_up`, `water_walk`, `swift_swim`, `stealth`, `haste`, `zoom`, ... (registro de data pack `twilightforest:travellers_modifiers`).

#### `travellers_gear_modifier_shaped_recipe`

`event.recipes.twilightforest.travellers_gear_modifier_shaped_recipe(modificador, [patrón], { A: 'ítem' })`

| Método | Descripción | Por defecto |
|---|---|---|
| `.rotated()` / `.isRotated(bool)` | Marca una copia girada de otra receta del mismo modificador. | `false` |

```js
event.recipes.twilightforest.travellers_gear_modifier_shaped_recipe('twilightforest:auto_repair', [
  ' E ',
  'ITI',
  ' E '
], {
  E: 'minecraft:experience_bottle',
  I: 'twilightforest:ironwood_ingot',
  T: 'twilightforest:travellers_boots'
})
event.recipes.twilightforest.travellers_gear_modifier_shaped_recipe('twilightforest:auto_repair', ['IEI', ' T ', 'IEI'], {
  E: 'minecraft:experience_bottle',
  I: 'twilightforest:ironwood_ingot',
  T: 'twilightforest:travellers_boots'
}).rotated()
event.recipes.twilightforest.travellers_gear_modifier_shaped_recipe('twilightforest:high_jump', ['FTF'], {
  F: 'minecraft:rabbit_foot',
  T: 'twilightforest:travellers_boots'
}).isRotated(false)                       // igual que no poner .rotated()
```

#### `travellers_gear_modifier_shapeless_recipe`

`event.recipes.twilightforest.travellers_gear_modifier_shapeless_recipe(modificador, [ingredientes])`

| Método | Descripción |
|---|---|
| `.addIngredient(ítem)` | Añade un ingrediente más. |

```js
event.recipes.twilightforest.travellers_gear_modifier_shapeless_recipe('twilightforest:swift_swim', [
  'twilightforest:travellers_vest',
  'minecraft:prismarine_crystals',
  'minecraft:nautilus_shell'
]).addIngredient('twilightforest:naga_scale')
```

### Recetas especiales (sin argumentos)

`casket_repair_recipe`, `emperors_cloth_recipe`, `essence_repair_recipe`, `magic_map_cloning_recipe`, `maze_map_cloning_recipe`, `moonworm_queen_repair_recipe`, `travellers_vest_gloves_merge_recipe`. Sirven para volver a añadir una después de quitarla. Aceptan `.category(...)` y sus atajos.

```js
event.remove({ type: 'twilightforest:magic_map_cloning_recipe' })
event.recipes.twilightforest.magic_map_cloning_recipe().id('kubejs:magic_map_cloning')
```

---

### Data maps (server_scripts)

Lo que muestran las categorías de JEI Crumble Horn, Transformation Powder y Ominous Fire. Las entradas se combinan con las del mod: `add()` sobrescribe una entrada y `remove()` la borra (también las del mod). A la izquierda van ids o tags (`'#...'`).

| Evento | Métodos |
|---|---|
| `TwilightForestEvents.crumbleHorn` | `add(bloque, resultado[, probabilidad])` (probabilidad 0..1, por defecto `0.2`; resultado `'minecraft:air'` rompe el bloque), `remove(bloque)` |
| `TwilightForestEvents.transformationPowder` | `add(mob, resultado)`, `addReversible(a, b)` (las dos direcciones), `remove(mob)` |
| `TwilightForestEvents.ominousFire` | `add(mob, resultado)` (Exanimate Essence sobre un mob), `remove(mob)` |
| `TwilightForestEvents.oreMapColor` | `add(bloque, color)` (id de color de mapa 1-63 o un bloque cuyo color de mapa se usa), `remove(bloque)` |
| `TwilightForestEvents.magicMapColor` | `add(bioma, color[, brillo])` (brillo 0-3, por defecto `1`), `remove(bioma)` |

```js
// Crumble Horn
TwilightForestEvents.crumbleHorn(event => {
  event.add('minecraft:stone_bricks', 'minecraft:cracked_stone_bricks', 0.3)
  event.add('#minecraft:planks', 'minecraft:air', 0.05)   // aire = rompe el bloque
  event.add('minecraft:sandstone', 'minecraft:sand')      // probabilidad por defecto 0.2
  event.remove('minecraft:cobblestone')
})

// Transformation Powder
TwilightForestEvents.transformationPowder(event => {
  event.add('minecraft:sheep', 'twilightforest:bighorn_sheep')
  event.addReversible('minecraft:rabbit', 'twilightforest:dwarf_rabbit') // las dos direcciones
  event.remove('minecraft:bat')
})

// Ominous Fire
TwilightForestEvents.ominousFire(event => {
  event.add('minecraft:zombie', 'minecraft:husk')
  event.remove('minecraft:villager')
})

// Colores del Ore Map
TwilightForestEvents.oreMapColor(event => {
  event.add('#c:ores/tin', 'minecraft:light_gray_wool')   // color de mapa de ese bloque
  event.add('#c:ores/silver', 22)                         // id de color de mapa
  event.remove('#minecraft:coal_ores')
})

// Colores del Magic Map
TwilightForestEvents.magicMapColor(event => {
  event.add('twilightforest:enchanted_forest', 'minecraft:purple_wool', 2) // con brillo
  event.add('twilightforest:clearing', 'minecraft:lime_wool')
  event.remove('twilightforest:dark_forest')
})
```

---


---

<a id="trades-portals"></a>


## Tradeos y portal del Nether (vanilla)

Tradeos nuevos de aldeanos por profesión y del comerciante ambulante (todos en un mismo evento si quieres), quitar tradeos, y cambiar con qué se enciende el portal del Nether. No hace falta ningún otro mod.

| Parte | Carpeta |
|---|---|
| Tradeos (`TradeEvents`) | `kubejs/server_scripts/` |
| Portal del Nether (`PortalEvents.nether`) | `kubejs/startup_scripts/` |

---

### Tradeos (server_scripts)

NeoForge reconstruye las tablas de tradeos en cada carga de datos del servidor (al abrir el mundo y con `/reload`) y estos eventos se ejecutan mientras tanto, así que `/reload` aplica los cambios sin duplicar tradeos. Los aldeanos conservan las ofertas que ya tienen; los niveles nuevos y los aldeanos / comerciantes nuevos usan las tablas nuevas.

Niveles: 1 novato, 2 aprendiz, 3 oficial, 4 experto, 5 maestro.

#### Métodos de un tradeo

`event.add(nivel, precio, resultado)` devuelve el tradeo, con:

| Método | Descripción | Por defecto |
|---|---|---|
| `.secondInput(ítem)` | Segundo ítem que da el jugador. | ninguno |
| `.maxUses(n)` | Usos antes de reponerse. | `12` |
| `.xp(n)` | Experiencia del aldeano por uso. | `1` |
| `.priceMultiplier(n)` | Efecto de la demanda y la reputación en el precio. | `0.05` |
| `.profession(...ids)` | Aldeanos que lo venden (vanilla o de mods); solo en `TradeEvents.villager('villager', ...)`. | todas las profesiones |
| `.wanderingTrader(bool)` | `true`: solo lo venden los comerciantes ambulantes (se ignoran el nivel y `.profession()`). | `false` |
| `.rare()` | Reserva rara del comerciante ambulante (un tradeo raro por comerciante). | reserva normal |

#### Todos los tradeos juntos: `TradeEvents.villager('villager', ...)`

Cada tradeo dice quién lo vende.

```js
TradeEvents.villager('villager', event => {
  event.add(2, '2x minecraft:emerald', 'minecraft:golden_carrot')   // nivel, precio, resultado
    .secondInput('minecraft:carrot')     // segundo ítem que da el jugador
    .maxUses(12)                         // usos antes de reponerse
    .xp(5)                               // experiencia del aldeano por uso
    .priceMultiplier(0.05)               // efecto de demanda / reputación
    .profession('minecraft:farmer')

  event.add(3, '8x minecraft:emerald', 'minecraft:name_tag')
    .profession('minecraft:librarian', 'minecraft:cartographer')

  event.add(5, '64x minecraft:emerald', 'minecraft:nether_star')   // todas las profesiones
    .maxUses(1)
    .xp(30)

  event.add(1, '5x minecraft:emerald', 'minecraft:diamond')
    .maxUses(3)
    .wanderingTrader(true)
    .rare()                              // reserva rara del comerciante ambulante

  event.add(1, 'minecraft:emerald', '4x minecraft:glow_berries')
    .wanderingTrader(true)
})
```

#### Una profesión: `TradeEvents.villager('<profesión>', ...)`

Funciona con cualquier profesión registrada, incluidas las de mods y las creadas con `StartupEvents.registry('villager_profession', ...)`.

| Método del evento | Descripción |
|---|---|
| `event.add(nivel, precio, resultado)` | Añade un tradeo (mismos métodos encadenados, sin `.profession()`). |
| `event.removeByOutput([nivel,] ítem)` | Quita tradeos por resultado: id, `'#tag'` o `/regex/` (todos los niveles o solo uno). |
| `event.removeByInput(ítem)` | Quita tradeos que piden ese ítem. |
| `event.removeAll([nivel])` | Vacía un nivel (sin nivel: todos). |
| `event.count(nivel)` | Número de tradeos de un nivel. |
| `event.profession` | La profesión del evento. |

```js
TradeEvents.villager('minecraft:farmer', event => {
  event.add(2, '2x minecraft:emerald', 'minecraft:golden_carrot')
    .secondInput('minecraft:carrot')
    .maxUses(12)
    .xp(5)
    .priceMultiplier(0.05)

  event.add(1, 'minecraft:wheat_seeds', '3x minecraft:bone_meal')

  event.removeByOutput('minecraft:bread')    // id, '#tag' o /regex/, todos los niveles
  event.removeByOutput(3, '#c:crops')        // solo el nivel 3
  event.removeByInput('minecraft:pumpkin')   // tradeos que piden calabazas
  console.info(`${event.profession}: ${event.count(1)} novice trades`)
})

TradeEvents.villager('minecraft:librarian', event => {
  event.removeAll(1)                          // vacía un nivel
  event.add(1, '10x minecraft:emerald', 'minecraft:book')
})

TradeEvents.villager('minecraft:cleric', event => {
  event.removeAll()                           // vacía todos los niveles
})
```

#### Comerciante ambulante: `TradeEvents.wanderer(...)`

Cada comerciante ofrece 5 tradeos generales aleatorios y 1 raro aleatorio.

| Método del evento | Descripción |
|---|---|
| `event.add(precio, resultado)` | Añade un tradeo general (`.rare()` para la reserva rara; también `.maxUses()`, `.xp()`, ...). |
| `event.removeByOutput(ítem)` / `event.removeByInput(ítem)` | Quita tradeos por resultado / por entrada. |
| `event.removeAllGeneric()` / `event.removeAllRare()` / `event.removeAll()` | Vacía la reserva general, la rara o las dos. |

```js
TradeEvents.wanderer(event => {
  event.removeByOutput('minecraft:blue_ice')
  event.removeByInput('minecraft:emerald_block')
  event.add('3x minecraft:emerald', 'minecraft:trident').rare().maxUses(1)
  event.add('minecraft:emerald', '8x minecraft:arrow')
})

TradeEvents.wanderer(event => {
  event.removeAllGeneric()                    // sin tradeos generales del juego
  event.removeAllRare()                       // sin tradeos raros del juego
})

TradeEvents.wanderer(event => {
  event.removeAll()                           // las dos reservas
})
```

---

### Portal del Nether (startup_scripts)

`PortalEvents.nether(event => { ... })`. Es un script de startup: se ejecuta en el cliente y en el servidor, así que los dos coinciden en qué enciende el portal. Se recarga con `/kubejs reload startup_scripts`. El marco sigue siendo de obsidiana (o de cualquier bloque que NeoForge trate como marco de portal); solo cambia la forma de encenderlo.

| Método | Descripción | Por defecto |
|---|---|---|
| `.activator(ítem)` | Ítem que, usado sobre un bloque dentro de un marco vacío, lo enciende. Ids, `'#tags'` o `/regex/`; repetible. | - |
| `.consume(bool)` | Gasta un ítem (nunca en creativo). | `true` |
| `.damage(n)` | Los activadores con durabilidad pierden durabilidad en vez de gastarse. | - |
| `.requireSneaking(bool)` | Solo agachado. | `false` |
| `.dimensions(...ids)` | Dimensiones donde funciona. | Overworld + Nether |
| `.sound(id[, volumen, tono])` | Sonido. | `minecraft:block.portal.trigger` |
| `.noSound()` | Sin sonido. | - |
| `.fire(bool)` | Mantiene también el encendido normal con fuego. | `true` |
| `.disableFire()` | El mechero, las cargas de fuego y el fuego ya no encienden portales. Solo: ya no se pueden encender. | - |

```js
PortalEvents.nether(event => {
  event.activator('minecraft:blaze_rod')     // úsala en un bloque dentro de un marco vacío
    .activator('#c:rods/blaze')              // más activadores: ids, '#tags', /regex/
    .consume(true)                           // gasta un ítem (nunca en creativo)
    .sound('minecraft:block.portal.trigger', 0.5, 1.0)
    .disableFire()                           // el fuego ya no enciende portales
})
```

Otras opciones:

```js
PortalEvents.nether(event => {
  event.activator('minecraft:flint_and_steel')
    .damage(1)                               // pierde durabilidad en vez de gastarse
    .requireSneaking(true)                   // solo agachado
    .dimensions('minecraft:overworld', 'minecraft:the_nether', 'mymod:my_dimension')
    .fire(true)                              // mantiene el encendido normal con fuego
    .sound('minecraft:item.flintandsteel.use') // solo el id del sonido
})

PortalEvents.nether(event => {
  event.activator('minecraft:fire_charge').noSound() // sin sonido
})

// Solo esto: los portales del Nether ya no se pueden encender
PortalEvents.nether(event => event.disableFire())
```

---


---

<a id="xycraft"></a>


## XyCraft (extractor e isolator)

Recetas de las dos máquinas que XyCraft usa de verdad: el **extractor** (bloque objetivo, catalizador, bloques o fluidos adyacentes y lados válidos) y el **isolator**.

Solo XyCraft Machines registra tipos de receta (en la 0.7.53), así que todo va en `event.recipes.xycraft_machines.<tipo>`. XyCraft World, Override y Core solo traen recetas vanilla de crafteo, cortapiedras y horno (usa los normales `event.shaped`, `event.stonecutting`, ... para esas).

**Mods necesarios:** XyCraft (`xycraft_core`, `xycraft_world`, `xycraft_machines`, `xycraft_override`).

**Carpeta:** `kubejs/server_scripts/`. XyCraft no tiene nada en startup.

### Formatos de valores

| Valor | Formato |
|---|---|
| Ítem | `'minecraft:cobblestone'`, `'#c:cobblestones'`, `'2x minecraft:sand'` |
| Fluido | `Fluid.of('minecraft:water', 100)` |
| Regla de bloque | `'minecraft:stone'` (bloque exacto), `'#minecraft:logs'` (tag de bloque), `'minecraft:furnace[lit=true]'` (bloque con esas propiedades; las demás se ignoran) |
| Estado exacto | `'minecraft:furnace[facing=north,lit=true]'` con `.targetState()`, `.adjacentState()`, `.catalystState()` (se comprueban todas las propiedades) |

---

### Extractor: `extractor`

`event.recipes.xycraft_machines.extractor(salida, reglaObjetivo)`: el bloque al que está pegado el extractor (el objetivo) da la salida (un ítem o un fluido).

| Método | Descripción | Por defecto |
|---|---|---|
| `.ticks(n)` / `.time(n)` / `.duration(n)` | Duración en ticks. | `30` |
| `.adjacent(regla)` | Un bloque junto al objetivo tiene que cumplir la regla (repetible; cada regla necesita su propio bloque). | ninguna |
| `.adjacentFluid(fluido)` | Igual, con un fluido: `'minecraft:water'`, `'#c:water'`, `Fluid.of(...)`. | - |
| `.adjacentProperty(nombre, valor)` | Un bloque junto al objetivo con ese valor de propiedad (repetible). | - |
| `.adjacentState(estado)` | Un bloque junto al objetivo con ese estado exacto. | - |
| `.catalyst(regla)` | El bloque catalizador del extractor tiene que cumplir la regla. | ninguno |
| `.catalystFluid(fluido)` | Igual, con un fluido. | - |
| `.catalystProperty(nombre, valor)` | El catalizador tiene que tener ese valor de propiedad. | - |
| `.catalystState(estado)` | El catalizador tiene que tener ese estado exacto. | - |
| `.targetState(estado)` | Cambia el objetivo por un estado exacto. | - |
| `.waterloggedFluid(id)` / `.waterlogged(id)` | Fluido con el que tiene que estar anegado el extractor (`'minecraft:water'`). | - |
| `.validDirection(lado)` | Lado en el que se puede pegar (repetible): `down`, `up`, `north`, `south`, `west`, `east`. | todos |
| `.validDirections([...])` / `.directions([...])` | Reemplaza la lista entera de lados. | todos |
| `.hidden()` / `.hidden(bool)` | Oculta la receta en JEI/EMI. | visible |

```js
ServerEvents.recipes(event => {
  event.recipes.xycraft_machines.extractor('minecraft:amethyst_shard', 'minecraft:budding_amethyst')
    .adjacentFluid('minecraft:water')            // agua junto al objetivo
    .ticks(1200)

  event.recipes.xycraft_machines.extractor('minecraft:chorus_fruit', 'minecraft:end_stone')
    .catalyst('#xycraft:chorus_stem')            // regla del catalizador
    .validDirection('up')                        // solo pegado por arriba
    .ticks(200)

  event.recipes.xycraft_machines.extractor('minecraft:cobblestone', 'minecraft:stone')
    .adjacentFluid('#c:lava')
    .adjacentFluid('#c:water')
    .adjacent('minecraft:furnace[lit=true]')     // un horno encendido al lado
    .validDirections(['north', 'south', 'east', 'west'])

  event.recipes.xycraft_machines.extractor(Fluid.of('minecraft:water', 50), '#minecraft:leaves')
    .catalystFluid('minecraft:water')            // el catalizador es agua
    .waterloggedFluid('minecraft:water')         // el extractor tiene que estar anegado
    .hidden()                                    // oculta en JEI/EMI
    .time(30)

  event.recipes.xycraft_machines.extractor('minecraft:glowstone_dust', 'minecraft:redstone_lamp')
    .targetState('minecraft:redstone_lamp[lit=true]')   // estado exacto
    .adjacentProperty('powered', 'true')                // cualquier bloque activado al lado

  event.recipes.xycraft_machines.extractor('minecraft:blaze_powder', 'minecraft:magma_block')
    .adjacentState('minecraft:furnace[facing=north,lit=true]') // bloque al lado con estado exacto
    .catalystProperty('lit', 'true')                    // el catalizador tiene que estar encendido
    .duration(600)                                      // igual que .ticks()

  event.recipes.xycraft_machines.extractor('minecraft:soul_sand', 'minecraft:sand')
    .catalystState('minecraft:soul_campfire[lit=true,signal_fire=false,waterlogged=false,facing=north]')
    .directions(['down'])                               // igual que .validDirections()
    .waterlogged('minecraft:water')                     // igual que .waterloggedFluid()
    .hidden(false)                                      // visible en JEI
})
```

---

### Isolator: `isolator`

`event.recipes.xycraft_machines.isolator(xynergía, reglaObjetivo)`: la Xynergy que se produce aislando el bloque.

| Método | Descripción | Por defecto |
|---|---|---|
| `.xynergy(n)` / `.energy(n)` | Cambia la Xynergy producida. | la de la firma |

```js
event.recipes.xycraft_machines.isolator(5000, 'minecraft:magma_block')
event.recipes.xycraft_machines.isolator(20000, '#c:storage_blocks/redstone')
event.recipes.xycraft_machines.isolator(1000, 'minecraft:obsidian').xynergy(8000)
event.recipes.xycraft_machines.isolator(1000, 'minecraft:crying_obsidian').energy(12000) // igual que .xynergy()
```

---


---

## Requisitos
- [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs)
- [Rhino](https://www.curseforge.com/minecraft/mc-mods/rhino)
- [Just Enough Items (JEI)](https://www.curseforge.com/minecraft/mc-mods/jei)

El resto de mods de la lista son opcionales.

## Licencia
All Rights Reserved
