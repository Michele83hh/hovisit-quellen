# Quellcode der Bestandteile Dritter – HovisIT E-Rechnung und HovisIT E-Rechnung Prüfen

Anbieter der Programme: HovisIT Solutions GmbH, Guipavasring 24, 22885 Barsbüttel,
support@hovisit.de.

Dieses Repository stellt den **unveränderten Quellcode der Bestandteile Dritter** bereit, die in
den Programmen „HovisIT E-Rechnung“ und „HovisIT E-Rechnung Prüfen“ enthalten sind und unter
LGPL, GPL (mit Classpath Exception), MPL oder EPL stehen (Lizenzbedingungen Abschnitt 6 Abs. 3).
Es enthält **keinen** Programmcode von HovisIT.

Die Archive liegen als Dateien des Releases (rechts unter „Releases“). `SHA256SUMS.txt` nennt je
Datei die SHA-256-Prüfsumme, die Größe in Bytes und den Namen.

| Bestandteil | Version | Lizenz | Datei(en) | Herkunft |
|---|---|---|---|---|
| Qt (qtbase, qtsvg, qtimageformats) | 6.12.0 | LGPLv3 / GPLv3 | `q*-everywhere-src-6.12.0.zip` | download.qt.io |
| PySide6 / Shiboken6 | 6.12.0 | LGPLv3 / GPLv3 | `pyside-setup-everywhere-src-6.12.0.zip` | download.qt.io |
| Eclipse Temurin (OpenJDK) | 21.0.12.1+1 | GPLv2 mit Classpath Exception | `OpenJDK21U-jdk-sources_21.0.12.1_1.tar.gz` | github.com/adoptium |
| Saxon-HE | 12.10 | MPL 2.0 | `Saxon-HE-12.10-sources.jar` | Maven Central |
| Mozilla Rhino | 1.7.15.1 | MPL 2.0 | `rhino-1.7.15.1-sources.jar` | Maven Central |
| dom4j | 2.1.4 | dom4j-Lizenz (BSD-artig) | `dom4j-2.1.4-sources.jar` | Maven Central |
| stax-utils | 20070216 | BSD | `stax-utils-20070216-sources.jar` | Maven Central |
| xmlresolver | 5.3.3 | Apache 2.0 | `xmlresolver-5.3.3-sources.jar` | Maven Central |
| Module des Mustang-CLI 2.26.0 (83 Artefakte, u. a. veraPDF 1.30.2 MPL 2.0, logback EPL 2.0) | siehe Dateiname | je Artefakt | `*-sources.jar` | Maven Central |

Mustang selbst: https://github.com/ZUGFeRD/mustangproject/tree/core-2.26.0 (Apache 2.0).

Gewählte Lizenz bei Mehrfachlizenzierung: veraPDF und Saxon-HE unter MPL 2.0, logback unter
EPL 2.0. Der Quellcode der Bestandteile unter der Eclipse Public License 2.0 ist unter dieser
Lizenz erhältlich.

Zusätzlich bietet HovisIT jedem Dritten an, diesen Quellcode mindestens drei Jahre nach der
letzten Auslieferung der jeweiligen Programmversion auf einem üblichen Datenträger gegen
Erstattung der reinen Kopierkosten zu überlassen. Anfrage an support@hovisit.de.

Stand: 30.11.2026. Übergangsweise hier, bis die neue Website von HovisIT steht.
