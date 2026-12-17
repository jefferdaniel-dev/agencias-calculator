<div align="center">

<img src="docs/readme/portada.svg" alt="Calculadora de Agencias: verifica que cada agencia cobre lo que debe según Sabre" width="100%">

<p><b>Verifica que cada agencia cobre lo que debe según Sabre.</b><br>Programa de consola en Python para QA de marketplaces de viajes. Recalcula puntos + plata, promocodes, TA y FEE de vuelos, DropOff de autos, MarkUp y conversión de moneda.</p>

<p>
<img src="https://img.shields.io/badge/Python-7AA2F7?style=flat-square&logo=python&logoColor=1A1B26" alt="Python">
<img src="https://img.shields.io/badge/JSON-E0AF68?style=flat-square&logo=json&logoColor=1A1B26" alt="JSON">
<img src="https://img.shields.io/badge/ExchangeRate_API-E0AF68?style=flat-square" alt="ExchangeRate API">
<img src="https://img.shields.io/badge/Windows-7DCFFF?style=flat-square&logo=windows&logoColor=1A1B26" alt="Windows">
</p>

<a href="#-así-se-ve">🎬 Así se ve</a> · <a href="#-qué-hace">✨ Qué hace</a> · <a href="#️-cómo-funciona">⚙️ Cómo funciona</a> · <a href="#-empezar">🚀 Empezar</a> · <a href="#-estructura">📁 Estructura</a>

</div>

## 🎬 Así se ve

<p align="center"><img src="assets/demo.gif" alt="Demo: la calculadora detecta un cobro errado y luego uno correcto" width="100%"></p>

> **Datos de ejemplo.** Los nombres de agencias, valores, IDs, URLs, usuarios y contraseñas de `src/marketplaces.json` son
> ficticios (varios hacen guiño a animes) y solo muestran cómo funciona el programa. No corresponden a la configuración real de
> ninguna empresa.

## ✨ Qué hace

<table>
  <tr>
    <td width="50%">🧮 <b>Siete cálculos</b><br>Puntos + plata, promocodes, TA y FEE de vuelos, DropOff de autos, MarkUp y conversión de moneda.</td>
    <td width="50%">🔍 <b>Detecta cobros errados</b><br>Compara lo que cobra la agencia con lo calculado desde Sabre y muestra la diferencia.</td>
  </tr>
  <tr>
    <td>🏢 <b>Catálogo de agencias</b><br>Cada agencia, con sus países, vive en un JSON y se crea, edita o elimina desde la consola.</td>
    <td>📋 <b>Copia al portapapeles</b><br>El resultado, el ID, las URLs o el usuario con un comando. La contraseña se copia sin mostrarse.</td>
  </tr>
  <tr>
    <td>💱 <b>Tasas de cambio en vivo</b><br>Se consultan en línea, con valores de respaldo, y se pueden corregir a mano.</td>
    <td>⚠️ <b>Avisos al iniciar</b><br>Avisa si una agencia tiene TA fija y porcentual a la vez, o si dos agencias comparten el mismo ID.</td>
  </tr>
</table>

## ⚙️ Cómo funciona

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#24283b','primaryTextColor':'#c0caf5','primaryBorderColor':'#7aa2f7','lineColor':'#7dcfff','fontFamily':'Segoe UI, Helvetica, Arial'}}}%%
flowchart LR
    A[Cargas la agencia<br>por su código] --> B[Eliges un cálculo<br>del 1 al 7]
    B --> C[Corriges los valores<br>si hace falta]
    C --> D[Compara con<br>lo calculado desde Sabre]
    D --> E[Copias el resultado]
    J[(marketplaces.json)] --> A
    T[(Tasas de cambio)] --> C
```

El resultado muestra lo que cobra la agencia, lo calculado y la diferencia:

```text
┌─ Vuelos TA + FEE ──────────────────┐
│ Agencia                1.291,5 MXN │
│ Calculado desde Sabre  1.290   MXN │
│ Diferencia                 1,5 MXN │
│ ✘ La agencia cobra de más          │
└────────────────────────────────────┘
```

### Cálculos

| Código | Opción | Fórmula |
|---|---|---|
| `1` | Puntos + Plata en Plata | `puntos × punto + plata` |
| `2` | Puntos + Plata en Puntos | `puntos + plata ÷ punto` |
| `3` | PromoCode P+P | fijo = `P+P sin − P+P con`; % = `fijo × 100 ÷ P+P sin` |
| `4` | Vuelos TA + FEE | `Sabre + TA + FEE`, comparado con el P+P pagado |
| `5` | Autos con DropOff | DropOff = `MC + DOC` (en Europa solo `MC`); renta en Sabre = `AP − DropOff` |
| `6` | MarkUp | `precio + precio × MarkUp% + MarkUp fijo` |
| `7` | Convertir Puntos + Plata | P+P convertido a otra moneda |

- **TA** (tarifa administrativa): fija por pasajero **o** porcentual sobre la base, nunca ambas.
- **FEE**: fijo por pasajero, porcentual sobre la base, o los dos.
- **Banco Konoha Costa Rica** (`kon-cr`): en la opción `4` muestra además el cobro en CRC, porque ahí Sabre
  responde en colones.
- Puntos y plata se piden según el modo de pago de la agencia: `puntos_plata`, `solo_puntos` o
  `solo_plata`. En `solo_plata` se bloquean las opciones `1` y `2`.

### Comandos

| Comando | Qué hace |
|---|---|
| `0` | Submenú de agencias: lista, gestión y ayuda |
| `edt` | Edita la agencia cargada |
| `new` | Crea una agencia, o un país de una existente (`kon-mx`) |
| `del` | Elimina una agencia, un país o todos los países de una agencia, con confirmación |
| `id` `um` `ua` `us` `pw` | Copia ID, URL del marketplace, URL del admin, usuario o contraseña |
| `cap-id`, `kon-gt-pw` | Carga la agencia y copia el dato en un solo paso |
| `c` | Copia el valor final del último resultado |
| `m` / `cls` / `s` | Menú / limpiar pantalla / salir (pregunta si guardar los cambios) |

La contraseña se copia al portapapeles y no se muestra al consultarla.

**Números:** `10.000` es diez mil y `10,5` (o `10.5`) es diez y medio. En tasas y valores de
configuración, `17.857` se rechaza por ambiguo: se escribe `17857` o `17,857`.

**Tasas de cambio:** se consultan en [open.er-api.com](https://open.er-api.com), con valores de respaldo
si no responde. Se muestran antes de convertir y se pueden corregir a mano.

### Catálogo de agencias

`src/marketplaces.json` guarda todas las agencias. Una agencia nueva aparece en el submenú `0` apenas se
crea, y queda guardada si lo confirmas al salir con `s`.

Una agencia con varios países usa `culturas`. Lo que comparten todos se escribe una sola vez y cada país
guarda solo lo propio:

```json
"kon": {
  "nombre": "Banco Konoha",
  "modo_pago": "solo_plata",
  "culturas": {
    "gt": { "currency": "GTQ", "ta_p": 1.08 },
    "pa": { "currency": "USD", "ta_f": 15.0 }
  }
}
```

Los porcentajes se guardan como factor: `1.08` es 8 %. Al iniciar, el programa avisa si una agencia tiene
TA fija y porcentual a la vez, o si dos agencias comparten el mismo ID.

## 🚀 Empezar

Requiere Python 3.10 o superior.

```powershell
pip install -r requirements.txt
```

```powershell
cd src; python calculosAgencias.py
```

En Windows también se abre con doble clic en `calculadora.bat`. No necesita `.env`: todo vive en
`src/marketplaces.json` o se pide por consola.

### Uso rápido

1. Escribe `0` para ver las agencias y sus códigos.
2. Escribe un código para cargar la agencia, por ejemplo `cap` o `kon-gt`. Verás su ficha.
3. Elige un cálculo del `1` al `7`. Antes de calcular puedes corregir los valores que se van a usar.
4. Escribe `c` para copiar el resultado, o `x` en cualquier pregunta para cancelar.

## 📁 Estructura

```
src/
├─ calculosAgencias.py   # El programa de consola
└─ marketplaces.json     # Catálogo de agencias (datos de ejemplo)
calculadora.bat          # Abre el programa con doble clic en Windows
requirements.txt         # requests, colorama y pyperclip
assets/demo.gif          # GIF del README
```
