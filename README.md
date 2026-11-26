# El Giro Educomunicativo — Entorno Interactivo RA en Química

Experiencia web narrativa 3D inmersiva en **Three.js + GLSL + GSAP** para el proyecto de investigación-creación **"Implementación de un entorno interactivo de Realidad Aumentada en prácticas educomunicativas en la enseñanza de funciones inorgánicas en estudiantes de grado 8° y 9° del Colegio Calasanz Bogotá"**.

- **Autor:** Manuel Alejandro Gómez Cortés (Lic. en Biología)
- **Programa:** Maestría en Comunicación - Educación · Universidad Distrital Francisco José de Caldas
- **Espacio académico:** Seminario I de investigación

## Recorrido Inmersivo (Storytelling 3D — 8 esculturas interactivas)

La cámara vuela continuamente por un mundo 3D único con cielo estelar/aurora y mar de energía en **GLSL**, iluminación PBR (`RoomEnvironment`), atmósfera cromática evolutiva por capítulo, `UnrealBloomPass` + `OutputPass` y efectos sonoros exclusivamente en las transiciones de escena:

0. **Prólogo · Reloj de Arena Molecular (`0E`):** cámaras de vidrio torneadas (`LatheGeometry`) con shader Fresnel y `200` partículas instanciadas que pasan de fragmentos dispersos a cristales moleculares. **Clic:** invierte el flujo temporal.
1. **Capítulo I · La Tensión Cultural (`1A`):** monolito smartphone con shader hipertextual frente a una celosía de hierro de `49` persianas y flujo volumétrico juvenil. **Clic:** gira las persianas para abrir el portal de mediación.
2. **Capítulo II · La Falla del Modelo Tradicional (`2C`):** libro petrificado con láminas químicas 2D (`CanvasTexture`) y cadenas rotas liberando `8` páginas aladas y estructuras 3D reales de $\text{H}_2\text{SO}_4$, $\text{NaOH}$ y red cristalina de $\text{NaCl}$. **Clic:** abre las tapas y eleva las alas moleculares.
3. **Capítulo III · El Giro Educomunicativo (`3E`):** cinta volumétrica de **Möbius** (`ParametricGeometry`) con shader líquido bioluminiscente y `96` gotas de flujo bidireccional entre nodos dialógicos. **Clic:** invierte la corriente y dispara una cascada de luz.
4. **Capítulo IV · La Apuesta Estratégica (`4E`):** telescopio conceptual de `3` lentes biconvexas (`LatheGeometry`) enfocando `130` partículas hacia el núcleo de la Pregunta Holopráxica y los objetivos (*Desarrollar · Implementar · Evaluar*). **Clic:** ajusta la distancia focal e ilumina el foco.
5. **Capítulo V · La Fábrica del Prototipo (`5D`):** ventana móvil transparente de WebAR sobre la tarjeta física `ArUco #05` de **Community LAB** proyectando en directo **$\text{CO}_2$**, **$\text{H}_2\text{O}$**, **$\text{NaCl}$** y **$\text{H}_2\text{SO}_4$**. **Clic:** desliza la ventana AR y alterna el compuesto proyectado.
6. **Capítulo VI · Métricas de Éxito (`6E`):** péndulos luminosos de Newton (`7` esferas con choque físico y onda expansiva) articulando apropiación conceptual (pre/post-test, ICFES, reportes offline CSV/JSON) y transformación educomunicativa (observación, grupos focales, usabilidad). **Clic:** activa modo de doble colisión.
7. **Epílogo · Visión a Futuro (`7E`):** faro educomunicativo (`LatheGeometry`) sobre el mar GLSL barriendo constelaciones moleculares con doble haz volumétrico y la pregunta de cierre aprobada para el jurado. **Clic:** fija el haz sobre el horizonte y libera una onda luminosa.

## Controles de Sustentación

- **Rueda / Flechas (`↑` `↓` `←` `→`) / `Espacio` / rail inferior / teclas `1`–`8`:** viajar entre capítulos.
- **Arrastrar sobre el lienzo:** orbitar libremente la cámara alrededor de la escultura activa (doble clic centra).
- **Clic sobre la escultura 3D (o botón de acción):** activa la transformación interactiva de cada monumento.
- **`E` o `Explorar 3D`:** oculta el texto narrativo para inspeccionar el escenario 3D a pantalla completa (`Esc` para volver).
- **`B` o `Ficha y Top 5`:** abre el dossier lateral con Pregunta/Objetivos, Marco Teórico, Top 5 Artículos en PDF/DOI, ficha técnica de *Community LAB* y matriz de evaluación.
- **`M`:** silenciar/activar efectos de transición · **`F`:** pantalla completa.

## Uso local

```bash
python -m http.server 8000
# o abre index.html directamente en un navegador moderno
```
