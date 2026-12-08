
# Magnetic Vascular Phantom

### Three-Dimensional Simulation of Magnetically Actuated Endovascular Catheters

**Universidad Nacional Mayor de San Marcos**  
**Facultad de Ciencias Físicas**  
**Lima, Perú — 2026**

![Physics](https://img.shields.io/badge/Physics-Electromagnetism-24577A)
![Python](https://img.shields.io/badge/Python-Scientific_Computing-3776AB)
![JavaScript](https://img.shields.io/badge/JavaScript-Numerical_Modeling-F7DF1E)
![Three.js](https://img.shields.io/badge/Three.js-3D_Visualization-333333)
![Status](https://img.shields.io/badge/Status-In_Development-orange)

---
## Resumen

El presente proyecto propone el desarrollo de un modelo 
computacional tridimensional e interactivo de un phantom 
vascular para el estudio de catéteres endovasculares 
controlados mediante actuación magnética.

El sistema físico está constituido por un circuito hidráulico 
que emplea agua como fluido de trabajo, bobinas electromagnéticas 
externas y una microbobina controlada eléctricamente, ubicada 
en el extremo distal de un catéter flexible.

La interacción entre el momento dipolar magnético de la 
microbobina y el campo magnético externo genera un torque 
capaz de modificar la orientación y producir la deformación 
mecánica de la punta del catéter.

El modelo computacional integra los fundamentos del 
electromagnetismo clásico, la mecánica de fluidos, la teoría 
elástica de vigas, los métodos de integración numérica y 
la visualización científica tridimensional.

El objetivo principal consiste en investigar la relación 
entre la distribución espacial del campo magnético, la 
corriente eléctrica aplicada y la respuesta mecánica del 
catéter bajo condiciones experimentales controladas. Asimismo, 
se busca establecer una relación cuantitativa entre las 
predicciones teóricas, las simulaciones computacionales 
y las observaciones experimentales.

**Palabras clave:** Actuación magnética, phantom vascular, 
bobinas de Helmholtz, torque magnético, ley de Biot–Savart, 
física computacional, catéter endovascular, acoplamiento 
magnetomecánico.

---

## 1. Introducción

El control magnético de dispositivos endovasculares constituye
un campo de investigación interdisciplinario que integra
electromagnetismo, mecánica de materiales, dinámica de fluidos
e ingeniería biomédica.

A diferencia de los mecanismos convencionales de navegación,
la actuación magnética permite generar momentos de fuerza
sobre dispositivos de dimensiones reducidas mediante campos
magnéticos externos.

En este proyecto se desarrolla un phantom vascular experimental
y computacional destinado al estudio de estos fenómenos.

El phantom reproduce de manera simplificada un conducto
vascular mediante una manguera transparente en cuyo interior
circula agua impulsada por una bomba eléctrica.

Dentro del conducto se introduce un catéter flexible que
contiene una microbobina de cobre en su extremo distal.

La microbobina genera un momento dipolar magnético al circular
una corriente eléctrica por sus espiras.

La interacción con el campo producido por los electroimanes
externos origina un torque magnético que modifica la
orientación de la punta del catéter.

El proyecto busca establecer una conexión cuantitativa entre
la teoría electromagnética, la simulación computacional y
las observaciones experimentales.

---

## 2. Objetivos

### 2.1. Objetivo general

Desarrollar un modelo experimental y computacional
tridimensional de un phantom vascular que permita estudiar
la actuación magnetomecánica de un catéter flexible mediante
campos magnéticos externos controlados.

### 2.2. Objetivos específicos

- Calcular la distribución espacial del campo magnético
  generado por bobinas de Helmholtz.

- Estudiar el campo producido por un solenoide de longitud
  finita y aproximadamente 2000 espiras.

- Determinar la dependencia del campo magnético respecto
  a la corriente, el número de espiras y la geometría
  de los electroimanes.

- Calcular el momento dipolar magnético de una microbobina.

- Evaluar el torque producido por la interacción entre
  el momento magnético y el campo externo.

- Modelar la deformación elástica de la punta del catéter.

- Representar tridimensionalmente el movimiento del
  dispositivo dentro del conducto vascular.

- Estudiar la influencia del flujo hidráulico sobre el
  comportamiento mecánico del catéter.

- Evaluar el calentamiento de los bobinados por efecto Joule.

- Comparar las predicciones computacionales con mediciones
  experimentales.

---

## 3. Descripción del sistema experimental

El sistema se encuentra dividido en cuatro subsistemas:

| Subsistema | Función |
|---|---|
| Electromagnético | Generación y control del campo externo |
| Magnetomecánico | Orientación y deformación del catéter |
| Hidráulico | Circulación del fluido dentro del phantom |
| Computacional | Simulación, análisis y visualización 3D |

### 3.1. Circuito hidráulico

El circuito hidráulico consiste en un sistema de
recirculación de agua compuesto por:

- Reservorio plástico.
- Bomba eléctrica de corriente continua.
- Manguera transparente..
- Conducto de retorno.
- Catéter flexible.

La configuración general es:

Reservorio → Bomba → Conducto vascular → Retorno → Reservorio

El agua constituye el fluido de referencia para las
primeras simulaciones y pruebas experimentales.

### 3.2. Sistema electromagnético externo

Se consideran dos configuraciones de generación de
campo magnético:

1. Un par de bobinas circulares en configuración de Helmholtz.

Las bobinas externas de Helmholtz se alimentan mediante
dos fuentes independientes de 12 V y 3 A nominales.

Los valores nominales de las fuentes representan límites
de alimentación y no necesariamente corrientes reales
de operación.

### 3.3. Microbobina distal

El elemento activo del catéter consiste en una microbobina
de cobre alimentada mediante dos conductores eléctricos
finos y flexibles.

La corriente de la microbobina es independiente de la
corriente de los electroimanes externos.

Esta configuración permite modificar el momento magnético
del catéter sin alterar necesariamente el campo externo.

---

## 4. Parámetros físicos y geométricos

### 4.1. Bobinas de Helmholtz

| Parámetro | Símbolo | Valor |
|---|---|---|
| Número de bobinas | — | 2 |
| Radio medio | R | 5 cm |
| Diámetro medio | D | 10 cm |
| Separación entre centros | s | 5 cm |
| Espiras iniciales | N | 50–60 |
| Espiras objetivo | N | 150 |
| Diámetro nominal del cobre | d | 0.6 mm |
| Voltaje máximo por fuente | V | 12 V |
| Corriente nominal máxima | I | 3 A |
| Núcleo del modelo | — | Aire |

### 4.2. Solenoide experimental

| Parámetro | Valor |
|---|---|
| Número aproximado de espiras | 2000 |
| Longitud provisional | 30 cm |
| Radio medio provisional | 7.5 cm |
| Resistencia eléctrica | Pendiente de medición |
| Voltaje máximo disponible | 30 V |
| Corriente máxima disponible | 5 A |

Las dimensiones y la resistencia del solenoide deberán
actualizarse a partir de mediciones experimentales.

### 4.3. Microbobina y catéter

| Parámetro | Símbolo | Valor de referencia |
|---|---|---|
| Número de espiras | Nc | 15 |
| Radio medio | Rc | 0.5 mm |
| Longitud de la microbobina | Lc | 6 mm |
| Diámetro exterior del catéter | De | 1.9 mm |
| Diámetro interior del catéter | Di | 1.2 mm |
| Corriente central de referencia | Ic | 100 mA |
| Módulo de Young supuesto | E | 1 MPa |
| Longitud flexible inicial | Lf | 4 cm |

### 4.4. Propiedades hidráulicas

| Parámetro | Valor de referencia |
|---|---|
| Fluido | Agua |
| Temperatura | 20 °C |
| Densidad | 998 kg/m³ |
| Viscosidad dinámica | 0.001 Pa·s |
| Diámetro interior del conducto | 2 cm |
| Longitud experimental recta | 60 cm |
| Longitud total aproximada | 200 cm |
| Capacidad del reservorio | 3 L |
| Alimentación de la bomba | 12 V DC |

Los valores geométricos representan el diseño de referencia
y deberán contrastarse con el montaje físico.

---

## 5. Fundamento electromagnético

### 5.1. Ecuaciones de Maxwell

La generación y distribución del campo electromagnético
se encuentran gobernadas por las ecuaciones de Maxwell.

Ley de Gauss para el campo eléctrico:

$$
\nabla\cdot\mathbf{E}
=
\frac{\rho_e}{\varepsilon_0}
$$

Ley de Gauss para el magnetismo:

$$
\nabla\cdot\mathbf{B}=0
$$

Ley de Faraday:

$$
\nabla\times\mathbf{E}
=
-\frac{\partial\mathbf{B}}{\partial t}
$$

Ley de Ampère-Maxwell:

$$
\nabla\times\mathbf{B}
=
\mu_0\mathbf{J}
+
\mu_0\varepsilon_0
\frac{\partial\mathbf{E}}{\partial t}
$$

Donde:

- E: campo eléctrico.
- B: campo de inducción magnética.
- J: densidad de corriente eléctrica.
- ρe: densidad volumétrica de carga.
- μ0: permeabilidad magnética del vacío.
- ε0: permitividad eléctrica del vacío.

Para las primeras etapas del proyecto se considera un
régimen magnetostático o cuasiestático.

Una vez estabilizada la corriente continua, se aproxima:

$$
\frac{\partial\mathbf{B}}{\partial t}
\approx 0
$$

Por consiguiente:

$$
\nabla\times\mathbf{B}
=
\mu_0\mathbf{J}
$$

Esta aproximación permite calcular el campo magnético
generado por corrientes estacionarias.

Los transitorios inductivos durante el encendido,
apagado o inversión de corriente requieren un modelo
electromagnético dependiente del tiempo.

---

## 6. Ley de Biot–Savart

La distribución del campo magnético producido por
un conductor que transporta corriente se obtiene
mediante la ley de Biot–Savart:

$$
\mathbf{B}(\mathbf{r})
=
\frac{\mu_0 I}{4\pi}
\oint_C
\frac{
d\boldsymbol{\ell}'\times
(\mathbf{r}-\mathbf{r}')
}{
|\mathbf{r}-\mathbf{r}'|^3
}
$$

Esta expresión relaciona el campo magnético en una
posición de observación con la geometría del conductor
y la corriente que circula por él.

La permeabilidad magnética del vacío se aproxima por:

$$
\mu_0
\approx
4\pi\times10^{-7}
\ \mathrm{T\,m/A}
$$

### 6.1. Discretización numérica

Para calcular el campo en una geometría tridimensional,
cada espira puede dividirse en segmentos diferenciales.

La integral se aproxima mediante una suma:

$$
\mathbf{B}(\mathbf{r})
\approx
\frac{\mu_0 I}{4\pi}
\sum_{j=1}^{M}
\frac{
\Delta\boldsymbol{\ell}_j
\times
(\mathbf{r}-\mathbf{r}_j)
}{
|\mathbf{r}-\mathbf{r}_j|^3
}
$$

Donde M representa el número de segmentos utilizados
en la discretización de la trayectoria del conductor.

El campo total se obtiene aplicando el principio
de superposición:

$$
\mathbf{B}_{\mathrm{total}}
=
\sum_{k=1}^{N}
\mathbf{B}_k
$$

La simulación web inicial calcula componentes del
campo sobre la trayectoria central del catéter.

La extensión futura evaluará el campo vectorial en
una malla tridimensional de coordenadas cartesianas.

### 6.2. Campo de una espira circular

Para una espira de radio R situada en el plano XY,
el campo sobre su eje de simetría es:

$$
B_z(z)
=
\frac{\mu_0 I R^2}
{2(R^2+z^2)^{3/2}}
$$

Para N espiras ideales coincidentes:

$$
B_z(z)
=
\frac{\mu_0 N I R^2}
{2(R^2+z^2)^{3/2}}
$$

En el centro de la espira:

$$
B_z(0)
=
\frac{\mu_0 N I}{2R}
$$

---

## 7. Campo magnético de las bobinas de Helmholtz

Las bobinas de Helmholtz consisten en dos bobinas
circulares coaxiales, de igual radio y número de
espiras, separadas una distancia igual al radio.

Ambas transportan corriente en el mismo sentido
respecto a su eje común.

Considerando sus centros en:

$$
z_1=-\frac{R}{2}
$$

$$
z_2=+\frac{R}{2}
$$

El campo magnético axial resultante se expresa como:

$$
B_z(z)
=
\frac{\mu_0 NIR^2}{2}
\left[
\frac{1}{
\left(R^2+(z-R/2)^2\right)^{3/2}
}
+
\frac{1}{
\left(R^2+(z+R/2)^2\right)^{3/2}
}
\right]
$$

En el punto medio del sistema:

$$
B_z(0)
=
\frac{\mu_0 NIR^2}
{\left(R^2+R^2/4\right)^{3/2}}
$$

Simplificando:

$$
\boxed{
B_0
=
\left(\frac{4}{5}\right)^{3/2}
\frac{\mu_0 NI}{R}
}
$$

Esta expresión constituye una referencia analítica
para validar la integración numérica de Biot–Savart.

### 7.1. Uniformidad del campo

La configuración de Helmholtz permite reducir las
variaciones espaciales del campo cerca del centro.

Por simetría:

$$
\left.
\frac{\partial B_z}{\partial z}
\right|_{z=0}
=0
$$

Para una separación entre bobinas igual a su radio:

$$
\left.
\frac{\partial^2 B_z}{\partial z^2}
\right|_{z=0}
=0
$$

Por tanto, las primeras variaciones axiales no nulas
del campo aparecen a partir del término de cuarto
orden de su expansión de Taylor.

Esta propiedad resulta útil para estudiar el torque
magnético en una región aproximadamente uniforme.

### 7.2. Campo magnético teórico

Para un radio medio de 5 cm:

| Corriente por bobina | 50 espiras | 60 espiras | 150 espiras |
|---:|---:|---:|---:|
| 0.5 A | 0.450 mT | 0.540 mT | 1.349 mT |
| 1.0 A | 0.899 mT | 1.079 mT | 2.698 mT |
| 1.5 A | 1.349 mT | 1.619 mT | 4.046 mT |
| 2.0 A | 1.798 mT | 2.158 mT | 5.395 mT |
| 2.5 A | 2.248 mT | 2.698 mT | 6.744 mT |
| 3.0 A | 2.698 mT | 3.237 mT | 8.093 mT |

Los resultados corresponden a un modelo ideal de
bobinas delgadas con núcleo de aire.

Las corrientes indicadas son parámetros de simulación,
no límites térmicos seguros previamente establecidos.

---

## 8. Campo magnético de las bobinas de Helmholtz

El proyecto considera adicionalmente unas bobinas de Helmholtz
experimental de aproximadamente 2000 espiras.

Para un solenoide de longitud L, radio R y N espiras,
el campo magnético sobre su eje es:

$$
B_x(x)
=
\frac{\mu_0 NI}{2L}
\left[
\frac{x+L/2}{
\sqrt{R^2+(x+L/2)^2}
}
-
\frac{x-L/2}{
\sqrt{R^2+(x-L/2)^2}
}
\right]
$$

En el centro del solenoide:

$$
\boxed{
B_x(0)
=
\frac{\mu_0 NI}
{\sqrt{L^2+4R^2}}
}
$$

En el límite de un solenoide suficientemente largo:

$$
L\gg R
$$

Se recupera la expresión convencional:

$$
B\approx\mu_0\frac{N}{L}I
$$

Para una geometría provisional de 30 cm de longitud
y 7.5 cm de radio medio:

| Corriente | Campo magnético central ideal |
|---:|---:|
| 0.5 A | 3.75 mT |
| 1.0 A | 7.49 mT |
| 2.0 A | 14.99 mT |
| 3.0 A | 22.48 mT |
| 4.0 A | 29.97 mT |
| 5.0 A | 37.47 mT |

La corriente realmente alcanzable depende de la
resistencia eléctrica, el voltaje disponible y
las condiciones térmicas del solenoide.

---

## 9. Momento dipolar magnético de la microbobina

La microbobina situada en la punta del catéter
constituye el elemento activo del sistema.

Cuando una corriente eléctrica circula por una
espira, aparece un momento dipolar magnético
perpendicular al plano de dicha espira.

Para una microbobina de Nc espiras:

$$
\boxed{
\mathbf{m}
=
N_c I_c A_c\hat{\mathbf{n}}
}
$$

Donde:

- Nc: número de espiras de la microbobina.
- Ic: corriente eléctrica central.
- Ac: área transversal de cada espira.
- n: vector unitario normal a la espira.

Para una microbobina circular:

$$
A_c=\pi R_c^2
$$

Por tanto:

$$
\mathbf{m}
=
N_c I_c\pi R_c^2\hat{\mathbf{n}}
$$

Las dimensiones físicas del momento magnético son:

$$
[\mathbf{m}]
=
\mathrm{A\,m^2}
$$

### 9.1. Cálculo para la microbobina experimental

Considerando:

$$
N_c=15
$$

$$
I_c=0.1\ \mathrm{A}
$$

$$
R_c=5\times10^{-4}\ \mathrm{m}
$$

Se obtiene:

$$
m
=
15(0.1)\pi
(5\times10^{-4})^2
$$

$$
\boxed{
m
=
1.1781\times10^{-6}
\ \mathrm{A\,m^2}
}
$$

La orientación del momento magnético se determina
mediante la regla de la mano derecha.

Al invertir la polaridad de la corriente:

$$
I_c\rightarrow-I_c
$$

El momento magnético también invierte su dirección:

$$
\mathbf{m}\rightarrow-\mathbf{m}
$$

Esta propiedad permite controlar el sentido del
torque magnético.

---

## 10. Torque magnético

El torque magnético es el mecanismo físico principal
de actuación del catéter.

### 10.1. Fuerza magnética sobre un conductor

Un elemento diferencial de conductor que transporta
corriente dentro de un campo magnético externo
experimenta una fuerza dada por:

$$
d\mathbf{F}
=
I_c\,d\boldsymbol{\ell}
\times\mathbf{B}
$$

Esta expresión se obtiene a partir de la fuerza
magnética de Lorentz:

$$
\mathbf{F}
=
q\mathbf{v}\times\mathbf{B}
$$

La distribución de fuerzas sobre las distintas
regiones de la espira puede producir un momento
de fuerza respecto a su centro.

### 10.2. Momento de fuerza

El torque diferencial se define como:

$$
d\boldsymbol{\tau}
=
\mathbf{r}\times d\mathbf{F}
$$

Integrando sobre una espira:

$$
\boldsymbol{\tau}
=
I_c
\oint_C
\mathbf{r}\times
(d\boldsymbol{\ell}\times\mathbf{B})
$$

Para un campo magnético aproximadamente uniforme
sobre la microbobina, esta integral conduce a:

$$
\boxed{
\boldsymbol{\tau}
=
\mathbf{m}\times\mathbf{B}
}
$$

El módulo del torque es:

$$
\boxed{
\tau=mB\sin\theta
}
$$

Donde θ es el ángulo formado por el momento
dipolar magnético y el campo externo.

### 10.3. Dependencia angular del torque

| Ángulo entre m y B | Torque |
|---:|---|
| 0° | Nulo |
| 30° | 0.5 mB |
| 45° | 0.707 mB |
| 60° | 0.866 mB |
| 90° | Máximo |
| 180° | Nulo |

Cuando el momento magnético se encuentra perpendicular
al campo externo, el torque inicial es máximo.

$$
\tau_{\max}=mB
$$

Cuando ambos vectores son paralelos o antiparalelos:

$$
\tau=0
$$

Sin embargo, la configuración antiparalela corresponde
a un equilibrio magnético inestable para un dipolo
libre de rotar.

### 10.4. Dirección vectorial del torque

Se define un sistema cartesiano de referencia:

- Eje X: dirección longitudinal del conducto vascular.
- Eje Y: dirección vertical.
- Eje Z: dirección transversal del campo de Helmholtz.

Inicialmente, la microbobina se orienta sobre X:

$$
\mathbf{m}
=
m_x\hat{\mathbf{x}}
$$

El campo magnético externo se orienta sobre Z:

$$
\mathbf{B}
=
B_z\hat{\mathbf{z}}
$$

Aplicando el producto vectorial:

$$
\boldsymbol{\tau}
=
m_xB_z
(\hat{\mathbf{x}}\times\hat{\mathbf{z}})
$$

Dado que:

$$
\hat{\mathbf{x}}\times\hat{\mathbf{z}}
=
-\hat{\mathbf{y}}
$$

Se obtiene:

$$
\boxed{
\boldsymbol{\tau}
=
-m_xB_z\hat{\mathbf{y}}
}
$$

Este torque produce una tendencia de rotación
alrededor del eje Y y una deflexión hacia Z.

Si se invierte la corriente central, también se
invierte el sentido del torque y de la flexión.

### 10.5. Energía potencial magnética

La energía potencial de un dipolo magnético
dentro de un campo externo es:

$$
U_m
=
-\mathbf{m}\cdot\mathbf{B}
$$

Equivalentemente:

$$
U_m=-mB\cos\theta
$$

El torque angular puede obtenerse mediante:

$$
\tau_{\theta}
=
-\frac{\partial U_m}{\partial\theta}
$$

Por tanto:

$$
\tau_{\theta}
=
-mB\sin\theta
$$

El signo negativo expresa la tendencia del sistema
a disminuir el ángulo entre el momento magnético
y el campo externo.

La configuración de mínima energía corresponde a:

$$
\theta=0
$$

Es decir, el momento magnético tiende a alinearse
con el campo aplicado.

En el catéter, dicha tendencia se encuentra
contrarrestada por la rigidez elástica del material.

### 10.6. Torque esperado en el experimento

Para una corriente central de 100 mA y el campo
producido por las bobinas de Helmholtz:

| Espiras externas | Corriente externa | Campo | Torque máximo |
|---:|---:|---:|---:|
| 50 | 3 A | 2.698 mT | 3.18 nN·m |
| 60 | 3 A | 3.237 mT | 3.81 nN·m |
| 150 | 3 A | 8.093 mT | 9.53 nN·m |

Los valores anteriores representan torques máximos
iniciales calculados para una orientación perpendicular.

---

## 11. Diferencia entre torque y fuerza magnética

Es fundamental distinguir dos mecanismos físicos:

### Torque magnético

Produce una tendencia de rotación u orientación:

$$
\boldsymbol{\tau}
=
\mathbf{m}\times\mathbf{B}
$$

### Fuerza magnética de gradiente

Para un dipolo localizado cuyo momento se mantiene
fijo respecto a la posición:

$$
\boxed{
\mathbf{F}_m
=
\nabla(\mathbf{m}\cdot\mathbf{B})
}
$$

En componentes cartesianas:

$$
F_i
=
\sum_{j=1}^{3}
m_j
\frac{\partial B_j}{\partial x_i}
$$

En un campo espacialmente uniforme:

$$
\nabla\mathbf{B}\approx0
$$

Por consiguiente:

$$
\mathbf{F}_m\approx0
$$

Esto significa que un campo magnético uniforme
puede producir torque sin generar una fuerza
traslacional neta significativa.

La configuración de Helmholtz se utiliza
principalmente para estudiar la orientación
y flexión de la punta del catéter.

Para obtener una propulsión magnética longitudinal
se requieren gradientes de campo adecuados.

La primera versión de la simulación representa
el avance longitudinal mediante una velocidad
impuesta, mientras que la flexión transversal
se obtiene a partir del modelo magnetomecánico.

La propulsión magnética autónoma será objeto
de una etapa posterior de investigación.

---

## 12. Superposición y orientación de campos magnéticos

Una posible extensión experimental consiste en
combinar un campo axial producido por el solenoide
con un campo transversal producido por las bobinas
de Helmholtz.

Por superposición:

$$
\mathbf{B}_{\mathrm{total}}
=
\mathbf{B}_{H}
+
\mathbf{B}_{S}
$$

Para componentes ortogonales:

$$
\mathbf{B}_{\mathrm{total}}
=
B_S\hat{\mathbf{x}}
+
B_H\hat{\mathbf{z}}
$$

El módulo del campo resultante es:

$$
B_{\mathrm{total}}
=
\sqrt{B_S^2+B_H^2}
$$

La orientación respecto al eje longitudinal es:

$$
\alpha
=
\operatorname{atan2}(B_H,B_S)
$$

La combinación de ambos campos permite plantear
un control angular de la dirección magnética.

Si inicialmente:

$$
\mathbf{m}=m\hat{\mathbf{x}}
$$

Entonces:

$$
\boldsymbol{\tau}
=
-mB_H\hat{\mathbf{y}}
$$

La componente axial no contribuye al torque inicial,
aunque puede modificar el equilibrio angular
cuando el catéter se encuentra deformado.

La operación simultánea de ambos sistemas será
implementada después de verificar su compatibilidad
geométrica y experimental.

---

## 13. Modelo mecánico del catéter

La sección flexible del catéter se aproxima mediante
la teoría de vigas de Euler–Bernoulli.

### 13.1. Módulo de Young

El módulo de Young relaciona el esfuerzo mecánico
con la deformación unitaria en el régimen elástico
lineal:

$$
E=\frac{\sigma}{\varepsilon}
$$

Como parámetro de referencia se considera:

$$
\boxed{
E=1\ \mathrm{MPa}
}
$$

Este valor es una hipótesis de simulación y no
una medición experimental del material real.

### 13.2. Segundo momento de área

Para una sección transversal tubular:

$$
\boxed{
I_g
=
\frac{\pi}{64}
(D_e^4-D_i^4)
}
$$

Considerando:

$$
D_e=1.9\times10^{-3}\ \mathrm{m}
$$

$$
D_i=1.2\times10^{-3}\ \mathrm{m}
$$

Se obtiene aproximadamente:

$$
I_g
=
5.38\times10^{-13}\ \mathrm{m^4}
$$

La rigidez flexional se expresa mediante:

$$
EI_g
$$

Para el módulo de Young de referencia:

$$
EI_g
\approx
5.38\times10^{-7}
\ \mathrm{N\,m^2}
$$

### 13.3. Ecuación de flexión

En el régimen de pequeñas deformaciones:

$$
EI_g
\frac{d^2w}{dx^2}
=
M(x)
$$

Para una viga empotrada con un torque aplicado
en su extremo libre:

$$
M(x)=\tau
$$

Las condiciones de frontera en el empotramiento son:

$$
w(0)=0
$$

$$
w'(0)=0
$$

Integrando:

$$
w'(x)
=
\frac{\tau x}{EI_g}
$$

$$
w(x)
=
\frac{\tau x^2}{2EI_g}
$$

Por tanto, el desplazamiento lateral de la punta es:

$$
\boxed{
\delta
=
\frac{\tau L_f^2}{2EI_g}
}
$$

El ángulo de deflexión para pequeñas rotaciones es:

$$
\boxed{
\phi
=
\frac{\tau L_f}{EI_g}
}
$$

### 13.4. Acoplamiento magnetomecánico

Sustituyendo el torque magnético:

$$
\delta
=
\frac{mB\sin\theta\,L_f^2}
{2EI_g}
$$

Sustituyendo el momento dipolar:

$$
\boxed{
\delta
=
\frac{
N_c I_c\pi R_c^2
B\sin\theta\,L_f^2
}{
2EI_g
}
}
$$

Esta expresión establece una relación directa
entre las variables electromagnéticas y la
respuesta mecánica del dispositivo.

En el modelo ideal, la deflexión es proporcional a:

- La corriente central.
- La intensidad del campo externo.
- El número de espiras centrales.
- El cuadrado del radio de la microbobina.
- El cuadrado de la longitud flexible.

Asimismo, es inversamente proporcional a:

- El módulo de Young.
- El segundo momento de área del catéter.

### 13.5. Deflexión teórica de referencia

Considerando una longitud flexible de 4 cm,
una corriente central de 100 mA y E = 1 MPa:

| Espiras externas | Campo a 3 A | Deflexión máxima ideal |
|---:|---:|---:|
| 50 | 2.698 mT | 4.73 µm |
| 60 | 3.237 mT | 5.67 µm |
| 150 | 8.093 mT | 14.18 µm |

Estas deformaciones pueden resultar difíciles de
observar directamente a escala macroscópica.

La visualización tridimensional incorporará
factores de ampliación gráfica claramente
identificados, sin modificar los resultados
físicos reportados.

### 13.6. Modelo magnetomecánico no lineal

Para rotaciones finitas, el ángulo entre el
momento magnético y el campo cambia durante
la deformación.

Si el ángulo inicial es θ0 y la punta gira
un ángulo φ hacia el campo, el equilibrio
se aproxima mediante:

$$
\frac{EI_g}{L_f}\phi
=
mB\sin(\theta_0-\phi)
$$

Para una orientación inicial perpendicular:

$$
\theta_0=\frac{\pi}{2}
$$

Entonces:

$$
\boxed{
\phi
=
\frac{mBL_f}{EI_g}
\cos\phi
}
$$

Esta ecuación implícita puede resolverse mediante
métodos numéricos, tales como:

- Bisección.
- Newton–Raphson.
- Iteración de punto fijo.

Para una deformación ideal de curvatura constante,
el desplazamiento transversal es:

$$
\delta
=
\frac{L_f}{\phi}(1-\cos\phi)
$$

En el límite de ángulos pequeños se recupera
la aproximación lineal anterior.

---

## 14. Dinámica del fluido

El flujo dentro del conducto vascular se estudia
inicialmente considerando agua como fluido
newtoniano e incompresible.

### 14.1. Ecuación de continuidad

Para un fluido incompresible:

$$
\nabla\cdot\mathbf{u}=0
$$

En un conducto de sección constante:

$$
Q=A_v\bar{v}
$$

Donde:

- Q: caudal volumétrico.
- Av: área transversal del conducto.
- v: velocidad media del fluido.

Para una sección circular:

$$
A_v=\pi R_v^2
$$

La velocidad media se obtiene mediante:

$$
\boxed{
\bar{v}
=
\frac{Q}{\pi R_v^2}
}
$$

Para un diámetro interior de 2 cm:

| Caudal | Velocidad media del agua |
|---:|---:|
| 0.5 L/min | 2.65 cm/s |
| 1.0 L/min | 5.31 cm/s |
| 2.0 L/min | 10.61 cm/s |
| 3.0 L/min | 15.92 cm/s |
| 5.0 L/min | 26.53 cm/s |

El caudal real deberá medirse experimentalmente.

### 14.2. Ecuaciones de Navier–Stokes

La dinámica de un fluido newtoniano incompresible
se encuentra gobernada por:

$$
\rho_f
\left(
\frac{\partial\mathbf{u}}{\partial t}
+
(\mathbf{u}\cdot\nabla)\mathbf{u}
\right)
=
-\nabla p
+
\eta\nabla^2\mathbf{u}
+
\rho_f\mathbf{g}
$$

Donde:

- ρf: densidad del fluido.
- u: campo vectorial de velocidades.
- p: presión.
- η: viscosidad dinámica.
- g: aceleración de la gravedad.

La primera versión web utiliza trazadores
animados a partir de la velocidad media.

La resolución espacial completa de Navier–Stokes
constituye una extensión futura mediante CFD.

### 14.3. Número de Reynolds

El número de Reynolds permite caracterizar
la importancia relativa de los efectos
inerciales y viscosos:

$$
\boxed{
Re
=
\frac{\rho_f\bar{v}D_v}{\eta}
}
$$

Para un caudal de referencia de 2 L/min,
agua y diámetro interior de 2 cm:

$$
Re\approx2118
$$

El flujo se encuentra próximo al intervalo
convencional de transición para tuberías rectas.

La presencia de curvas, bomba, perturbaciones
y del propio catéter puede modificar el régimen
de flujo observado.

### 14.4. Arrastre hidrodinámico

Como aproximación preliminar, una fuerza de
arrastre puede expresarse mediante:

$$
\mathbf{F}_D
=
\frac{1}{2}
\rho_f C_D A_p
|\mathbf{u}-\mathbf{v}_c|
(\mathbf{u}-\mathbf{v}_c)
$$

Donde:

- CD: coeficiente de arrastre.
- Ap: área proyectada.
- vc: velocidad del catéter.

El coeficiente de arrastre depende de la
geometría, orientación, número de Reynolds
y confinamiento dentro del conducto.

Su determinación experimental o computacional
será necesaria para predecir el movimiento
longitudinal del dispositivo.

---

## 15. Modelo dinámico acoplado

Una extensión del modelo de movimiento
longitudinal considera:

$$
m_{\mathrm{eff}}
\frac{d\mathbf{v}_c}{dt}
=
\mathbf{F}_m
+
\mathbf{F}_D
+
\mathbf{F}_{\mathrm{contacto}}
+
\mathbf{F}_{\mathrm{cables}}
+
\mathbf{F}_{\mathrm{gravedad}}
+
\mathbf{F}_{\mathrm{empuje}}
$$

La posición se obtiene mediante:

$$
\frac{d\mathbf{r}_c}{dt}
=
\mathbf{v}_c
$$

Para la respuesta angular se plantea un
modelo reducido de segundo orden:

$$
J_{\mathrm{eff}}\ddot{\phi}
+
c_{\theta}\dot{\phi}
+
k_{\theta}\phi
=
mB\sin(\theta_0-\phi)
$$

Donde:

- Jeff: momento de inercia efectivo.
- cθ: coeficiente de amortiguamiento rotacional.
- kθ: rigidez rotacional equivalente.

Para la aproximación de una viga bajo
un momento aplicado en su extremo:

$$
k_{\theta}
=
\frac{EI_g}{L_f}
$$

Este modelo permite estudiar posteriormente
la respuesta transitoria, las oscilaciones,
el tiempo de estabilización y el acoplamiento
entre el campo magnético y la estructura flexible.

Los parámetros dinámicos deberán determinarse
antes de interpretar una animación como una
predicción temporal cuantitativa.

---

## 16. Análisis eléctrico y térmico

### 16.1. Resistencia eléctrica del bobinado

La resistencia de un conductor se aproxima por:

$$
R_e
=
\rho_{\mathrm{Cu}}
\frac{\ell}{A_w}
$$

La longitud ideal del conductor de una
bobina circular es:

$$
\ell=2\pi RN
$$

El área transversal del alambre es:

$$
A_w
=
\frac{\pi d_w^2}{4}
$$

Por tanto:

$$
R_e
=
\rho_{\mathrm{Cu}}
\frac{2\pi RN}{A_w}
$$

La resistividad del cobre a temperatura
ambiente se aproxima por:

$$
\rho_{\mathrm{Cu}}
=
1.68\times10^{-8}
\ \Omega\,\mathrm{m}
$$

### 16.2. Restricciones de alimentación

La corriente disponible queda limitada
por el voltaje y la corriente nominal
de la fuente regulada:

$$
I_{\mathrm{ef}}
=
\min
\left(
I_{\mathrm{solicitada}},
I_{\max},
\frac{V_{\max}}{R_e}
\right)
$$

Esta expresión supone una fuente con
limitación de corriente apropiada.

Los adaptadores de tensión fija no
garantizan por sí mismos dicha regulación.

### 16.3. Potencia disipada por efecto Joule

$$
\boxed{
P_J=I^2R_e
}
$$

Para dos bobinas idénticas:

$$
P_{\mathrm{total}}
=
2I^2R_e
$$

| Espiras por bobina | Resistencia ideal | Potencia total a 3 A |
|---:|---:|---:|
| 50 | 0.933 Ω | 16.8 W |
| 60 | 1.120 Ω | 20.16 W |
| 150 | 2.800 Ω | 50.4 W |

### 16.4. Dependencia térmica de la resistencia

$$
R_e(T)
=
R_0
[1+\alpha_{\mathrm{Cu}}(T-T_0)]
$$

Donde:

$$
\alpha_{\mathrm{Cu}}
\approx
3.93\times10^{-3}\ \mathrm{K^{-1}}
$$

### 16.5. Transferencia de calor

El modelo térmico distribuido considera:

$$
\rho_s c_p
\frac{\partial T}{\partial t}
=
\nabla\cdot(k\nabla T)
+
q_J
$$

Donde la generación volumétrica de calor
por efecto Joule se aproxima por:

$$
q_J
=
\mathbf{J}\cdot\mathbf{E}
=
\rho_{\mathrm{Cu}}J^2
$$

El estudio térmico permitirá evaluar
la estabilidad de los bobinados durante
la operación experimental.

En la versión inicial se calcula la potencia
eléctrica disipada, no la temperatura real
ni la corriente térmicamente admisible.

---

## 17. Metodología computacional

El proyecto se desarrollará mediante una
arquitectura modular de simulación.

### 17.1. Herramientas computacionales

| Herramienta | Aplicación |
|---|---|
| Python | Cálculo científico |
| NumPy | Operaciones vectoriales y matriciales |
| SciPy | Integración y solución numérica |
| Matplotlib | Figuras y gráficas científicas |
| JavaScript | Cálculo interactivo en navegador |
| Three.js | Renderizado tridimensional |
| HTML5 | Estructura de la interfaz |
| CSS3 | Diseño y organización visual |
| WebGL | Renderizado acelerado por GPU |
| Git | Control de versiones |
| GitHub Pages | Publicación del simulador |

### 17.2. Flujo de cálculo

```mermaid
flowchart TD
    A[Parametros experimentales] --> B[Geometria tridimensional]
    A --> C[Corrientes electricas]
    C --> D[Campo magnetico Biot Savart]
    B --> D
    C --> E[Momento dipolar]
    D --> F[Torque magnetico]
    E --> F
    F --> G[Deformacion mecanica]
    A --> H[Modelo hidraulico]
    G --> I[Movimiento del cateter]
    H --> I
    I --> J[Visualizacion 3D]
    J --> K[Exportacion de resultados]
    K --> L[Validacion experimental]
```

### 17.3. Estructura propuesta del repositorio

```text
Magnetic-Vascular-Phantom/
│
├── README.md
├── index.html
├── requirements.txt
│
├── css/
│   └── styles.css
│
├── js/
│   ├── main.js
│   ├── electromagnetism.js
│   ├── mechanics.js
│   ├── fluid.js
│   ├── geometry.js
│   ├── animation.js
│   └── controls.js
│
├── simulations/
│   ├── 01_magnetic_field.py
│   ├── 02_magnetic_torque.py
│   ├── 03_catheter_mechanics.py
│   ├── 04_fluid_dynamics.py
│   └── 05_thermal_analysis.py
│
├── experimental/
│
├── figures/
│
└── results/
```

La estructura anterior corresponde a la arquitectura
objetivo del proyecto. Los módulos se incorporarán
progresivamente mediante control de versiones.

---

## 18. Descripción de los módulos de código

### electromagnetism.js

Responsable del cálculo del campo magnético.

Funciones previstas:

- Campo producido por una espira circular.
- Integración numérica de Biot–Savart.
- Campo de las bobinas de Helmholtz.
- Campo axial de un solenoide finito.
- Superposición vectorial de campos.
- Momento dipolar de la microbobina.
- Torque magnético.
- Gradiente espacial del campo.

### mechanics.js

Responsable de la respuesta mecánica.

Funciones previstas:

- Segundo momento de área del catéter.
- Rigidez flexional.
- Deflexión lateral.
- Ángulo de flexión.
- Equilibrio magnetomecánico no lineal.
- Dinámica angular amortiguada.
- Restricciones geométricas y contacto.

### fluid.js

Responsable del modelo hidráulico.

Funciones previstas:

- Velocidad media del fluido.
- Número de Reynolds.
- Caudal volumétrico.
- Aproximación de fuerzas de arrastre.
- Movimiento de trazadores hidráulicos.

### geometry.js

Responsable de construir los objetos 3D.

Elementos:

- Reservorio de agua.
- Bomba eléctrica.
- Conducto vascular transparente.
- Bobinas de Helmholtz.
- Solenoide de 2000 espiras.
- Microbobina distal.
- Cuerpo flexible del catéter.
- Conductores eléctricos.
- Representaciones vectoriales del campo.

### animation.js

Responsable de actualizar visualmente el movimiento.

Características previstas:

- Avance longitudinal del catéter.
- Retroceso controlado.
- Rotación de la microbobina.
- Flexión transversal.
- Inversión de polaridad.
- Movimiento de partículas del agua.
- Seguimiento de la punta mediante cámara.
- Actualización temporal de la geometría.

### controls.js

Responsable de la interacción con el usuario.

Permitirá modificar:

- Corriente de los electroimanes.
- Corriente de la microbobina.
- Número de espiras.
- Caudal del agua.
- Módulo de Young.
- Posición longitudinal.
- Velocidad de avance impuesta.
- Escala visual de deformación.
- Orientación del campo magnético.

---

## 19. Ejemplo del núcleo físico en JavaScript

El siguiente fragmento representa el cálculo básico
de actuación magnetomecánica en unidades del
Sistema Internacional.

```javascript
const MU0 = 4 * Math.PI * 1e-7;

// Campo central de Helmholtz
function helmholtzField(N, I, R) {
    return Math.pow(4 / 5, 1.5)
        * MU0 * N * I / R;
}

// Momento dipolar magnetico
function magneticMoment(N, I, R) {
    return N * I * Math.PI * R ** 2;
}

// Torque magnetico
function magneticTorque(m, B, theta) {
    return m * B * Math.sin(theta);
}

// Segundo momento de area
function secondMoment(De, Di) {
    return Math.PI / 64
        * (De ** 4 - Di ** 4);
}

// Deflexion elastica
function catheterDeflection(torque, L, E, Ig) {
    return torque * L ** 2
        / (2 * E * Ig);
}

// Parametros de referencia
const B = helmholtzField(150, 3, 0.05);

const m = magneticMoment(15, 0.1, 0.0005);

const torque = magneticTorque(
    m, B, Math.PI / 2
);

const Ig = secondMoment(0.0019, 0.0012);

const delta = catheterDeflection(
    torque, 0.04, 1e6, Ig
);

console.log("Campo magnetico (mT):", B * 1e3);
console.log("Momento magnetico (A m²):", m);
console.log("Torque (nN m):", torque * 1e9);
console.log("Deflexion (µm):", delta * 1e6);
```

Resultados teóricos esperados:

```text
Campo magnetico:       8.093 mT
Momento magnetico:     1.178e-6 A m²
Torque magnetico:      9.534 nN m
Deflexion lateral:    14.18 µm
```

Estos cálculos servirán como referencia para verificar
la consistencia física de los módulos de simulación.

---

## 20. Visualización tridimensional interactiva

La interfaz de simulación se desarrollará mediante
Three.js y WebGL.

El usuario podrá observar el sistema desde
diferentes perspectivas y modificar los
parámetros físicos en tiempo real.

### Características principales

- Renderizado tridimensional del phantom vascular.
- Manguera transparente para observar el dispositivo.
- Representación de las espiras de cobre.
- Visualización de la microbobina y sus cables.
- Movimiento longitudinal del catéter.
- Flexión magnética de su extremo distal.
- Representación vectorial del campo magnético.
- Inversión de la polaridad eléctrica.
- Visualización del flujo hidráulico.
- Cámara orbital.
- Cámara de seguimiento del catéter.
- Exportación de resultados numéricos.

### Escalamiento visual

Las dimensiones físicas de la microbobina y
las deformaciones pueden ser demasiado pequeñas
para apreciarse en una visualización general.

Por este motivo se implementará:

$$
\delta_{\mathrm{visual}}
=
S\delta_{\mathrm{fisica}}
$$

Donde S representa un factor de ampliación gráfica.

Este factor no modifica los valores físicos calculados.

La interfaz distinguirá explícitamente entre:

- Deformación física calculada.
- Deformación gráfica ampliada.
- Movimiento longitudinal impuesto.
- Movimiento magnético obtenido del modelo.

---

## 21. Simulaciones científicas en Python

Se desarrollarán simulaciones independientes
para analizar cada fenómeno físico.

### Simulation 01 — Magnetic Field

- Distribución espacial del campo magnético.
- Perfiles axiales y transversales.
- Mapas bidimensionales y tridimensionales.
- Comparación entre Helmholtz y solenoide.
- Dependencia respecto a corriente y espiras.

### Simulation 02 — Magnetic Torque

- Torque en función del campo magnético.
- Torque en función de la corriente central.
- Dependencia angular.
- Energía potencial magnética.
- Mapas paramétricos de actuación.

### Simulation 03 — Catheter Mechanics

- Deflexión lateral.
- Rigidez flexional.
- Influencia del módulo de Young.
- Curvatura de la estructura.
- Equilibrio magnetomecánico no lineal.

### Simulation 04 — Fluid Dynamics

- Velocidad media.
- Número de Reynolds.
- Perfiles de velocidad bajo hipótesis definidas.
- Fuerza de arrastre.
- Influencia del caudal.
- Extensión futura mediante CFD.

### Simulation 05 — Thermal Analysis

- Resistencia eléctrica de las bobinas.
- Efecto Joule.
- Dependencia térmica de la resistividad.
- Evolución temporal de la temperatura.
- Evaluación de las condiciones de refrigeración.

---

## 22. Validación experimental

La validación del modelo comprenderá la
comparación de las predicciones computacionales
con mediciones realizadas sobre el phantom físico.

Las variables experimentales principales serán:

| Magnitud | Instrumento o método |
|---|---|
| Corriente eléctrica | Multímetro o fuente regulable |
| Voltaje | Multímetro |
| Resistencia | Multímetro |
| Campo magnético | Sensor Hall o gaussímetro |
| Temperatura | Termopar o sensor térmico |
| Caudal | Medición de volumen y tiempo |
| Desplazamiento | Cámara y análisis de imágenes |
| Ángulo de flexión | Procesamiento de imágenes |
| Geometría | Regla o calibrador |

El caudal experimental se obtendrá mediante:

$$
Q_{\mathrm{exp}}
=
\frac{\Delta V}{\Delta t}
$$

La discrepancia relativa entre los resultados
experimentales y computacionales podrá expresarse como:

$$
\varepsilon_r
=
\frac{
|X_{\mathrm{sim}}-X_{\mathrm{exp}}|
}{
|X_{\mathrm{exp}}|
}
\times100\%
$$

Esta expresión se utilizará cuando el valor
experimental sea distinto de cero.

También se evaluarán errores absolutos y
la incertidumbre de las mediciones.

---

## 23. Instalación y ejecución

### Clonar el repositorio

Una vez disponible el repositorio:

```bash
git clone https://github.com/TU-USUARIO/Magnetic-Vascular-Phantom.git

cd Magnetic-Vascular-Phantom
```

Reemplazar TU-USUARIO por el nombre de usuario
correspondiente en GitHub.

### Entorno científico de Python

```bash
python -m venv .venv
```

En Windows:

```bash
.venv\Scripts\activate
```

En Linux o WSL:

```bash
source .venv/bin/activate
```

Cuando el archivo de dependencias esté implementado:

```bash
pip install -r requirements.txt
```

### Ejecutar la interfaz web localmente

Cuando index.html se encuentre disponible:

```bash
python -m http.server 8000
```

Abrir en el navegador:

```text
http://localhost:8000
```

La versión inicial de Three.js se cargará mediante
una CDN, por lo que será necesaria una conexión
a internet.

### Publicación

La interfaz será publicada mediante GitHub Pages.

La dirección tendrá la siguiente estructura:

```text
https://TU-USUARIO.github.io/Magnetic-Vascular-Phantom/
```

---

## 24. Cronograma de desarrollo

| Etapa | Descripción | Estado |
|---|---|---|
| 01 | Documentación científica | En desarrollo |
| 02 | Modelo electromagnético | Prototipo |
| 03 | Campo magnético tridimensional | Planificado |
| 04 | Modelo de torque magnético | Prototipo |
| 05 | Modelo mecánico del catéter | Prototipo |
| 06 | Geometría tridimensional | Prototipo |
| 07 | Animación del movimiento | Prototipo |
| 08 | Modelo hidráulico avanzado | Planificado |
| 09 | Acoplamiento magnetomecánico | Planificado |
| 10 | Análisis térmico | Planificado |
| 11 | Validación experimental | Pendiente |
| 12 | Publicación en GitHub Pages | Pendiente |

---

## 25. Limitaciones del modelo

El presente proyecto constituye un modelo
experimental y computacional de carácter académico.

Las principales aproximaciones son:

- Bobinas ideales de núcleo de aire.
- Corrientes estacionarias.
- Aproximación dipolar de la microbobina.
- Material elástico lineal en la primera etapa.
- Módulo de Young supuesto.
- Geometría vascular inicialmente recta.
- Agua como fluido de referencia.
- Aproximación de pequeñas deformaciones.
- Representación simplificada del flujo.
- Ausencia inicial de contacto mecánico detallado.
- Ausencia inicial de interacción fluido-estructura
  completamente resuelta.
- Avance longitudinal impuesto en la animación inicial.

Las fuerzas magnéticas de gradiente, el efecto
mecánico de los cables y los fenómenos de contacto
serán incorporados progresivamente.

Los resultados obtenidos no constituyen una
validación clínica ni garantizan la viabilidad
de un dispositivo médico.

---

## 26. Seguridad experimental

El phantom está destinado exclusivamente
a investigación académica y pruebas de laboratorio.

Los bobinados deberán caracterizarse
eléctrica y térmicamente antes de operar.

Las fuentes de alimentación deberán utilizarse
con regulación y protección apropiadas.

La microbobina central no deberá conectarse
directamente a las tensiones máximas de las fuentes.

Todas las conexiones eléctricas deberán
permanecer aisladas del circuito hidráulico.

Las corrientes empleadas en la simulación
representan parámetros matemáticos y no
autorizaciones de operación experimental.

---

## 27. Referencias bibliográficas

1. Griffiths, D. J. (2017).
   Introduction to Electrodynamics.
   Cambridge University Press. 4th edition.

2. Jackson, J. D. (1999).
   Classical Electrodynamics.
   John Wiley & Sons. 3rd edition.

3. Landau, L. D., & Lifshitz, E. M. (1986).
   Theory of Elasticity.
   Butterworth-Heinemann. 3rd edition.

4. Batchelor, G. K. (1967).
   An Introduction to Fluid Dynamics.
   Cambridge University Press.

5. White, F. M. (2016).
   Fluid Mechanics.
   McGraw-Hill Education. 8th edition.

6. OpenStax.
   University Physics, Volume 2.
   Magnetic Forces and Fields.

   https://openstax.org/books/university-physics-volume-2/pages/11-5-force-and-torque-on-a-current-loop

7. OpenStax.
   University Physics, Volume 2.
   The Biot–Savart Law.

   https://openstax.org/books/university-physics-volume-2/pages/12-1-the-biot-savart-law

8. OpenStax.
   University Physics, Volume 2.
   Solenoids and Toroids.

   https://openstax.org/books/university-physics-volume-2/pages/12-6-solenoids-and-toroids

9. Three.js Documentation.

   https://threejs.org/docs/

10. NumPy Documentation.

    https://numpy.org/doc/

11. SciPy Documentation.

    https://docs.scipy.org/doc/scipy/

---

## 28. Institución

**Universidad Nacional Mayor de San Marcos**

Facultad de Ciencias Físicas

Lima, Perú.

Proyecto académico de física computacional,
electromagnetismo aplicado y modelado
magnetomecánico.

---

> From electromagnetic fields to controlled mechanical motion:
> a computational approach to magnetic vascular navigation.
