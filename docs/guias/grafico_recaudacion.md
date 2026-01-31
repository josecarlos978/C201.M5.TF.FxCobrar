# 📊 Guía de Interpretación: Gráfico "Recaudación Mensual"

## 🎯 ¿Qué es este gráfico?

El gráfico de **"Recaudación Mensual"** es un gráfico de líneas que compara dos métricas clave de tu negocio durante los **últimos 6 meses**:

1. **Línea Azul (Esperado)** - Lo que DEBERÍAS haber cobrado
2. **Línea Verde (Recaudado)** - Lo que REALMENTE cobraste

![Ejemplo de Gráfico](../recursos/grafico_recaudacion_ejemplo.png)

---

## 📈 Las Dos Curvas Explicadas

### 🔵 Curva AZUL: "Esperado" (Expected Revenue)

**¿Qué representa?**
- El monto total que **debías cobrar** en cada mes según las fechas de vencimiento de las cuotas

**¿Cómo se calcula?**
```javascript
// Para cada cuota:
// - Toma la fecha de vencimiento (dueDate)
// - Suma el monto de la cuota al mes correspondiente
// Ejemplo: Si una cuota de S/ 1,000 vence el 15 de marzo,
// se suma S/ 1,000 al mes "2026-03"
```

**Ejemplo práctico:**
- Si en marzo tienes 10 cuotas que vencen, cada una de S/ 500
- El "Esperado" de marzo será: 10 × S/ 500 = **S/ 5,000**

---

### 🟢 Curva VERDE: "Recaudado" (Collected Revenue)

**¿Qué representa?**
- El monto total que **efectivamente cobraste** en cada mes

**¿Cómo se calcula?**
```javascript
// Para cada cuota PAGADA:
// - Toma la fecha de pago (paidAt)
// - Suma el monto pagado al mes correspondiente
// Ejemplo: Si cobraste S/ 800 el 20 de marzo,
// se suma S/ 800 al mes "2026-03"
```

**Ejemplo práctico:**
- Si en marzo cobraste 8 cuotas de las 10 que vencían
- El "Recaudado" de marzo será: 8 × S/ 500 = **S/ 4,000**

---

## 🔍 ¿Qué Información me Permite Conocer?

### 1. **Eficiencia de Cobranza**

**Pregunta clave:** *¿Estoy cobrando lo que debería?*

- **Curvas cercanas** = Buena gestión de cobranza ✅
- **Curvas separadas** = Problemas de cobranza ⚠️

**Ejemplo:**
```
Mes: Marzo 2026
Esperado: S/ 9,000
Recaudado: S/ 7,500
Diferencia: S/ 1,500 (16.7% de morosidad)
```

---

### 2. **Tendencias de Pago**

**Pregunta clave:** *¿Los clientes pagan a tiempo o con retraso?*

**Escenarios:**

#### Escenario A: Pago Puntual ✅
```
Enero:  Esperado S/ 8,000 | Recaudado S/ 7,800
Febrero: Esperado S/ 7,500 | Recaudado S/ 7,200
Marzo:  Esperado S/ 9,000 | Recaudado S/ 8,700
```
→ **Interpretación:** Clientes pagan casi todo a tiempo (≈95%)

#### Escenario B: Morosidad Alta ⚠️
```
Enero:  Esperado S/ 8,000 | Recaudado S/ 5,000
Febrero: Esperado S/ 7,500 | Recaudado S/ 4,500
Marzo:  Esperado S/ 9,000 | Recaudado S/ 5,500
```
→ **Interpretación:** Solo cobras ~60%, necesitas mejorar cobranza

#### Escenario C: Recuperación de Atrasos 📈
```
Enero:  Esperado S/ 8,000 | Recaudado S/ 10,000
```
→ **Interpretación:** Cobraste más de lo esperado = recuperaste deudas atrasadas

---

### 3. **Identificar Meses Problemáticos**

**Pregunta clave:** *¿En qué meses tengo más problemas de cobranza?*

**Cómo identificarlos:**
- Busca los meses donde la **brecha entre curvas es mayor**
- Esos son los meses con más morosidad

**Ejemplo visual:**
```
Enero:   ████████ (Esperado) vs ███████ (Recaudado) → Brecha pequeña ✅
Febrero: ████████ (Esperado) vs ████ (Recaudado)    → Brecha GRANDE ⚠️
Marzo:   ████████ (Esperado) vs ██████ (Recaudado)  → Brecha media ⚠️
```

**Acción:** Investiga qué pasó en febrero (¿clientes específicos? ¿tipo de servicio?).

---

### 4. **Proyección de Flujo de Caja**

**Pregunta clave:** *¿Cuánto dinero puedo esperar cobrar el próximo mes?*

**Análisis:**
- Observa el **patrón histórico** de la diferencia entre curvas
- Calcula el **porcentaje promedio de cobranza**

**Ejemplo:**
```
Promedio de cobranza últimos 6 meses:
- Enero:   95% (7,800 / 8,000)
- Febrero: 93% (7,000 / 7,500)
- Marzo:   83% (7,500 / 9,000)
- Abril:   76% (6,500 / 8,500)
- Mayo:    79% (5,500 / 7,000)
- Junio:   74% (7,000 / 9,500)

Promedio: 83%

Si en julio esperas cobrar S/ 10,000:
Proyección realista: S/ 10,000 × 83% = S/ 8,300
```

---

### 5. **Estacionalidad de Pagos**

**Pregunta clave:** *¿Hay meses donde los clientes pagan mejor o peor?*

**Patrones comunes:**
- **Fin de año (Dic):** Mejor cobranza (aguinaldos, cierre fiscal)
- **Inicio de año (Ene-Feb):** Peor cobranza (gastos de fiestas)
- **Mitad de año (Jun-Jul):** Variable (depende del sector)

---

## 📊 Cómo Leer el Gráfico Paso a Paso

### Paso 1: Observa la Distancia entre Curvas

```
Curvas MUY CERCANAS:
████████ (Azul)
████████ (Verde)
→ Excelente cobranza (>90%)

Curvas SEPARADAS:
████████ (Azul)
████     (Verde)
→ Problemas de cobranza (<70%)
```

### Paso 2: Identifica Tendencias

**Tendencia Positiva ✅**
```
Mes 1: Brecha 20%
Mes 2: Brecha 15%
Mes 3: Brecha 10%
→ La cobranza está MEJORANDO
```

**Tendencia Negativa ⚠️**
```
Mes 1: Brecha 10%
Mes 2: Brecha 15%
Mes 3: Brecha 25%
→ La cobranza está EMPEORANDO
```

### Paso 3: Busca Anomalías

**Pico en Recaudado (Verde por encima de Azul):**
```
      ████ (Verde)
    ████   (Azul)
```
→ Cobraste deudas atrasadas de meses anteriores

**Caída brusca:**
```
████████ → ████ → ████████
```
→ Problema puntual en ese mes (investigar causa)

---

## 💡 Decisiones que Puedes Tomar

### Si la Brecha es GRANDE (>30%)

**Acciones inmediatas:**
1. ✅ Revisar clientes con mayor morosidad
2. ✅ Enviar recordatorios de pago
3. ✅ Ofrecer facilidades de pago
4. ✅ Evaluar políticas de crédito

### Si la Brecha es MODERADA (15-30%)

**Acciones preventivas:**
1. ✅ Mejorar seguimiento de vencimientos
2. ✅ Automatizar recordatorios
3. ✅ Analizar clientes recurrentes en mora

### Si la Brecha es PEQUEÑA (<15%)

**Acciones de optimización:**
1. ✅ Mantener las buenas prácticas
2. ✅ Buscar reducir aún más la brecha
3. ✅ Documentar procesos exitosos

---

## 🧮 Fórmulas Útiles

### Tasa de Cobranza Mensual
```
Tasa = (Recaudado / Esperado) × 100

Ejemplo:
Recaudado: S/ 7,500
Esperado: S/ 9,000
Tasa = (7,500 / 9,000) × 100 = 83.3%
```

### Morosidad Mensual
```
Morosidad = Esperado - Recaudado

Ejemplo:
Esperado: S/ 9,000
Recaudado: S/ 7,500
Morosidad = S/ 1,500
```

### Porcentaje de Morosidad
```
% Morosidad = ((Esperado - Recaudado) / Esperado) × 100

Ejemplo:
% Morosidad = ((9,000 - 7,500) / 9,000) × 100 = 16.7%
```

---

## 🎯 Casos de Uso Prácticos

### Caso 1: Reunión con Gerencia

**Pregunta:** *"¿Cómo va la cobranza?"*

**Respuesta basada en el gráfico:**
> "En los últimos 6 meses, nuestra tasa promedio de cobranza es del 83%. 
> Identificamos que abril y mayo tuvieron las mayores brechas (24% y 21% respectivamente).
> Implementamos acciones correctivas y en junio mejoramos a 74%."

### Caso 2: Planificación Financiera

**Pregunta:** *"¿Cuánto dinero tendré disponible el próximo mes?"*

**Análisis:**
```
Cuotas que vencen en julio: S/ 12,000
Tasa histórica de cobranza: 83%
Proyección realista: S/ 12,000 × 0.83 = S/ 9,960
```

### Caso 3: Evaluación de Políticas

**Pregunta:** *"¿Funcionó el nuevo proceso de cobranza?"*

**Comparación:**
```
ANTES (Ene-Mar): Tasa promedio 90%
DESPUÉS (Abr-Jun): Tasa promedio 76%
→ El nuevo proceso NO está funcionando, revertir cambios
```

---

## ⚙️ Detalles Técnicos del Gráfico

### Periodo Mostrado
- **Últimos 6 meses** desde la fecha FIN del rango seleccionado
- Si seleccionas rango: 2026-01-01 a 2026-06-30
- El gráfico mostrará: Enero, Febrero, Marzo, Abril, Mayo, Junio

### Cálculo del "Esperado"
```javascript
// Código real del dashboard.js (líneas 857-864)
cuotasTodas.forEach((q) => {
  if (!q.dueDate) return;
  const key = String(q.dueDate).slice(0, 7); // "2026-03"
  if (map.has(key)) {
    map.get(key).expected += Number(q.amount || 0);
  }
});
```

### Cálculo del "Recaudado"
```javascript
// Código real del dashboard.js (líneas 866-874)
cuotasTodas
  .filter((q) => q.status === "PAGADA" && q.paidAt)
  .forEach((q) => {
    const key = String(q.paidAt).slice(0, 7); // "2026-03"
    if (map.has(key)) {
      map.get(key).collected += Number(q.paidAmount || q.amount || 0);
    }
  });
```

---

## 🚀 Mejores Prácticas

### 1. Revisa el Gráfico Semanalmente
- Identifica tendencias temprano
- Toma acciones correctivas rápido

### 2. Combina con Otros Indicadores
- Usa junto con "Estado de Cuotas"
- Revisa la tabla de "Comprobantes Pendientes"
- Analiza las "Alertas Automáticas"

### 3. Documenta Acciones
- Anota qué hiciste cuando la brecha aumentó
- Registra qué funcionó para reducir morosidad

### 4. Establece Metas
```
Meta: Mantener brecha < 15%
Alerta amarilla: Brecha 15-25%
Alerta roja: Brecha > 25%
```

---

## ❓ Preguntas Frecuentes

### ¿Por qué el Recaudado puede ser MAYOR que el Esperado?

**Respuesta:** Porque cobraste deudas de meses anteriores.

**Ejemplo:**
- En marzo vencían S/ 8,000
- Pero también cobraste S/ 3,000 de deudas de enero y febrero
- Total recaudado en marzo: S/ 11,000

---

### ¿El gráfico incluye cuotas anuladas?

**No.** Solo considera:
- Esperado: Cuotas con estado PENDIENTE, VENCIDA o PAGADA
- Recaudado: Solo cuotas con estado PAGADA

---

### ¿Cómo afecta el rango de fechas al gráfico?

El gráfico siempre muestra los **últimos 6 meses** desde la fecha FIN del rango seleccionado.

**Ejemplo:**
- Rango: 2026-01-01 a 2026-06-30
- Gráfico muestra: Ene, Feb, Mar, Abr, May, Jun

- Rango: 2026-01-01 a 2026-03-31
- Gráfico muestra: Oct-2025, Nov-2025, Dic-2025, Ene-2026, Feb-2026, Mar-2026

---

## 📌 Resumen Ejecutivo

| Aspecto | Información que Proporciona |
|---------|----------------------------|
| **Eficiencia** | ¿Cobro lo que debería? |
| **Tendencias** | ¿Mejora o empeora mi cobranza? |
| **Problemas** | ¿Qué meses tienen más morosidad? |
| **Proyección** | ¿Cuánto cobraré el próximo mes? |
| **Estacionalidad** | ¿Hay patrones en los pagos? |

**Regla de Oro:**
> Cuanto más **cercanas** estén las dos curvas, mejor es tu gestión de cobranza.

---

## 🎓 Conclusión

El gráfico de "Recaudación Mensual" es una herramienta poderosa para:
- ✅ Monitorear la salud financiera de tu negocio
- ✅ Identificar problemas de cobranza temprano
- ✅ Tomar decisiones basadas en datos
- ✅ Proyectar flujo de caja con mayor precisión

**Úsalo regularmente** junto con las otras herramientas del dashboard para mantener un control efectivo de tus cuentas por cobrar.
