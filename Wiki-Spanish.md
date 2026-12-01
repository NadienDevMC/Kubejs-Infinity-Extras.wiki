# KubeJS Extras

> 🇪🇳: [wiki.en](wiki.en) · [Home](Home)

**Soporte de KubeJS para muchos mods técnicos y de magia.** Registra contenido nuevo y escribe recetas para sus máquinas directamente desde tus scripts, y todo se ve en JEI.

KubeJS Extras es un addon de [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs). Cada integración solo se carga si su mod está instalado, así que puedes ponerlo en cualquier modpack y usar solo las partes que necesites.

Todas las recetas siguen el mismo estilo: primero el resultado, la llamada se escribe completa (`event.recipes.<mod>.<tipo>(...)`) y las opciones son métodos encadenados.

```js
ServerEvents.recipes(event => {
  event.recipes.ae2.inscriber('kubejs:cell_component_4m', 'kubejs:cell_component_1m')
    .top('ae2:engineering_processor')
    .bottom('ae2:calculation_processor')
    .press()

  event.recipes.nuclearcraft.alloy_smelter('4x minecraft:copper_ingot', ['3x #c:ingots/tin', 'minecraft:iron_ingot'])
    .time(300)
    .energy(60)
})
```

---

## Mods soportados

### Tecnología
- **Applied Energistics 2**: recetas del inscriber, charger, transformación en el mundo, entropy manipulator y munición del matter cannon; nuevas celdas de almacenamiento, componentes y celdas espaciales; categorías de JEI para todas las máquinas de AE2 (AE2 no trae ninguna); ajustes del meteorito: botín, un cofre en lugar del cubo misterioso, cráter, budding quartz, bloques de cuarzo y más dimensiones; las transformaciones en lava ya no queman los ítems.
- **NuclearCraft**: recetas de todos los procesadores, el reactor de fisión, el nuclear blast y la cámara kugelblitz; nuevas placas, partículas y recetas de cámaras de partículas, con métodos encadenados.
- **Mekanism Generators**: nuevos combustibles del reactor de fisión (residuo y calor por mB) y del reactor de fusión (multiplicador de energía, combustibles simples o en pareja), visibles en JEI y en el tooltip de los químicos.
- **Mekanism: More Machine, Mekanism Extras y Mekanism Elements**: recetas de sus máquinas.
- **Extended Crafting**: recetas de todas las mesas, el ender crafter, el flux crafter, el crafting core de combinación y el compresor; nuevas singularidades.
- **Create**: niveles de calor del blaze burner y nuevas fuentes de calor para basins y boilers. **Create Crafts & Additions**: rolling, charging y liquid burning.
- **XyCraft**: recetas del extractor (bloque objetivo, catalizador y bloques o fluidos adyacentes, lados válidos) y del isolator.
- **Excessive Utilities**, **Irregular Implements**, **Just Dire Things**, **Just Dyna Things** y **FTB Stuff & Things**: recetas de sus máquinas.
- **Isotope Logistics**: helpers para crear cápsulas llenas en cualquier receta.
- **Ad Astra**: compressing, alloying, cryo freezing, NASA workbench y datos de planetas y dimensiones.
- **Hephaestus Forge y Hephaestus Tools**: melting, casting y alloying; nuevos fluidos fundidos, combustibles, moldes, bloques de fundición, materiales de herramientas, partes y modificadores.

### Magia y aventura
- **Apotheosis**: salvaging, reforjado, tallado de gemas y sockets; nuevas rarezas, afijos, gemas y jefes.
- **Enchanted**: recetas del witch cauldron, kettle, distilling, spinning y byproduct; nuevos ritos y poppets.
- **Masterful Botany**: recetas del infuser y del rune ritual.
- **Twilight Forest**: uncrafting, drying, datos del crumble horn y del transformation powder, y un activador del portal propio.
- **Hostile Neural Networks**: nuevos data models, tiers y predicciones.
- **Curios**: todo desde scripts:
  - nuevos tipos de ranura y cambios en las existentes;
  - ranuras por entidad;
  - cualquier ítem convertido en curio (atributos, efectos de poción, ranuras extra, mensajes al equiparlo, curación);
  - ranuras extra por jugador y tags de Curios.

### Granjas
- **Botany Pots** (y **Botany Pots Mystical** y **Botany Pots Tiers**): cultivos, suelos, fertilizantes e interacciones con las macetas.
- **Agritech Two y Agritech Evolved**: cultivos y árboles del planter.
- **Farming for Blockheads**: entradas del mercado.

### Misiones y equipos
- **FTB Quests, FTB Chunks, FTB Unearthed y FTB Echoes**: helpers extra para scripts, además de FTB XMod Compat.

### Vanilla
- **Tradeos**: nuevos tradeos de aldeanos por profesión y del comerciante ambulante, todos en un mismo evento.
- **Portales**: cambiar con qué se enciende el portal del Nether.

---

## Integración con JEI
- Todos los eventos de los plugins de JEI están disponibles en los scripts, así que puedes añadir categorías propias, recetas, catalizadores y páginas de información.
- Ocultar categorías enteras o recetas sueltas antes de que JEI las cargue.
- Helpers de dibujos, entidades y temporizadores para las categorías propias.
- Comandos `/kube_jei reload` y `/kube_jei categories`.

## KubeJS Recipe Maker
Con Extended Crafting instalado tienes un **KubeJS Recipe Maker**. Haz clic derecho al aire para abrir su interfaz:
- **Categorías:** crafteo y cocina vanilla, todas las máquinas de Extended Crafting y las máquinas de todos los mods soportados.
- **Cómo se rellena:** colocas los ítems, escribes o arrastras desde JEI los fluidos y químicos, y ajustas las opciones.
- **Guardar:** la receta se escribe en `kubejs/server_scripts/generated_<mod>.js`, lista para `/reload`.

---

## Requisitos
- [KubeJS](https://www.curseforge.com/minecraft/mc-mods/kubejs)
- [Rhino](https://www.curseforge.com/minecraft/mc-mods/rhino)
- [Just Enough Items (JEI)](https://www.curseforge.com/minecraft/mc-mods/jei)

El resto de mods de la lista son opcionales.

## Ejemplos
Cada integración trae un script de ejemplo comentado con las llamadas y opciones exactas.

## Licencia
All Rights Reserved
