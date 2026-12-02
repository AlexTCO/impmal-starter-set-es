# Imperium Maledictum - Starter Set (Castellano)

Traducción al castellano del módulo **Starter Set** de **Imperium Maledictum** para Foundry VTT.

## Requisitos

- [Imperium Maledictum](https://foundryvtt.com/packages/impmal) (sistema)
- [Imperium Maledictum - Starter Set](https://foundryvtt.com/packages/impmal-starter-set) (módulo oficial — de pago)
- [Babele](https://foundryvtt.com/packages/babele)
- [Imperium Maledictum - Traducción al Español (impmal-es)](https://github.com/GusRPG/impmal-es) (traducción base del sistema, recomendado)

## Instalación

Pega esta URL en Add-on Modules → Install Module → Manifest URL:

```
https://raw.githubusercontent.com/AlexTCO/impmal-starter-set-es/main/module.json
```

## Estructura

```
impmal-starter-set-es/
├── module.json
├── babele-register.js
├── lang/
│   └── es.json
├── README.md
└── compendium/
    ├── impmal-starter-set.actors.json
    ├── impmal-starter-set.items.json
    ├── impmal-starter-set.journals.json
    ├── impmal-starter-set.tables.json
    └── impmal-starter-set.scenes.json
```

## Estado de la traducción

| Compendio | Estado |
|-----------|--------|
| Actores | 🟢 Nombres de actores, carpetas y objetos incluidos traducidos (las descripciones de los objetos siguen en inglés) |
| Objetos | 🟢 Nombres y carpetas traducidos (el archivo de Babele no incluye descripciones) |
| Diarios | 🟢 Terminados: ¡Lee esto primero!, Hojas de personaje, El Serafín Ardiente, Hojas de referencia, Rokarth: guía de la colmena y Cuadernillo del director de juego |
| Tablas | 🟢 Terminadas (79 de 79). Encuentros, Pifias y Mutaciones con el texto oficial; el resto, traducción propia (el cuadernillo del DJ no viene en la caja en español) |
| Escenas | 🟢 Terminadas (nombres y notas del mapa) |

La terminología sigue la edición oficial en castellano de la *Caja de inicio*.

Los enlaces internos a apartados de los diarios (`@UUID[...#ancla]`) apuntan a los encabezados traducidos, así que saltan a la sección correcta.

## Cómo contribuir

Usa el módulo **Babele Translation Files Generator** en Foundry para exportar los JSON con los nombres exactos de las entradas, y rellena las traducciones en los archivos de la carpeta `compendium/`.
