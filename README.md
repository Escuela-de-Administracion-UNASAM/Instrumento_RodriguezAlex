# Instrumento_RodriguezSalcedo

Generador de cuestionario Likert (1-5) a partir de variables, dimensiones e indicadores, con imagenes JPG y confidencialidad DL

## Autor
Alex Rodriguez Salcedo - Escuela de Administración - UNASAM

## ¿Qué hace?
Es un generador de cuestionarios Likert: usted crea el cuestionario, envía el enlace, recibe las respuestas y las exporta para analizarlas.

1. Escribes tu Variable, Dimensión e Indicador
2. Aceptas la confidencialidad
3. Generas preguntas automáticas con escala Likert 1-5
4. Cada opción tiene imagen JPG y cara: 😡 😕 😐 🙂 😍

## Escala Likert
1 = Totalmente en desacuerdo
2 = En desacuerdo
3 = Neutral
4 = De acuerdo
5 = Totalmente de acuerdo

## Confidencialidad
Participación voluntaria, anónima y confidencial. Solo fines académicos. Conforme a Ley N° 29733 y D.L. N° 1412. Puede retirarse en cualquier momento.

## Correlación y Contrastación en JASP
- Pearson: variables numéricas, distribución normal.
- Spearman: datos ordinales / Likert 1-5, no normales. El más usado.
- Tau B de Kendall: ordinales, muestra pequeña o muchos empates.
- En JASP: Abrir Excel > Regression > Correlation > Elegir Spearman / Pearson / Kendall > Marcar Report significance.
- H0: No existe relación significativa. H1: Sí existe relación significativa. Nivel 0.05. Si p-valor < 0.05 se rechaza H0.

## Cómo usar
Abre index.html, llena los datos y dale a Generar Cuestionario.
