# Xatbot TalentFP 2026 - Iman Noor

Aquest projecte consisteix en el desenvolupament d'un assistent virtual intel·ligent basat en la tecnologia de Google Gemini. El bot està dissenyat per respondre preguntes basant-se en el contingut real del meu portafolis professional de SMX.

## 🚀 Funcionalitats Principals
* **Scraping Recursiu:** He creat un sistema que recorre tota la meva web `inoor.inscastellbisbal.net` per extreure informació de manera automàtica.
* **Base de Coneixement en JSON:** Tota la informació extreta es guarda de manera organitzada en un fitxer anomenat `dades_iman_total.json`[cite: 2].
* **Gestió Eficient:** El codi inclou controls de seguretat com *delays* i *timeouts* per respectar el servidor de l'institut.
* **Interfície de Xat:** Integració d'un widget interactiu per a l'usuari final.

## 🛠️ Stack Tècnic
* **Llenguatge:** Python 3.x
* **Biblioteques:** BeautifulSoup4 (per extreure dades), Requests (per connectar amb la web).
* **IA:** Google Gemini Pro API.
* **Entorn:** Google Colab i GitHub per al control de versions.

## 📂 Estructura del Repositori
* `XatBot_Iman_2026.ipynb`: El codi principal amb la lògica de la IA i el Scraper.
* `dades_iman_total.json`: La base de dades amb el contingut del meu WordPress[cite: 2].
* `README.md`: Instruccions i documentació del projecte.
* `CHANGELOG.md`: Registre de canvis i millores realitzades.
