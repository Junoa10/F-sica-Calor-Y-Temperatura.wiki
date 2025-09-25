<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Calor y Temperatura</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      line-height: 1.6;
      margin: 0;
      padding: 0;
      background: #f5f5f5;
      color: #333;
    }
    header {
      background: #ff5722;
      color: #fff;
      padding: 1rem;
      text-align: center;
    }
    section {
      background: #fff;
      margin: 1rem;
      padding: 1rem;
      border-radius: 8px;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }
    h2 {
      color: #ff5722;
    }
    pre {
      background: #eee;
      padding: 0.5rem;
      border-radius: 5px;
      overflow-x: auto;
    }
    .formula {
      font-family: "Courier New", monospace;
      background: #fafafa;
      padding: 0.5rem;
      border-left: 4px solid #ff5722;
      margin: 0.5rem 0;
    }
  </style>
</head>
<body>
  <header>
    <h1>Calor y Temperatura</h1>
    <p>Teoría, fórmulas, ejemplos y ejercicios</p>
  </header>

  <section>
    <h2>🌡 Teoría: Calor y Temperatura</h2>
    <p>
      La <b>temperatura</b> es la medida del grado de agitación de las partículas
      que forman un cuerpo. Se mide en grados Celsius (°C), Kelvin (K) o Fahrenheit (°F).
    </p>
    <p>
      El <b>calor</b> es la energía que se transfiere de un cuerpo a otro debido a la
      diferencia de temperatura. Siempre fluye desde el cuerpo más caliente al más frío,
      hasta que ambos llegan al equilibrio térmico.
    </p>
    <p>
      La unidad de calor en el Sistema Internacional es el <b>Joule (J)</b>, aunque
      también se usa la <b>caloría (cal)</b>. La relación es:
    </p>
    <div class="formula">1 cal = 4.186 J</div>
  </section>

  <section>
    <h2>📐 Fórmulas de conversión</h2>
    <p>Para trabajar con diferentes escalas de temperatura usamos estas relaciones:</p>
    <div class="formula">°F = (9/5) · °C + 32</div>
    <div class="formula">°C = (5/9) · (°F - 32)</div>
    <div class="formula">K = °C + 273</div>
    <div class="formula">°C = K - 273</div>
    <p>
      El Kelvin es la unidad oficial de temperatura en el Sistema Internacional y
      siempre se mide desde el <b>cero absoluto</b> (0 K), el punto donde las partículas
      dejan de moverse.
    </p>
  </section>

  <section>
    <h2>🔥 Calor específico</h2>
    <p>
      Cada material tiene un valor característico llamado <b>calor específico (c)</b>,
      que indica cuánta energía necesita 1 kg de esa sustancia para aumentar su
      temperatura en 1 °C.
    </p>
    <div class="formula">Q = m · c · (T<sub>f</sub> - T<sub>i</sub>)</div>
    <p>
      Donde: <br>
      - Q: calor (J) <br>
      - m: masa (kg) <br>
      - c: calor específico (J/kg·°C) <br>
      - T<sub>f</sub> y T<sub>i</sub>: temperaturas final e inicial
    </p>
    <h3>Fórmulas despejadas</h3>
    <div class="formula">m = Q / (c · ΔT)</div>
    <div class="formula">T<sub>f</sub> = T<sub>i</sub> + Q / (m · c)</div>
    <div class="formula">T<sub>i</sub> = T<sub>f</sub> - Q / (m · c)</div>
  </section>

  <section>
    <h2>✅ Ejemplos resueltos</h2>
    <p><b>Ejemplo 1 – Hallar Q:</b> 2 kg de agua (c = 4186 J/kg·°C) de 20 °C a 50 °C.</p>
    <pre>Q = 2 · 4186 · (50 - 20) = 251,160 J</pre>

    <p><b>Ejemplo 2 – Hallar m:</b> 100,000 J en una sustancia (c = 500 J/kg·°C), de 25 °C a 45 °C.</p>
    <pre>m = 100,000 / (500 · 20) = 10 kg</pre>

    <p><b>Ejemplo 3 – Hallar T<sub>f</sub>:</b> 41,860 J en 2 kg de agua (c = 4186 J/kg·°C) desde 25 °C.</p>
    <pre>Tf = 25 + 41,860 / (2 · 4186) = 30 °C</pre>

    <p><b>Ejemplo 4 – Hallar T<sub>i</sub>:</b> 3 kg (c = 900 J/kg·°C), recibe 40,500 J y termina en 35 °C.</p>
    <pre>Ti = 35 - (40,500 / (3 · 900)) = 20 °C</pre>
  </section>

  <section>
    <h2>📝 Ejercicios propuestos</h2>
    <p>Resuelve los siguientes sin ayuda de la solución:</p>
    <ol>
      <li>3 kg de agua (c = 4186 J/kg·°C), de 15 °C a 65 °C. Hallar Q.</li>
      <li>Un bloque recibe 45,000 J (c = 900 J/kg·°C), de 20 °C a 40 °C. Hallar m.</li>
      <li>12,558 J en 1.5 kg de agua (c = 4186 J/kg·°C), parte de 20 °C. Hallar Tf.</li>
      <li>Una sustancia (m = 4 kg, c = 500 J/kg·°C) pierde 40,000 J y queda a 10 °C. Hallar Ti.</li>
      <li>Barra metálica (2.5 kg, c = 460 J/kg·°C), de 25 °C a 75 °C. Hallar Q.</li>
    </ol>
  </section>
</body>
</html>
