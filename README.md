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

## Diseño & Atmósfera Colombiana

- **Estética *Eje Cafetero & Guatapé Zócalo*:** Papel artesanal de café (`#FFFDF7`), fondo tejido tipo *Mochila Wayuu*, esquinas ilustradas con orquídeas *Cattleya Trianae* y cerezas de café, y barra de respuesta inspirada en la **filigrana de Mompox** y la **esmeralda de Muzo**.
- **Acuarelas con desvanecido orgánico (sin bordes duros):** Ilustraciones personalizadas del **Valle de Cocora & Finca Cafetera**, **Pueblo Patrimonio & Chiva Andina** y **Cartagena & Costa de Tayrona** con brisa tropical sutil (`60fps`, respetando `prefers-reduced-motion`).
- **Reloj Medallón de *El Dorado* + Marimba de Chonta:** Temporizador de 25 segundos (o *Modo relajado*) colgado de un cordón tejido de *Sombrero Vueltiao*, con acordes sintetizados de **Marimba de Chonta del Pacífico** en Web Audio API.
- **Mapa Ilustrado Interactivo:** Recorre 350 km desde **Popayán → Salento → Medellín → Villa de Leyva → Barichara → Santa Marta → Parque Tayrona**.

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
