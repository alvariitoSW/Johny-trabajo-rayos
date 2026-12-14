# Dudas abiertas del protocolo v0 · para decidir con tu tutor

Tarea B-001 (bitácora), 14/12/2026. Página para el móvil: ver el enlace en `autonomo/SESIONES.md`.

**Qué es**: los 10 huecos que deja `docs/protocolo/protocolo-v0.md`, cada uno con 2-3 opciones, lo que cambia cada una
y su fuente. **No decide nada**: elegís tú y tu tutor. Nada de esto toca el protocolo todavía; cuando decidáis, una
sesión nueva pasa lo elegido al texto (v1) y a `config/params.yaml` si hace falta.

Fuentes usadas (todas abiertas el 14/12/2026):

- **pyRadiomics · Customizing the extraction**: https://pyradiomics.readthedocs.io/en/latest/customization.html
- **pyRadiomics · FAQ**: https://pyradiomics.readthedocs.io/en/stable/faq.html
- **Lu L, Ehmke RC, Schwartz LH, Zhao B.** Assessing agreement between radiomic features computed for multiple CT
  imaging settings. PLoS ONE 2016;11(12):e0166550. https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5199063/
- **Mackin D et al.** Measuring CT scanner variability of radiomics features. Invest Radiol 2015;50(11):757-765.
  https://pmc.ncbi.nlm.nih.gov/articles/PMC4598251
- **Haarburger C et al.** Radiomics feature reproducibility under inter-rater variability in segmentations of CT
  images. Sci Rep 2020. https://pmc.ncbi.nlm.nih.gov/articles/PMC7391354/
- El propio protocolo v0 (con su §) y `docs/diccionario_variables.md`.

Donde se buscó y **no se encontró** una fuente directa, se dice. No se rellena con suposiciones.

---

## Ya decididos: solo falta pasarlos al texto

### 1. Programa
- **Decidido por ti el 30/10**: 3D Slicer + pyRadiomics 3.1.0 (no LIFEx).
- **Qué falta**: el título y los §2, §3, §4, §8, §9, §10 y §11 aún nombran LIFEx.
- **Texto propuesto** (§9): «La segmentación se realizará en 3D Slicer y la extracción con pyRadiomics 3.1.0
  (extensión SlicerRadiomics), con la configuración guardada en un archivo versionado antes de extraer». Cambiar
  «GLZLM» (nombre de LIFEx) por «GLSZM» (nombre de pyRadiomics) en §10.

### 6. Matriz de Spearman
- **Decidido por ti el 30/10**: sí, exploratoria.
- **Qué falta**: §11.2 la tiene entre «¿…?».
- **Texto propuesto**: «Se presentará una matriz de correlación de Spearman entre las características principales,
  con carácter exploratorio y sin contraste de hipótesis, para describir redundancias».

---

## Por decidir

### 2. Grosor de corte y matriz (§7)
Hoy el protocolo deja el grosor vacío y pone «512 × 512???». El pipeline ya guarda ambos por caso.

| Opción | Qué supone | Qué cambia |
|---|---|---|
| **A · Cualquier grosor, registrado, y remuestreo a 1 mm** (lo que hace hoy el pipeline) | No se pierden pacientes | Mezcla grosores: las texturas finas cambian más que el tamaño o la densidad |
| **B · Un solo grosor** (el habitual del hospital) | Imágenes más parecidas | Puede bajar el número de pacientes |
| **C · Decidir tras ver `qc_heterogeneidad_tecnica.csv`** | Se ve primero cuántos grosores hay | Retrasa la decisión hasta tener la lista |

- **Fuente**: Lu 2016 comparó 1,25, 2,5 y 5 mm. Los grosores vecinos concuerdan bien (CCC > 0,8: 1,25 con 2,5 mm y
  2,5 con 5 mm, mismo filtro); los extremos con filtros distintos, mal (1,25 mm «lung» contra 5 mm «standard»,
  CCC < 0,5). Tamaño, densidad media y texturas gruesas son lo más estable; las texturas finas, lo menos.
- **Matriz**: propuesta común a las tres opciones: quitar «???» y escribir «se registrará la matriz y el tamaño de
  píxel de cada estudio».

### 3. Un solo equipo de TC o varios (§7)

| Opción | Qué supone | Qué cambia |
|---|---|---|
| **A · Solo un equipo** | Más homogéneo | Menos pacientes |
| **B · Varios, registrados, y descripción por equipo** | Más pacientes | La diferencia entre equipos se ve, sin contrastes (§11.4 no los permite como análisis principal) |
| **C · Decidir tras `qc_heterogeneidad_tecnica.csv`** | Se ve antes cuántos equipos hay y cuántos casos cada uno | Retrasa la decisión |

- **Fuente**: Mackin 2015 (17 TC, 4 fabricantes): la variación entre equipos de algunas características puede ser
  tan grande como la variación entre tumores de pacientes distintos.

### 4. Contraste (§7: «Verificar marca»)

| Opción | Qué supone | Qué cambia |
|---|---|---|
| **A · Registrar marca, concentración y volumen como variable** | Encaja con «protocolo de contraste» de §10 | Más campos en el cuaderno |
| **B · Exigir una sola concentración** | Más homogéneo | Puede quitar pacientes |

- **Fuente**: se buscó un estudio sobre el efecto de la marca o la concentración del contraste en la radiómica de
  metástasis hepáticas y **no se encontró**. Si queréis, la web de referencia de protocolos de contraste (The
  Radiology Assistant, https://radiologyassistant.nl/more/ct-protocols/ct-contrast-injection-and-protocols) sirve
  para entender el tema, no como fuente del estudio.

### 5. Erosión del contorno (§8, escrita como pregunta)
Hoy: **sin erosión** (`config/params.yaml`).

| Opción | Qué supone | Qué cambia |
|---|---|---|
| **A · Sin erosión** (hoy) | Coherente con §8: «totalidad del volumen» | El borde mal dibujado entra en el cálculo |
| **B · Erosión fija (p. ej. 1-2 mm), decidida antes** | Quita el borde dudoso | Cambia volumen y forma; choca con «totalidad del volumen» de §8 |
| **C · Principal sin erosión + análisis de sensibilidad con erosión** | Se ven las dos | Más trabajo de extracción |

- **Fuente**: Haarburger 2020: entre segmentadores, la forma y las de primer orden son lo más reproducible; las
  texturas, menos. **No estudia la erosión**: no se encontró un estudio directo de erosión en metástasis hepáticas.
- La guía de segmentación (`docs/segmentacion-guia.md`) tiene el hueco en blanco para lo que decidáis.

### 7. Remuestreo y discretización (§9)
Hoy: 1 × 1 × 1 mm y **binWidth 25 UH** (10 UH como opción, `--binwidth`). El protocolo pone **10 UH** «por ejemplo».

| Opción | Qué supone | Qué cambia |
|---|---|---|
| **A · 25 UH** (valor por defecto de pyRadiomics) | Alinear el protocolo con la configuración | Menos niveles de gris |
| **B · 10 UH** (el ejemplo del protocolo) | Alinear la configuración con el protocolo | Más niveles: texturas más finas y más sensibles al ruido |
| **C · Piloto con criterio fijado antes** | Elegir el ancho que deje entre 30 y 130 niveles en las lesiones del piloto | Hay que hacer el piloto (p. ej. con la colección pública de TCIA, bitácora §5) |

- **Fuente**: pyRadiomics recomienda ancho fijo («No definitive evidence is available on which method of
  discretization is superior, we advise a fixed bin width»), con 25 por defecto (Customizing). Su FAQ da el criterio:
  que salgan «somewhere between 30 and 130 bins». El criterio va escrito **antes** de ver resultados (§9).
- **Remuestreo**: 1 × 1 × 1 mm está ya en `params.yaml`; el protocolo dice «evaluar como piloto». Propuesta: escribir
  1 × 1 × 1 mm como fijo, salvo que el piloto diga otra cosa.

### 8. Necrosis visual (§6, §10)

| Opción | Qué supone | Qué cambia |
|---|---|---|
| **A · Sí / no** | Rápido y reproducible | Poca información |
| **B · Porcentaje visual estimado** (p. ej. <25 %, 25-50 %, >50 %) | Más información | Más variación entre observadores |
| **C · Las dos** | Completa | Un campo más |

- **Fuente**: se buscó una escala visual validada de necrosis en metástasis hepáticas en TC y **no se encontró**. Si
  elegís B o C, los cortes los fijáis vosotros y se escriben antes de segmentar.

### 9. «Homogeneity» del GLCM (§10)
pyRadiomics da dos: **Idm** («Homogeneity 2», elegida hoy) e **Id** («Homogeneity 1»). Se extraen las dos.

| Opción | Qué cambia |
|---|---|
| **A · Idm como principal** (hoy) | Ninguno |
| **B · Id como principal** | Cambiar la variable principal en el diccionario |

- **Fuente**: `docs/diccionario_variables.md` (códigos IBSI WF0Z e IB1Z). Pendiente: mirar cuál de las dos llama
  «Homogeneity» LIFEx, si queréis que coincida con la bibliografía que usa LIFEx.

### 10. Interpolación de la imagen (§9)
Hoy: **lineal** (como dice §9). La máscara usa siempre vecino más próximo.

| Opción | Qué supone | Qué cambia |
|---|---|---|
| **A · Lineal** (§9, hoy) | Sin cambios | — |
| **B · BSpline** (valor por defecto de pyRadiomics) | Bordes de la imagen más suaves | Cambiar §9 y `params.yaml`, y volver a extraer todo |

- **Fuente**: pyRadiomics (Customizing): interpolador por defecto `sitkBSpline`; la máscara, siempre
  `sitkNearestNeighbor`.

---

## Qué hacer con esto
1. Leedlo tú y tu tutor y elegid una opción en cada punto (2, 3, 4, 5, 7, 8, 9, 10).
2. Dímelo (por ejemplo: «2C, 3B, 4A, 5C, 7C, 8A, 9A, 10A»).
3. Una sesión nueva lo pasa al protocolo (v1) junto con los puntos 1 y 6 y, si cambia algo, a `config/params.yaml`.
