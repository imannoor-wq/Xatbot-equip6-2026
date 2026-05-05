# Historial de Canvis - Iman Noor

## [1.1.0] - 2026-05-05
### Afegit
* **Implementació de Scraping:** Creat l'script per analitzar les pàgines del meu portafolis[cite: 1].
* **Robustesa:** Afegit un sistema de `time.sleep(0.3)` per evitar bloquejos de l'IP del servidor[cite: 1].
* **Gestió d'Errors:** Implementació de blocs `try-except` per evitar que el programa s'aturi si un enllaç falla[cite: 1].
* **Generació de JSON:** Primera exportació completa de dades a `dades_iman_total.json`[cite: 2].

### Canviat
* Millora de la neteja de dades per evitar capturar menús i publicitat, centrant-me en el contingut dels reptes i mòduls[cite: 1].
* Configuració de la API Key de Gemini mitjançant els *Secrets* de Google Colab per major seguretat[cite: 1].
