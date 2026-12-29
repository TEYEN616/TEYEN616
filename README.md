<a href="https://timhoetzel.github.io/"><img alt="Tim Hötzel, Master Wirtschaftsinformatik an der HTW Berlin, Werkstudent Applikationsentwicklung bei Mercedes-Benz. Zur Webseite" src="assets/kopf.png" width="100%"></a>

Ich entwickle Webanwendungen und betreibe sie selbst, vom Code bis zum eigenen Server. [Webseite](https://timhoetzel.github.io/) | [LinkedIn](https://www.linkedin.com/in/tim-h%C3%B6tzel-a1b942299/)

### [Sticker-App](https://github.com/timhoetzel/tyn-sticker-printing)

Freunde laden Bilder hoch, ich gebe sie frei, mein Laserdrucker druckt sie auf Etikettenbögen. Die App läuft auf einem alten Mini-PC mit 4 GB RAM.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architektur-dark.png"><img alt="Architektur: Browser, nginx, Flask-App mit SQLite, CUPS, Drucker" src="assets/architektur-light.png" width="100%"></picture>

Vier Container laufen mit Docker Compose, für Kubernetes ist das Projekt zu klein. Die Container haben keine Sonderrechte, nginx bremst Login-Versuche, und Trivy sucht nach bekannten Lücken. 33 automatische Tests prüfen die Regeln, die Images werden jede Woche neu gebaut.

### Weitere Projekte

| Projekt | Worum es geht |
| :--- | :--- |
| [Umme Ecke](https://github.com/timhoetzel/aktivitaeten-berlin) | Android-App für Berlin: Ein Pfeil führt zu Fuß zum nächsten Späti. [Im Browser ausprobieren](https://timhoetzel.github.io/aktivitaeten-berlin/demo/) |
| [Persönliche Webseite](https://github.com/timhoetzel/timhoetzel.github.io) | Mein Lebenslauf als Kletterroute, mit p5.js, Three.js und GSAP |
| GitOps mit Argo CD | Terraform installiert Argo CD im Cluster, Argo CD übernimmt jede Änderung aus Git |
