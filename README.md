<p align="center">
  <img src="art/trocha-crest.webp" alt="Trocha — El Quiz Diario de Colombia" width="280" />
</p>

<h1 align="center">Trocha — El Quiz Diario de Colombia</h1>

<p align="center">
  <strong>7 etapas diarias desde Popayán y el Eje Cafetero hasta el Parque Tayrona</strong><br />
  <a href="https://davej91.github.io/trocha/"><strong>Jugar en vivo (GitHub Pages) ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://davej91.github.io/stigl/"><strong>Hermano bávaro: Stigl ↗</strong></a>
</p>

---

![Trocha — Pantalla de Inicio](docs/screenshots/trocha-landing.png)

**Trocha** *(un camino montañero o sendero cafetero colombiano)* es un juego diario de rareza y cultura sobre **Colombia** — inspirado en [boreen.ie](https://boreen.ie) y hermano de [Stigl](https://github.com/DaveJ91/stigl).

Cada una de las **7 etapas** tiene decenas de respuestas válidas (en **español e inglés**, con tolerancia automática de tildes `ñ/á/é/í/ó/ú` y errores de tipeo). El reto no es solo acertar, sino encontrar la **respuesta más rara** para avanzar más kilómetros por la **Ruta de los Andes al Caribe (350 km)**.

![Trocha — Etapa 2: Pueblo Patrimonio & Chiva Andina](docs/screenshots/trocha-gameplay-chiva.png)

---

## Diseño & Atmósfera 100 % Colombiana

- **Identidad *Pueblo Patrimonio, Guatapé Zócalo & Mochila Wayuu*:** Lienzo de piedra arenisca de Barichara y *Costal de Café* (`#F1E6D2`), cenefa tejida de **Sombrero Vueltiao (*caña flecha*)** en el encabezado, cintas geométricas tejidas de **Mochila Wayuu**, sellos precolombinos en las esquinas inferiores y tipografía latina **`Yeseva One` + `Outfit` + `Space Mono`**.
- **Barra Superior *Ruta de la Chiva*:** Encabezado en índigo colonial de Cartagena (`#12355B`) con el clásico **Poste de Kilometraje vial colombiano** (`KM 50 / 350`), barra empedrada de avance y **7 baldosas cuadradas tipo *Zócalo*** con los pueblos de la ruta (`Popayán`, `Salento`, `Medellín`, `Villa de Leyva`, `Barichara`, `Santa Marta`, `Parque Tayrona`).
- **Entrada *Placa de Finca Cafetera* + Reloj *Sombrero Vueltiao*:** Caja de respuesta biselada en terracota de Barichara y oro de El Dorado con emblema cafetero, botón **Esmeralda de Muzo** (`Probar →`), y un reloj circular tejido de *Sombrero Vueltiao* integrado que reproduce acordes sintetizados de **Marimba de Chonta del Pacífico** en Web Audio API.
- **6 Medallones Ilustrados de Fauna Colombiana + 7 Acuarelas Únicas (1 por etapa):** Medallones pintados a mano con anillos geométricos Wayuu (*Copetón, Iguana Verde, Guacamaya, Oso de Anteojos, Jaguar, Cóndor de los Andes*) y **7 acuarelas exclusivas** con desvanecido suave en los 4 bordes — una distinta para cada tarjeta: **Valle de Cocora**, **Fonda Cafetera & Mesa Colombiana**, **Noche de Cumbia & Vallenato**, **Plaza de Mercado & Palenquera**, **Pueblo Patrimonio & Chiva Andina**, **Caño Cristales & Páramo Andino** y **Cartagena & Costa de Tayrona** (`60fps`, respetando `prefers-reduced-motion`).
- **Mapa Ilustrado Interactivo:** Recorre 350 km reales desde **Popayán → Salento → Medellín → Villa de Leyva → Barichara → Santa Marta → Parque Tayrona**.

---

## Fauna & Niveles de Rareza (máx. 350 km)

| Nivel | Fauna Colombiana | Distancia | Significado |
|---:|---|---:|---|
| 0 | 🌫️ **Perdido en la neblina** | `0 km` | Tiempo agotado / saltada |
| 1 | 🐦 **Copetón** | `+5 km` | Muy común · Parques de Bogotá |
| 2 | 🦎 **Iguana Verde** | `+12 km` | Popular · Plazas de Cartagena |
| 3 | 🦜 **Guacamaya** | `+20 km` | Medio · Llanos & Amazonía |
| 4 | 🐻 **Oso de Anteojos** | `+28 km` | Raro · Páramo de Chingaza |
| 5 | 🐆 **Jaguar** | `+38 km` | Muy raro · Selva profunda |
| 6 | 🦅 **Cóndor de los Andes** | `+50 km` | Rareza · Rey de la Cordillera |
| Bonus | 🐸✨ **Leyenda El Dorado** | Trofeo | `260+ km` o `3× Cóndor` en un recorrido |

---

## Las 7 Etapas Incluidas (`ES | EN`)

1. **Geografía & Regiones** — Los 32 departamentos de Colombia *(rarezas: Vaupés, Guainía, Vichada, Guaviare, San Andrés)*
2. **Gastronomía & Antojos** — Platos y antojos típicos *(rarezas: Hormiga Culona, Cuchuco, Envuelto, Cuy, Posta Negra)*
3. **Música, Ritmos & Artistas** — Ritmos e íconos musicales *(rarezas: Totó la Momposina, Guabina, Chirimía, Petrona Martínez)*
4. **Frutas Tropicales** — Frutas de plaza de mercado *(rarezas: Borojó, Corozo, Copoazú, Gulupa, Mangostino)*
5. **Pueblos Patrimonio & Ciudades** — Joyas coloniales y ciudades *(rarezas: Monguí, Jericó, Salamina, Honda, Aguadas)*
6. **Naturaleza, Parques & Ríos** — Parques nacionales y maravillas *(rarezas: Chiribiquete, Gorgona, Sumapaz, Punta Gallinas, Nuquí)*
7. **Dichos & Vida Cotidiana** — Expresiones colombianas *(rarezas: Chécheres, Achantado, Enguayabado, Sisas, Pailas)*

---

## Ejecutar localmente

**Trocha** es 100 % HTML/CSS/JavaScript puro sin pasos de compilación:

```bash
# Abre index.html directamente, o sirve la carpeta localmente:
python3 -m http.server 8095
```

Luego abre [http://localhost:8095](http://localhost:8095) en tu navegador.

## Licencia

MIT
