# Evaluación de LLMs: Precisión, Recall, F1-Score y Umbrales
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ASIR-OLA/evaluacion_llm_umbrales/blob/main/evaluacion_llm_umbrales.ipynb)
**[Español](#español) | [English](#english)**

---

## Español

Notebook práctico en Python diseñado para evaluar las respuestas de un LLM en tareas de triaje y clasificación de alertas de seguridad (SOC). Analiza cómo cambian la **Precisión**, el **Recall**, los **Falsos Positivos (FP)**, los **Falsos Negativos (FN)** y el **F1-Score** al ajustar el umbral de decisión.

### Qué incluye este proyecto
* **Dataset de prueba:** 10 alertas de seguridad (5 maliciosas y 5 benignas) con escenarios como PowerShell codificado, *prompt injection*, exfiltración DNS y tráfico legítimo.
* **Comparativa de umbrales:** Cálculo automático de la matriz de confusión y métricas clave en modo sensible (`0.30`), intermedio (`0.50`) y estricto (`0.80`) usando `pandas` y `scikit-learn`.
* **Visualización:** Gráficas con `matplotlib` para observar el *trade-off* entre Precisión y Recall en 100 umbrales continuos.
* **Integración opcional con Gemini API (`google-genai`):** Evaluación real con salida JSON estructurada (`score` de `0.0` a `1.0` y justificación breve) para comparar los scores simulados frente a los resultados del modelo.

### Cómo ejecutarlo en Google Colab
1. Abre el archivo `evaluacion_llm_umbrales.ipynb` en Google Colab.
2. *(Opcional, solo para la sección con API de Gemini)*: En el panel lateral izquierdo de Colab, ve a **Secrets** (`🔑`), añade un secreto llamado **`GEMINI_API_KEY`** con tu clave y activa el acceso al cuaderno.
3. Ejecuta las celdas en orden (`Shift + Enter`).

### Conclusión clave
En ciberseguridad no existe un único umbral ideal:
* **Primer filtro para analistas humanos (SOC):** Suele priorizarse un **Recall alto** (umbral más bajo, ej. `0.30`) para minimizar Falsos Negativos aunque aumenten las falsas alarmas.
* **Acciones automáticas (bloqueo sin revisión humana):** Suele buscarse un umbral **equilibrado o más estricto** (ej. `0.50` o superior) para proteger la Precisión y evitar interrumpir operaciones legítimas.

### Tecnologías
* Python · `pandas` · `numpy` · `scikit-learn` · `matplotlib` · `google-genai`

---

## English

A practical Python notebook designed to evaluate LLM responses for security alert triage (SOC). It demonstrates how **Precision**, **Recall**, **False Positives (FP)**, **False Negatives (FN)**, and **F1-Score** shift as you adjust the decision threshold.

### What's included
* **Test dataset:** 10 security alerts (5 malicious, 5 benign) covering scenarios such as encoded PowerShell, prompt injection, DNS exfiltration, and benign administrative traffic.
* **Threshold comparison:** Automated confusion matrix and metrics calculation across sensitive (`0.30`), balanced (`0.50`), and strict (`0.80`) thresholds using `pandas` and `scikit-learn`.
* **Visualization:** `matplotlib` plots illustrating the Precision–Recall trade-off across 100 continuous thresholds.
* **Optional Gemini API integration (`google-genai`):** Live evaluation with structured JSON output (`score` from `0.0` to `1.0` and a brief rationale) to compare simulated scores against actual model outputs.

### How to run in Google Colab
1. Open `evaluacion_llm_umbrales.ipynb` in Google Colab.
2. *(Optional, for the live Gemini API section)*: In Colab's left sidebar, open **Secrets** (`🔑`), add a secret named **`GEMINI_API_KEY`** with your API key, and enable notebook access.
3. Run the cells in order (`Shift + Enter`).

### Key takeaway
In cybersecurity, the right threshold depends on the operational context:
* **First-line SOC triage (human-in-the-loop):** A **high Recall** (lower threshold, e.g., `0.30`) is typically preferred to minimize False Negatives, accepting more false alarms for review.
* **Automated blocking (no human review):** A **balanced or stricter threshold** (e.g., `0.50` or higher) is generally favored to protect Precision and avoid disrupting legitimate activity.

### Tech stack
* Python · `pandas` · `numpy` · `scikit-learn` · `matplotlib` · `google-genai`
