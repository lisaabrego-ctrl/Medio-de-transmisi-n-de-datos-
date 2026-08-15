# Comparación de Medios de Transmisión

## 📄 Lic. Lisa Abrego | Cédula: 4-826-1783

Estudiante de Informática y Énfasis en Ciberseguridad con interés en el diseño, instalación y administración de infraestructura de redes de datos y telecomunicaciones.

---

# Comparativa de Medios de Transmisión Guiados y No Guiados (Inalámbricos)

## 📝 Resumen

Los medios de transmisión constituyen el canal físico o espacio a través del cual se propagan las señales portadoras de información entre dispositivos comunicantes. Se clasifican fundamentalmente en **guiados**, donde las ondas viajan a través de un cable conductor, y **no guiados**, donde la transmisión se realiza por el aire o el espacio libre mediante ondas electromagnéticas. Este trabajo analiza las características, aplicaciones, ventajas y limitaciones de cada tipo, así como una comparación detallada de los cables más utilizados: par trenzado, coaxial y fibra óptica. Se concluye que la elección del medio depende del ancho de banda requerido, la distancia, el presupuesto, la resistencia a interferencias y la movilidad necesaria en cada escenario.

## 🧱 Palabras clave

cable coaxial, fibra óptica, medio guiado, medio no guiado, par trenzado

---

## 🚦 Introducción

En todo sistema de comunicaciones existe un emisor, un receptor y un **medio de transmisión** que hace de puente entre ambos. Según la naturaleza del canal, se distinguen dos grandes familias: los **medios guiados** —como el par trenzado, el cable coaxial y la fibra óptica— que conducen las señales a lo largo de una trayectoria física definida; y los **medios no guiados** —ondas de radio, microondas, satélite, infrarrojo— que propagan la señal a través del aire o el vacío sin guía física.

Cada medio presenta diferencias sustanciales en ancho de banda, atenuación, inmunidad a interferencias, costo y facilidad de instalación. El objetivo de este trabajo es describir y comparar estas propiedades para facilitar la selección adecuada según los requisitos de cada proyecto de red.

---

## 🏆 Desarrollo y Análisis de Contenido

### 🛡️ Medios de Transmisión Guiados

- **Características generales:** Utilizan un conductor físico para conducir la señal; la transmisión se realiza en una trayectoria definida, lo que limita su propagación al recinto del cable. En cables de cobre, la señal viaja como impulso eléctrico; en fibra óptica, como pulsos de luz. Ofrecen mayor estabilidad y confinamiento de la señal.
- **Usos:** Redes locales de oficinas y hogares, cableado estructurado empresarial, enlaces de campus, televisión por cable, redes troncales de telecomunicaciones y conexiones de alta velocidad entre centros de datos.
- **Ventajas:** Mayor ancho de banda disponible, menor vulnerabilidad a interferencias respecto a medios inalámbricos, mayor seguridad (la señal no se propaga libremente), rendimiento predecible y controlado.
- **Desventajas:** Dependencia de infraestructura física, costo de instalación y tendido, menor movilidad, atenuación de señal según distancia y materiales, dificultad de reubicación.

### 🛣️ Medios de Transmisión No Guiados (Inalámbricos)

- **Características generales:** No requieren conductor físico; la señal se propaga por el aire o el espacio libre en forma de ondas electromagnéticas. Utilizan frecuencias del espectro radioeléctrico y pueden requerir o no línea de visión directa.
- **Usos:** Conexiones Wi-Fi, redes móviles (4G/5G), Bluetooth, enlaces por microondas entre torres, comunicaciones satelitales, mandos por infrarrojo, conexiones temporales o en zonas de difícil cableado.
- **Ventajas:** Movilidad y libertad de ubicación, cobertura en zonas de difícil acceso, rápida instalación sin obra civil, escalabilidad y cobertura amplia.
- **Desventajas:** Mayor vulnerabilidad a interferencias electromagnéticas y condiciones atmosféricas, menor seguridad si no se cifra, ancho de banda compartido y generalmente menor que en fibra, alcance limitado según potencia.

---

## 💻 Cuadro Comparativo de Medios Guiados

| Tipo de medio               | Características principales | Usos | Certificaciones / Normas | Ejemplos |
|-----------------------------|-----------------------------|------|--------------------------|----------|
| **Fibra óptica** | Transmite pulsos de luz por núcleo de vidrio o plástico; ancho de banda extremadamente alto; atenuación muy baja; inmune a interferencias electromagnéticas | Internet de alta velocidad, redes troncales, centros de datos, enlaces entre ciudades, FTTH | TIA/EIA-568, ITU-T, ISO/IEC 11801 | Redes ISP, enlaces campus, cableado submarino |
| **Cable de par trenzado** | Pares de hilos de cobre trenzados para reducir diafonía; existen apantallados (STP) y no apantallados (UTP); clasificados por categorías (5e, 6, 6A, 7, 8) | Redes Ethernet domésticas y empresariales, telefonía, conexiones de corta distancia | TIA/EIA-568A/B, IEEE 802.3, ISO/IEC 11801 | Conexiones de PC a switch, cableado de oficinas |
| **Cable coaxial** | Conductor central de cobre, aislante dieléctrico, malla conductora y cubierta exterior; buena inmunidad al ruido; ancho de banda medio-alto | Televisión por cable, redes de distribución de señales, enlaces de media distancia, sistemas de vídeo | DOCSIS, IEC, SCTE | Antenas comunitarias, cable TV, enlaces de barrio |

> Fuente: Elaborado a partir de EcuRed, Facultad de Ingeniería UNAM y comparativas de redes.

---

## 🚀 Conclusión

Los **medios guiados** ofrecen superior rendimiento, seguridad y estabilidad, especialmente la fibra óptica, que hoy representa la tecnología de mayor capacidad para enlaces de media y larga distancia. El par trenzado sigue siendo la opción dominante para cableado interno por su bajo costo y facilidad de manejo, mientras que el coaxial mantiene vigencia en distribución de señales de televisión. Por su parte, los **medios no guiados** resultan insustituibles cuando se requiere movilidad o cobertura en zonas donde el cableado es impracticable. En la práctica, las redes modernas combinan ambos tipos: fibra como columna vertebral y soluciones inalámbricas para el acceso final del usuario. La decisión adecuada depende de un equilibrio entre rendimiento, presupuesto y movilidad requerida.

---

## ✨ Referencias

> Daza Ramírez, F. (2009). *Ponchado de cables*. El Cid Editor. https://elibro.net/es/lc/oteima/titulos/28977
>
> EcuRed. (2025). *Medios guiados y no guiados*. http://www.ecured.cu/index.php/Medios_Guiados_y_no_Guiados
>
> Forouzan, B. A. (2014). *Fundamentos de redes*. McGraw-Hill.
>
> Tanenbaum, A. S., & Wetherall, D. J. (2018). *Redes de computadoras* (5.ª ed.). Pearson.
>
> UNAM, Facultad de Ingeniería. *Medios de transmisión — Guía de estudio*. https://aulavirtual.fio.unam.edu.ar/mod/book/view.php?chapterid=9812
