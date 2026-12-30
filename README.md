<a href="https://timhoetzel.github.io/"><img alt="Tim Hötzel, Master Wirtschaftsinformatik an der HTW Berlin, Werkstudent Applikationsentwicklung bei Mercedes-Benz. Zur Webseite" src="assets/kopf.png" width="100%"></a>

Ich entwickle Webanwendungen und Apps und betreibe sie selbst, vom Code bis zum eigenen Server.

[Webseite](https://timhoetzel.github.io/) | [LinkedIn](https://www.linkedin.com/in/tim-h%C3%B6tzel-a1b942299/)

## Projekte

<a href="https://github.com/timhoetzel/tyn-sticker-printing"><img alt="Sticker-App: Freunde laden Bilder hoch, ich gebe sie frei, mein Laserdrucker macht Sticker daraus. Python, Flask, SQLite, nginx, CUPS und Docker Compose" src="assets/projekt-sticker.png" width="100%"></a>

<p align="center">
<a href="https://github.com/timhoetzel/aktivitaeten-berlin"><img alt="Umme Ecke, Android-App: Ein Pfeil führt dich zum nächsten Späti" src="assets/projekt-umme-ecke.png" width="49%"></a>
<a href="https://github.com/timhoetzel/timhoetzel.github.io"><img alt="Webseite: Mein Lebenslauf als Kletterroute, gebaut mit p5.js und Three.js" src="assets/projekt-webseite.png" width="49%"></a>
</p>

Umme Ecke kannst du ohne Installation [im Browser ausprobieren](https://timhoetzel.github.io/aktivitaeten-berlin/demo/).

## So läuft die Sticker-App

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architektur-dark.png"><img alt="Architektur: Browser, nginx, Flask-App mit SQLite, CUPS, Drucker" src="assets/architektur-light.png" width="100%"></picture>

Sie läuft auf einem alten Mini-PC mit 4 GB RAM. Vier Container genügen dafür, für Kubernetes ist das Projekt zu klein. Die Container haben keine Sonderrechte, nginx bremst Login-Versuche, und Trivy sucht nach bekannten Lücken. 33 automatische Tests prüfen die Regeln.

Kubernetes habe ich in einem eigenen Projekt ausprobiert: Terraform installiert Argo CD im Cluster, und Argo CD übernimmt jede Änderung aus Git.
