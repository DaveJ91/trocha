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

![Trocha — Mapa Panorámico Ilustrado de Colombia](docs/screenshots/trocha-map.png)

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

## Las 7 Etapas Bien Colombianas (`ES | EN` · 778+ respuestas / 1.500+ variantes)

1. **Pueblos, Barrios & Maravillas** — Pueblos Patrimonio, barrios famosos, monumentos y maravillas *(rarezas: Chiribiquete, Cerros de Mavecure, Playa de Belén, Páramo de Ocetá, Cañón del Güejar)*
2. **Sopas, Amasijos & Sobremesa** — Sopas regionales, amasijos, bebidas y platos típicos *(rarezas: Caldo de Pajarilla, Viudo de Capaz, Rondón, Boronía, Cayeye, Cocido Boyacense)*
3. **Música, Ferias & Parranda** — Carnavales, festivales, ritmos folclóricos e íconos musicales *(rarezas: Totó la Momposina, Petrona Martínez, Lucho Bermúdez, Chirimía, Fiestas de San Pacho)*
4. **Tienda de Barrio & Mecato** — Dulces de recreo, mecatos, gaseosas y helados clásicos *(rarezas: Chupiplum, Pin Pop, Súper Hiper Ácido, Galletas Muuu, Kola Hipinto, Gelatina de Pata)*
5. **Novelas, TV & Infancia** — Telenovelas, programas clásicos y personajes icónicos *(rarezas: Godofredo Cínico Caspa, N.N., Caballo Viejo, Tal Cual, Los Puros Criollos)*
6. **Fútbol, Ciclismo & Deporte** — Equipos del FPC y leyendas del deporte colombiano *(rarezas: Cochise Rodríguez, Happy Lora, Ximena Restrepo, Helmut Bellingrodt, Marcos Coll)*
7. **Dichos & Jerga Colombiana** — Expresiones callejeras y jerga regional *(rarezas: Achicopalado, Culebrero, Mandar cáscara, Zumbambico, Dar lora, Colgar los guayos)*

### Retar a tus amigos por WhatsApp (`?reto=`)

Al terminar las 7 etapas, escribe tu nombre y toca **«Retar por WhatsApp»** para enviar tu tarjeta de emojis sin spoilers con un enlace personalizado (`?reto=Camila-248-2`). Cuando tus amigos abran el link, verán tu reto arriba y una comparación cara a cara al terminar.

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
