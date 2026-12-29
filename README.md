<a href="https://timhoetzel.github.io/"><img alt="Tim Hötzel, Master Wirtschaftsinformatik an der HTW Berlin, Werkstudent Applikationsentwicklung bei Mercedes-Benz. Zur Webseite" src="assets/kopf.png" width="100%"></a>

Ich entwickle Webanwendungen und betreibe sie selbst, vom Code bis zum eigenen Server. [Webseite](https://timhoetzel.github.io/) | [LinkedIn](https://www.linkedin.com/in/tim-h%C3%B6tzel-a1b942299/)

### Ausgewähltes Projekt: [Sticker-App](https://github.com/timhoetzel/tyn-sticker-printing)

Freunde laden Bilder hoch, ich gebe sie frei, mein Laserdrucker druckt sie auf Etikettenbögen. Die App läuft auf einem alten Mini-PC mit 4 GB RAM.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architektur-dark.png"><img alt="Architektur: Browser, nginx, Flask-App mit SQLite, CUPS, Drucker" src="assets/architektur-light.png" width="100%"></picture>

- **Docker Compose statt Kubernetes:** Für vier Container wäre ein Cluster nur Ballast.
- **Sicherheit:** Container ohne Sonderrechte, Login-Drosselung, Content-Security-Policy, Trivy-Scan.
- **Qualität:** 33 automatische Tests, Images werden wöchentlich neu gebaut.

### Weitere Projekte

- **Kubernetes mit GitOps:** Terraform installiert Argo CD im Cluster, Argo CD übernimmt jede Änderung aus dem Git.
- **[Persönliche Webseite](https://github.com/timhoetzel/timhoetzel.github.io):** Kletterroute, 3D-Bausatz und Stickerbogen mit p5.js, Three.js und GSAP.
