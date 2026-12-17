# SPEC — El grado se escucha (el-grado-se-escucha) v1.0.0

Agendado: lun 17 may 2027, 19:00 (Semana de sonidos) CST, 5 redes (FB Página «Reox Lab», IG, Threads, YouTube @reoxlab, X) + TikTok en tanda posterior. Estado: agendado-con-SPEC, sin construir.

## Referencia interna (no citar en vídeo ni textos)
Reel compartido por Francisco 2026-12-15: https://www.instagram.com/reel/DeHm68YqkNz/ — polinomios de grados 3-6 sonificados, altura = tono. Solo referencia interna; sin leyenda de crédito pública. Polinomios, coeficientes y síntesis propios: no copiar los del autor.

## Concepto
Polinomios propios de grados 1 a 7 sonificados en secuencia: la curva se dibuja de izquierda a derecha y su altura manda el tono (mapeo logarítmico a frecuencia, rango audible fijo). Cada grado añade un giro audible: la recta sube sin girar, la parábola gira una vez, la cúbica dos, y así hasta el grado 7 con seis giros. Gancho 0-3 s: grado 7 sonando con la pregunta «¿cuántas veces gira un polinomio de grado 7?» y promesa de la cifra. Bucle abierto al entrar al contraste (grado 1 contra grado 7) que el conteo final cumple.

## Cifra medida (verificar por código, no de memoria)
Para cada grado n = 1..7, con coeficientes propios elegidos para que todos los extremos sean reales y visibles en el intervalo:
- Extremos (máximos + mínimos) contados numéricamente desde la derivada: deben ser n-1.
- Puntos de inflexión contados desde la segunda derivada: n-2 (para n >= 2).
- Giros audibles contados en el WAV final (cambios de signo de la pendiente del tono extraído por FFT/estimación de frecuencia): deben coincidir con n-1.
Tabla en pantalla al cierre: grado, extremos, inflexiones. La promesa del gancho se cumple con el 6 del grado 7.

## Producción
- Python en Magi, síntesis propia (seno con envolvente suave, sin samples ajenos); audio obligatorio, tema musical CC0 propio de fondo bajo la sonificación o solo sonificación si compite — decidir al construir y dejarlo anotado.
- 1080x1920, 30 fps, 45-48 s, español, sistema métrico, logo v2 circuito dorado en cabecera, tarjeta de suscripción solo al final.
- Fórmula de cada polinomio en pantalla, término dominante iluminado; fragmento de código breve a mitad (1-6 líneas), archivo completo en repo.
- Repos: Gitea privado fpena/el-grado-se-escucha + GitHub público reoxlab/el-grado-se-escucha, rama dev, nunca push a main.
- Textos de publicación por red al construir, aprobación de Francisco antes de programar; X <= 280 caracteres.
