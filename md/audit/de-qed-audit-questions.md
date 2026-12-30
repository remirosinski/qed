# Auditieren mit dem QED

Das folgende Auditraster prüft ein digitales Projekt anhand der 8+1 Gesetze auf Herz und Nieren. Jedes Gesetz stellt darin einige Diagnosefragen und schlägt seine Hebel vor, Ansatzpunkte für Maßnahmen und keine Einstellungen im Cockpit. 2 Nutzungen, je nach verfügbarer Zeit: das bloße Lesen der Fragen, das schon genügt, um sichtbar zu machen, was niemand angeschaut hatte, und die Bewertung von 0 bis 5 für jedes Gesetz, die das Profil des Projekts ergibt und es erlaubt, es 6 Monate später mit sich selbst zu vergleichen.

Es eignet sich auch für die Nutzung, die dieses Buch für sich beansprucht: Geben Sie seinen Text einem Assistenten, zusammen mit dem, was Sie über Ihr Projekt wissen, und bitten Sie ihn, nachdem Sie selbst geantwortet haben, seinerseits zu antworten, um zu sehen, was er findet. Sie behalten die Entscheidung, er führt die Liste. Bevor Sie ihm Ihr Projekt anvertrauen, entfernen Sie die Namen daraus: Der Abschnitt „[Dieses Buch mit einer KI befragen](https://github.com/remirosinski/qed/blob/main/md/de-quantum-expansive-design-qed.md#passage-interroger_ce_livre_avec_une_ia)“ sagt, was bei Ihnen bleiben sollte.

## Gesetz 0: die Absicht zuerst
*Alles geht von einer Absicht aus, vor dem ersten Bildschirm. Vertrauen wird von Anfang an gestaltet.*

Fragen
- Ist die Absicht vor dem ersten Mockup aufgeschrieben?
- Weiß man, warum das Produkt existiert, und für wen, bevor man die Lösung wählt?
- Wird Vertrauen von Anfang an gestaltet?

Hebel
- Absicht und Problem vor jeder Oberfläche formulieren.
- Unterscheiden, was man weiß und was man vermutet.

## Gesetz 1: Inhalt und Form gemeinsam
*Inhalt und Form sind untrennbar. Design und Code ebenso.*

Fragen
- Werden Design und Code gemeinsam gedacht?
- Kennt eine Oberflächenentscheidung ihre Herstellungskosten, und eine Code-Entscheidung ihre Wirkung auf die Oberfläche?
- Werden die Erfahrungsschulden benannt und bewusst gewählt?

Hebel
- Gemeinsame Sprache Design ↔ Entwicklung (Tokens, gemeinsames System).
- Über Schulden bewusst entscheiden, sie in jeder Iteration zurückzahlen.
- Ablehnung, Abmeldung und Kündigung so einfach machen wie Zustimmung, Anmeldung und Abonnement.

## Gesetz 2: der Einfluss des Kontexts
*Der Kontext verändert alles, was man an einer Oberfläche erlebt. Eine gute Erfahrung passt sich an und bleibt nutzbar, wenn sich die Bedingungen verschlechtern.*

Fragen
- Antwortet die Erfahrung auf den beobachtbaren Kontext (Ort, Zeitpunkt, Gerät, Netz, Kultur) statt auf einen Durchschnittsnutzer?
- Bleibt das Produkt nutzbar, wenn das Netz langsam ist oder die Aufmerksamkeit anderswo gebunden ist?
- Hält sich das Produkt an den Kontext, den es beobachten kann, ohne einen inneren Zustand zu erraten?

Hebel
- Die eingeschränkten Fälle als Hauptfälle gestalten.
- Sich auf das Beobachtbare stützen, nicht auf brüchige Schlussfolgerungen.

## Gesetz 3: Kohärenz auf allen Ebenen
*Dieselben Muster wiederholen sich vom Detail bis zum System. Manche Schichten entwickeln sich schnell, andere langsam.*

Fragen
- Sind die Muster von der Komponente bis zum ganzen System kohärent?
- Weiß man, was sich schnell ändern darf und was stabil bleiben muss?
- Respektiert eine lokale Änderung das ganze System?

Hebel
- Kohärenz durch wiederverwendbare Muster.
- Schnelle von langsamen Schichten trennen, jeden Rhythmus respektieren.

## Gesetz 4: Zugang für alle
*Die Erfahrung richtet sich an sehr unterschiedliche Menschen, und nun auch an Maschinen. Die Menschen zuerst.*

Fragen
- Weiß man, wen dieses Design ausschließt (Behinderung, Kontext, Kultur)?
- Können Suchmaschinen, Assistenten und Agenten das Produkt lesen, zitieren und nutzen?
- Weiß man, wer entscheidet und wer dafür einsteht, wenn eine KI handelt?

Hebel
- Machen Sie das Produkt zuerst für Menschen zugänglich. Was Sie danach für Maschinen tun, kommt auch ihnen zugute.
- Architektur der Verantwortung: Umkehrbarkeit, Nachvollziehbarkeit, Berechtigungen je nach Rolle der KI.

## Gesetz 5: die Erinnerung
*Wir behalten den Höhepunkt und das Ende. Emotion macht Erinnerung.*

Fragen
- Sind Höhepunkt und Ende der Erfahrung gestaltet?
- Dient die angestrebte Resonanz dem Nutzer, ohne ihn gegen sein Interesse festzuhalten?
- Gibt die Maschine zu, was sie nicht weiß, statt zu schmeicheln oder zu erfinden?

Hebel
- Die Kippmomente pflegen (Onboarding, Ende, Erfolg).
- Zu seinen Grenzen stehen, Pausen einräumen, dazu einladen, sich anderswo umzusehen.
- Jedes Überzeugungsmittel dem Glastest unterziehen: Würde es noch funktionieren, wenn die Person es sähe, und könnte sie ihm dann widerstehen?

## Gesetz 6: die stetige Anpassung
*Ein lebendiges Produkt bleibt offen. Es lernt und erneuert sich, ohne den, der es nutzt, je zu desorientieren.*

Fragen
- Lernt das Produkt, ohne die Person zu verwirren, die es nutzt?
- Folgt die Anpassung Regeln, die das Team beherrscht?
- Behält der Nutzer seine Orientierung, wenn sich um ihn herum alles ändert?

Hebel
- Gesteuerte Anpassung: explizite Regeln, stabile Orientierungspunkte.
- Weiterentwickeln, ohne die mentale Landkarte des Nutzers zu zerstören.

## Gesetz 7: das lebendige Netz
*Kein Produkt existiert allein. Maßhalten ist ein Akt des Designs.*

Fragen
- Kennt man die Wirkungen des Produkts auf sein Ökosystem und auf die anderen Produkte?
- Werden die Energiekosten abgewogen, insbesondere bei agentischen Verarbeitungen?
- Wird das, was man an Arbeitszyklen gewinnt, der Energie gegenübergestellt, die es kostet?

Hebel
- Netzwerkeffekte und externe Effekte als Teil des Ergebnisses denken.
- Die Energiekosten ausdrücklich abwägen.

## Gesetz 8: die Oberfläche, die zurücktritt
*Auf dem Höhepunkt ihrer Kunst tritt die Oberfläche zurück. Doch das Unsichtbare muss verständlich und kontrollierbar bleiben.*

Fragen
- Bleibt das, was zurücktritt, für den Nutzer verständlich?
- Behält der Nutzer die Kontrolle über das, was ohne ihn entschieden wird?
- Erleichtert das Zurücktreten die Ausführung, ohne die Entscheidung zu verbergen?

Hebel
- Das Wesentliche dessen sichtbar machen, was hinter den Kulissen wirkt.
- Die Kontrolle bewahren und die Möglichkeit, sie wieder zu übernehmen.

---

## Das Radardiagramm der 8+1 Gesetze

Ein Gesetz zu bewerten heißt, es auf einer Skala von 0 bis 5 einzuordnen, derselben für alle 8+1 Gesetze. Jede Bewertung beschreibt, was das Team wirklich tut:

- 0: Niemand hat daran gedacht.
- 1: Man spricht darüber, nichts ist getan.
- 2: Es wird getan, manchmal.
- 3: Es wird getan und wurde einmal überprüft.
- 4: Es wird dauerhaft eingehalten.
- 5: Es wird eingehalten, gemessen, und die Messung hat schon eine Entscheidung verändert.

Die Note sagt nicht, ob die Antwort gut ist. Sie sagt, wie weit sich das Team mit der Frage befasst hat. Um ein Gesetz zu bewerten, nehmen Sie seine 3 Fragen eine nach der anderen. Suchen Sie für jede, wer sie sich gestellt hat, was getan wurde und was es belegt: ein Dokument, ein Bildschirm, eine Zahl. Ordnen Sie sie dann auf der Skala ein. Das Gesetz erhält die Note seiner schwächsten Frage. Man bildet keinen Durchschnitt: Eine Frage mit 1 lässt sich nicht mit 2 Fragen mit 5 ausgleichen. Eine Frage, die mehrere Fragen enthält, erhält die Note ihres schwächsten Teils. Eine Frage ohne Bezug zu Ihrem Produkt wird gestrichen und zählt nicht.

**Ein Beispiel: Gesetz 0 des Portals zur Raumreservierung** (das Beispiel des Radardiagramms und der Entscheidungsseite). Ist die Absicht vor dem ersten Mockup aufgeschrieben? Ja, eine datierte Rahmennotiz, bei jeder Version erneut gelesen: Das wird dauerhaft eingehalten, 4. Weiß man, warum das Produkt existiert, und für wen, bevor man die Lösung wählt? Die Beschwerden am Empfang werden jeden Monat gezählt, und diese Zahl hat schon dazu geführt, eine Funktion aufzugeben: 5. Wird Vertrauen von Anfang an gestaltet? Die gespeicherten Daten sind seit Beginn aufgelistet, und die Liste wird bei jeder Version überprüft: 4. Gesetz 0 erhält also 4, die Note seiner schwächsten Frage. Man trägt sie auf der Achse von Gesetz 0 im Radardiagramm ein.

Ein zweites Beispiel: Gesetz 4 desselben Portals. Weiß man, wen das Portal ausschließt? Eine Reservierung ist per Tastatur gescheitert, man spricht darüber, nichts ist behoben, also 1. Können die Assistenten das Portal lesen? Die Tags sind sauber, einmal überprüft, also 3. Keine KI handelt im Portal, und die dritte Frage wird gestrichen. Gesetz 4 erhält 1.

Eine letzte Regel hält die Skala ehrlich. Was Sie annehmen, ohne es zeigen zu können, bleibt eine Annahme, und die Note endet dort. Eine Note ohne Beobachtung geht nicht über 2 hinaus.

**Sie auditieren von außen?** Was Sie selbst in der Anwendung tun und sehen können, zählt als Beobachtung: eine gelungene oder misslungene Geste, eine gestoppte Wartezeit, ein erfasster Bildschirm. Was das Team erfordert, bleibt eine Annahme und geht nicht über 2 hinaus. Das Radardiagramm sagt dann, was der Nutzer erlebt, nicht, was das Team gewollt hat. Die 9 Handgriffe von „[Ein Audit ohne das Team (von außen)](https://github.com/remirosinski/qed/blob/main/md/de-quantum-expansive-design-qed.md#ein-audit-ohne-das-team-von-außen)“ geben einen Versuch pro Gesetz und die Art, die Skala ohne das Team zu lesen.

Übertragen Sie dann die 9 Bewertungen. Im Radardiagramm hat jedes Gesetz seine Achse: Markieren Sie die Bewertung auf der Achse und verbinden Sie dann die 9 Punkte. Die Form zeichnet die Signatur des Projekts, und die Tiefpunkte zeigen, wo Sie zuerst handeln sollten. Hat eine KI das Projekt geöffnet und ihrerseits bewertet, zeichnen Sie ihre Linie in einer anderen Farbe: Ein Abstand von 2 Stufen oder mehr wird besprochen, und solange niemand nachgesehen hat, gilt die niedrigere der 2 Bewertungen. Hatte sie nur Ihre Beschreibung, behalten Sie ihre Einwände, nicht ihre Linie. Im Beispiel der Seiten zum Ausdrucken ist die KI ein Agent, der den Code und die Bildschirme des Portals geöffnet hat.

Das Radardiagramm ist keine Gesamtnote: 2 Projekte mit ähnlicher Summe können entgegengesetzte Stärken und Schwächen haben. Man liest die Tiefpunkte, nicht den Durchschnitt. Überall 5 anzustreben ist kein Ziel. Ein Produkt wählt die Gesetze, die für es zählen, je nach Publikum, Kosten, Fristen oder Regulierung: Ein internes Werkzeug, das 10 Fachleute nutzen, hat nicht die Anforderungen eines öffentlichen Dienstes. Entscheidend ist, zu wissen, warum eine Bewertung niedrig bleibt, und es so gewählt zu haben. Die anderen Skalen des Buches sind nicht mit dieser zu verwechseln. Die Hebel des Cockpits, wie Ihre Praxis einer agentischen KI, stehen auf einer benannten Stufe: Man ordnet sie ein, man bewertet sie nicht. Der Index der Design-Tugend, auf 100, ist ein Indikator, den man misst, keine Einstellung.

### **Dieses Buch, in all seinen Formaten**

Diese deutsche Ausgabe ist frei verfügbar, für Menschen ebenso wie für ihre Assistenten. Am leichtesten ist das Markdown. Hier sind die 3 Formate:

* **PDF** (18 MB): https://github.com/remirosinski/qed/blob/main/pdf/de-quantum-expansive-design-qed.pdf

* **EPUB** (3 MB): https://github.com/remirosinski/qed/blob/main/epub/de-quantum-expansive-design-qed.epub

* **Markdown** (0,7 MB), zum Lesen und zur Befragung durch eine KI: https://github.com/remirosinski/qed/blob/main/md/de-quantum-expansive-design-qed.md

Quantenreferenz des Buches: **VFG-R-202612292005-QED**

Das ist die Nummer dieser Version: das Kürzel der Gleichung des Buches, Datum und Uhrzeit, dann das Kürzel der Methode.
