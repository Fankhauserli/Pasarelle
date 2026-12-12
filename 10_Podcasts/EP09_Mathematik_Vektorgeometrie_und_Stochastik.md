---
title: "Podcast EP09: 3D-Ebenen, Kreuzprodukt, HNF, Kombinatorik, Bayes & Binomial"
subject: "Mathematik"
tags: [passerelle2027, podcast, audio, mathematik]
status: "offen"
---

[[EP08_Mathematik_Analysis_Differential_und_Integral|← Vorherige Episode]] | [[00_MOC_Podcasts|🎧 Podcast-Hub]] | [[00_HOME_Passerelle_2027|🏠 Dashboard]] | [[EP10_Physik_Mechanik_Thermo_und_Elektrizitaet|Nächste Episode →]]

# 🎧 EP09: 3D-Ebenen, Kreuzprodukt, HNF, Kombinatorik, Bayes & Binomial

> [!abstract] Audio-Episode (OverSimplified / Science-of-Everything Edition – Vertont mit Neural Multilingual AI (Seraphina & Florian))
> - **Fach:** Mathematik
> - **Hosts:** Lina (Passerelle-Coachin) & Alex (GIBB-TALS-Absolvent)
> - **Länge:** ca. 17 Minuten (82 Dialog-Wechsel, 2499 Wörter)
> - **Enthält:** Stoff-Erklärung mit Technik-Analogien, Eselsbrücken, Prüfungsfallen-Alarm & 3-Fragen-Schnell-Quiz!

## ▶️ Jetzt anhören
![[EP09_Mathematik_Vektorgeometrie_und_Stochastik.mp3]]

## 📚 Abgedeckte Kapitel
[[05_Vektorgeometrie_im_Raum]] · [[06_Trigonometrie_und_Geometrie]] · [[07_Stochastik_Kombinatorik_und_Wahrscheinlichkeit]]

---

> [!note]- Vollständiges Transkript zum Mitlesen & Nachschlagen
> 🎙️ **Lina:** Stell dir vor, Alex, du machst einen hochmodernen Medizin-Test für eine seltene Krankheit. Der Test ist zu neunundneunzig Prozent genau. Und das Ergebnis leuchtet knallrot auf: positiv!
>
> 🎧 **Alex:** Oh nein, mein Puls wäre sofort auf zweihundert! Ich würde direkt mein Testament schreiben und meine Gitarre vererben. Neunundneunzig Prozent sind ja praktisch sicher, oder?
>
> 🎙️ **Lina:** Genau das glauben sogar die meisten Ärztinnen und Ärzte in echten Studien! Und genau da liegen fast alle völlig daneben. In Wahrheit bist du mit über neunzig Prozent Wahrscheinlichkeit kerngesund!
>
> 🎧 **Alex:** Bitte was? Mein technisches Berufsmatura-Hirn schlägt gerade Alarm! Wie kann ein fast perfekter Test so falsch liegen? Herzlich willkommen zu dieser Folge, das muss ich jetzt sofort wissen!
>
> 🎙️ **Lina:** Willkommen zur neunten Folge unseres Passerelle-Podcasts! Heute knacken wir den zweiten grossen Mathe-Block: dreidimensionale Vektorgeometrie, Trigonometrie und Stochastik. Und das Medizin-Rätsel lösen wir gleich mit dem legendären Satz von Bayes!
>
> 🎧 **Alex:** Klingt nach einer wilden Mischung aus dreidimensionaler Raumfahrt und Casino-Mathematik. Fangen wir im Raum an! Aus meiner Zeit an der GIBB kenne ich Vektoren ja aus CAD-Programmen und der Mechanik.
>
> 🎙️ **Lina:** Perfekter Einstieg! Ein Vektor ist einfach ein Pfeil mit einer Länge und einer Richtung im Raum, beschrieben durch drei Zahlen: eins für x, eins für y und eins für z. Wichtig ist der Unterschied zwischen Ortsvektor und Verbindungsvektor.
>
> 🎧 **Alex:** Lass mich raten: Der Ortsvektor startet immer fest am Koordinatenursprung Null, Null, Null und zeigt zu einem Punkt. Und der Verbindungsvektor von A nach B ist immer Spitze minus Fuss, also B minus A!
>
> 🎙️ **Lina:** Treffer! Erste Eselsbrücke des Tages: Spitze minus Fuss! Die Länge eines Vektors, also seinen Betrag, holst du dir einfach mit dem dreidimensionalen Pythagoras: alle drei Komponenten quadrieren, addieren und die Wurzel ziehen.
>
> 🎧 **Alex:** Und wenn ich einen Vektor durch seine eigene Länge teile, bekomme ich den Einheitsvektor mit Länge eins. Super praktisch, wenn ich nur eine Richtung brauche, wie einen Kompass im dreidimensionalen Raum.
>
> 🎙️ **Lina:** Ganz genau! Zwei Vektoren heissen übrigens kollinear, wenn der eine einfach ein Vielfaches des anderen ist, sie also parallel verlaufen. Und jetzt wird es richtig spannend: Wie multipliziert man zwei Vektoren miteinander?
>
> 🎧 **Alex:** In der Schule dachte ich erst, es gibt nur eine Multiplikation. Pustekuchen! Es gibt gleich zwei komplett verschiedene Produkte: das Skalarprodukt und das Kreuzprodukt.
>
> 🎙️ **Lina:** Zweite Eselsbrücke: Skalar ist Zahl, Kreuz ist Pfeil! Beim Skalarprodukt multiplizierst du die x-Werte, die y-Werte und die z-Werte paarweise und addierst alles zusammen. Das Ergebnis ist eine einfache reelle Zahl.
>
> 🎧 **Alex:** Und warum ist diese einzelne Zahl so genial? Weil sie über den Kosinus direkt mit dem Winkel zwischen den beiden Vektoren zusammenhängt! Ist das Skalarprodukt gleich Null, stehen die Vektoren exakt im rechten Winkel aufeinander.
>
> 🎙️ **Lina:** Kleiner Fun Fact für alle Gamer: Deine Grafikkarte berechnet beim Zocken buchstäblich Milliarden Skalarprodukte pro Sekunde! Nur so weiss sie, in welchem Winkel Licht auf eine dreidimensionale Fläche trifft und wie hell der Schatten sein muss.
>
> 🎧 **Alex:** Kein Wunder, dass mein Lüfter beim Spielen abhebt wie eine Turbine! Und jetzt zum Kreuzprodukt, auch Vektorprodukt genannt. Das existiert ja nur im dreidimensionalen Raum, stimmt es?
>
> 🎙️ **Lina:** Exakt! Das Kreuzprodukt aus zwei Vektoren liefert dir einen brandneuen Vektor, der auf beiden ursprünglichen Vektoren perfekt senkrecht steht, also einen Normalenvektor. Seine Richtung folgt der Rechte-Hand-Regel.
>
> 🎧 **Alex:** Und der Betrag dieses Kreuzprodukt-Vektors hat noch eine geniale geometrische Superkraft: Er entspricht exakt dem Flächeninhalt des Parallelogramms, das die beiden Vektoren aufspannen! Halbiere ich ihn, habe ich die Dreiecksfläche.
>
> 🎙️ **Lina:** Das spart an der Passerelle-Prüfung extrem viel Zeit! Und wenn du noch einen dritten Vektor ins Spiel bringst, kombinierst du Kreuz- und Skalarprodukt zum sogenannten Spatprodukt.
>
> 🎧 **Alex:** Ein Spat klingt ein bisschen wie eine Schaufel, ist aber geometrisch ein schief gedrückter Quader, ein Parallelflach. Der Betrag des Spatprodukts gibt direkt das Volumen dieses Spats an!
>
> 🎙️ **Lina:** Richtig! Teilst du dieses Volumen durch sechs, erhältst du das Volumen eines Tetraeders, also einer dreiseitigen Pyramide. Und falls das Spatprodukt Null ergibt, liegen alle drei Vektoren platt in einer einzigen Ebene, sie sind komplanar.
>
> 🎧 **Alex:** Jetzt bauen wir aus den Vektoren ganze Objekte! Eine Gerade im Raum brauche ich in der Parameterform: ein Stützvektor, der mich auf die Gerade bringt, plus ein Parameter t mal der Richtungsvektor.
>
> 🎙️ **Lina:** Genau wie eine unendliche Zugstrecke: Stützvektor ist der Bahnhof, Richtungsvektor sind die Schienen, und der Parameter sagt dir, wie weit du fährst. Eine Ebene braucht dagegen zwei nicht parallele Spannvektoren.
>
> 🎧 **Alex:** Aber mal ehrlich, die Parameterform einer Ebene ist beim Rechnen oft mega mühsam. Da liebe ich die Koordinatenform: a mal x plus b mal y plus c mal z gleich d. Viel kompakter!
>
> 🎙️ **Lina:** Und das Beste an der Koordinatenform: Die drei Koeffizienten a, b und c vor x, y und z sind direkt die Komponenten des Normalenvektors! Du bildest also einfach das Kreuzprodukt der zwei Spannvektoren, setzt den Stützpunkt für d ein, fertig!
>
> 🎧 **Alex:** Wie ein Zaubertrick! Kommen wir zu den Lagebeziehungen, dem absoluten Dauerbrenner an der Prüfung. Bei zwei Geraden in der Ebene gab es ja nur parallel, identisch oder schneidend.
>
> 🎙️ **Lina:** Im dreidimensionalen Raum kommt ein vierter Fall dazu: windschief! Stell dir eine Autobahnbrücke vor und eine Landstrasse, die darunter durchführt. Sie sind nicht parallel, aber sie treffen sich trotzdem niemals!
>
> 🎧 **Alex:** Gutes Bild! Ich prüfe also immer zuerst, ob die Richtungsvektoren kollinear sind. Falls ja: parallel oder identisch. Falls nein: gleichsetzen! Gibt es eine Lösung, schneiden sie sich. Gibt es keine Lösung, sind sie windschief.
>
> 🎙️ **Lina:** Und bei Gerade und Ebene setzt du einfach die Koordinaten der Geraden in die Koordinatenform der Ebene ein. Eine eindeutige Lösung gibt den Durchstosspunkt. Ein Widerspruch wie Null gleich fünf bedeutet echt parallel, und Null gleich Null heisst, die Gerade liegt komplett in der Ebene.
>
> 🎧 **Alex:** Was ist mit zwei Ebenen? Wenn ihre Normalenvektoren kollinear sind, sind sie parallel oder identisch. Andernfalls schneiden sie sich immer in einer gemeinsamen Schnittgeraden!
>
> 🎙️ **Lina:** Stark! Jetzt kommt das Schweizer Taschenmesser für Abstände im Raum: die Hessesche Normalform, kurz HNF! Damit berechnest du den Abstand eines Punktes zu einer Ebene in zehn Sekunden.
>
> 🎧 **Alex:** Ich erinnere mich! Du bringst die Koordinatenform der Ebene auf Null, also a mal x plus b mal y plus c mal z minus d gleich Null, und teilst das Ganze durch die Länge des Normalenvektors.
>
> 🎙️ **Lina:** Exakt! Dann setzt du einfach die Koordinaten deines Punktes ein, nimmst den Betrag, und bumm, du hast den exakten kürzesten Abstand! Das funktioniert sogar für zwei windschiefe Geraden.
>
> 🎧 **Alex:** Moment, wie hilft mir die HNF bei zwei windschiefen Geraden? Ah, ich glaube, es dämmert! Ich bilde das Kreuzprodukt beider Richtungsvektoren als gemeinsamen Normalenvektor und spanne damit eine Hilfsebene durch eine der Geraden auf!
>
> 🎙️ **Lina:** Bravo! Dann misst du per HNF einfach den Abstand eines beliebigen Punktes der zweiten Geraden zu dieser Hilfsebene. Und bei Punkt zu Gerade legst du entweder eine Hilfsebene senkrecht zur Geraden durch den Punkt oder nutzt die Parallelogramm-Fläche übers Kreuzprodukt.
>
> 🎧 **Alex:** Fehlt im Raum nur noch die Kugel! Die Kugelgleichung ist eigentlich nur der dreidimensionale Pythagoras: x minus x-Mittelpunkt im Quadrat plus das Gleiche für y und z ist gleich Radius im Quadrat.
>
> 🎙️ **Lina:** Und eine Ebene berührt die Kugel als Tangentialebene genau dann, wenn der Abstand vom Kugelmittelpunkt zur Ebene exakt gleich dem Radius ist. Kleiner als der Radius gibt einen Schnittkreis, grösser heisst, sie verpassen sich.
>
> 🎧 **Alex:** Kurz noch zur Trigonometrie, bevor wir ins Casino gehen! Im Einheitskreis mit Radius eins gilt meine Lieblingsselbsthilfe: Kosinus ist der x-Kumpel, Sinus steigt nach oben auf der y-Achse!
>
> 🎙️ **Lina:** Dritte Eselsbrücke gesichert! Vergiss auch das Bogenmass nicht: dreihundertsechzig Grad entsprechen zwei Pi, hundertachtzig Grad sind Pi. Und für beliebige Dreiecke ohne rechten Winkel brauchst du zwei Superwaffen: den Sinussatz und den Kosinussatz.
>
> 🎧 **Alex:** Der Sinussatz sagt: Seite durch Sinus des gegenüberliegenden Winkels ist für alle drei Paare gleich. Und der Kosinussatz ist der Pythagoras auf Steroiden: c-Quadrat gleich a-Quadrat plus b-Quadrat minus zwei mal a mal b mal Kosinus Gamma!
>
> 🎙️ **Lina:** Perfekt! Ist Gamma neunzig Grad, wird Kosinus Gamma gleich Null, und der normale Pythagoras bleibt übrig. So, jetzt schalten wir das Gehirn um von dreidimensionalen Pfeilen auf Zufall, Risiko und Wahrscheinlichkeit: Stochastik!
>
> 🎧 **Alex:** Endlich! Und denk dran, ich warte immer noch auf die Auflösung, warum ich trotz positivem Medizin-Test nicht mein Testament schreiben muss. Aber zuerst brauchen wir die Kunst des Zählens: Kombinatorik!
>
> 🎙️ **Lina:** Die gesamte Kombinatorik passt in ein einziges Urnenmodell mit genau zwei Fragen: Spielt die Reihenfolge eine Rolle? Und legen wir die gezogene Kugel wieder zurück oder nicht?
>
> 🎧 **Alex:** Lass uns alle vier Fälle knallhart durchgehen! Fall eins: Reihenfolge wichtig, mit Zurücklegen. Wie ein vierstelliges Fahrradschloss mit Ziffern von Null bis Neun. Das ist einfach n hoch k, also zehn hoch vier, gleich zehntausend Codes.
>
> 🎙️ **Lina:** Fall zwei: Reihenfolge wichtig, ohne Zurücklegen. Zum Beispiel Gold, Silber und Bronze bei zehn Sprinterinnen. Da rechnest du zehn mal neun mal acht, formal n Fakultät geteilt durch n minus k Fakultät. Zieht man alle, ist es einfach n Fakultät, die Permutation.
>
> 🎧 **Alex:** Fall drei ist der Klassiker: Reihenfolge egal, ohne Zurücklegen! Wie beim Schweizer Zahlenlotto, sechs aus zweiundvierzig. Dafür nehmen wir den Binomialkoeffizienten n über k!
>
> 🎙️ **Lina:** Fun Fact zum Lotto: Allein sechs aus zweiundvierzig ergibt über fünf Komma zwei Millionen Kombinationen, mit Glückszahl sogar über einunddreissig Millionen! Statistisch ist es wahrscheinlicher, auf dem Weg zum Kiosk vom Blitz getroffen zu werden.
>
> 🎧 **Alex:** Autsch, mein Traum von der eigenen Privatinsel ist gerade geplatzt! Was war noch mal der vierte, etwas seltenere Fall: Reihenfolge egal, aber mit Zurücklegen?
>
> 🎙️ **Lina:** Stell dir vor, du bestellst drei Kugeln Eis aus fünf Sorten und darfst auch dreimal Schokolade nehmen. Die Formel dafür lautet: n plus k minus eins über k. Damit sind alle vier Urnen-Fälle komplett!
>
> 🎧 **Alex:** Super! Jetzt geht es um Wahrscheinlichkeiten mit zwei Ereignissen A und B. Sobald ich so eine Aufgabe sehe, zeichne ich sofort eine Vierfeldertafel oder ein Baumdiagramm.
>
> 🎙️ **Lina:** Absolut richtige Taktik! Denn daraus liest du sofort die bedingte Wahrscheinlichkeit ab: P von A unter der Bedingung B. Das ist die Wahrscheinlichkeit, dass beide gleichzeitig eintreten, geteilt durch die Wahrscheinlichkeit der Bedingung B.
>
> 🎧 **Alex:** Und wann sind zwei Ereignisse stochastisch unabhängig? Genau dann, wenn das Wissen über B überhaupt nichts an der Wahrscheinlichkeit von A ändert! Als Prüf-Formel gilt: P von A geschnitten B ist gleich P von A mal P von B.
>
> 🎙️ **Lina:** Und jetzt, Trommelwirbel bitte, kommt der Satz von Bayes und die Lösung deines Medizin-Test-Paradoxons! Stell dir zehntausend Menschen vor. Die Krankheit ist selten, nur eine Person von tausend hat sie wirklich.
>
> 🎧 **Alex:** Okay, ich rechne mit! Bei zehntausend Menschen sind also zehn Personen wirklich krank und neuntausendneunhundertneunzig Personen sind komplett gesund.
>
> 🎙️ **Lina:** Genau! Der Test ist zu neunundneunzig Prozent genau. Von den zehn wirklich Kranken erkennt er praktisch alle zehn als positiv. Aber er hat eben auch ein Prozent Fehlalarm bei den Gesunden!
>
> 🎧 **Alex:** Moment mal! Ein Prozent von fast zehntausend Gesunden sind ja rund hundert gesunde Leute, die fälschlicherweise ein positives Ergebnis kriegen! Das heisst, es gibt hundertundzehn positive Tests, aber nur zehn davon sind echt krank!
>
> 🎙️ **Lina:** Bumm! Zehn geteilt durch hundertundzehn sind gerade mal rund neun Prozent! Über neunzig Prozent der positiven Tests sind blinder Alarm! Genau das berechnet der Satz von Bayes: Er dreht die Bedingung um und berücksichtigt die Grundrate.
>
> 🎧 **Alex:** Mein Kopf explodiert gerade! Die Grundrate der seltenen Krankheit dominiert einfach alles. Deshalb macht man bei positiven Tests immer einen zweiten, unabhängigen Bestätigungstest!
>
> 🎙️ **Lina:** Genau! Und apropos Verrechnen: Kennst du den Erwartungswert und die Varianz? Der Erwartungswert, griechisch mü, ist der langfristige Durchschnitt eines Zufallsspiels: Jeder mögliche Wert mal seine Wahrscheinlichkeit, alles addiert.
>
> 🎧 **Alex:** Wie beim europäischen Roulette im Casino! Es gibt achtzehn rote, achtzehn schwarze und eine grüne Null. Diese einzige winzige grüne Null sorgt dafür, dass der Erwartungswert für den Spieler negativ ist, nämlich minus zwei Komma sieben Prozent pro Einsatz!
>
> 🎙️ **Lina:** Deshalb haben Casinos goldene Kronleuchter und wir nicht! Und die Varianz, Sigma-Quadrat, misst, wie stark die Ergebnisse um den Erwartungswert streuen. Die Wurzel daraus ist die Standardabweichung Sigma.
>
> 🎧 **Alex:** Jetzt kommen die beiden grossen Königinnen der Verteilungen: Binomialverteilung und Normalverteilung! Die Binomialverteilung gilt für eine Bernoulli-Kette: Es gibt immer nur zwei Ausgänge, Erfolg oder Misserfolg, immer mit derselben Wahrscheinlichkeit p, unabhängig voneinander.
>
> 🎙️ **Lina:** Die Wahrscheinlichkeit für genau k Treffer bei n Versuchen ist n über k mal p hoch k mal eins minus p hoch n minus k. Und die Mega-Abkürzung für Binomialverteilungen: Erwartungswert ist n mal p, und Sigma ist die Wurzel aus n mal p mal eins minus p.
>
> 🎧 **Alex:** Und an der Prüfung lieben sie die sogenannten Drei-M-Aufgaben! Wie oft muss ich mindestens würfeln, um mit mindestens neunzig Prozent Wahrscheinlichkeit mindestens eine Sechs zu bekommen?
>
> 🎙️ **Lina:** Vierte Eselsbrücke: Drei-M heisst immer Gegenereignis und Logarithmus! Mindestens ein Treffer ist das Gegenteil von keinem einzigen Treffer. Also setzt du die Wahrscheinlichkeit für Null Treffer kleiner oder gleich zehn Prozent und löst nach n per Logarithmus auf!
>
> 🎧 **Alex:** Und wenn n sehr gross wird, nähert sich die Binomialverteilung der glockenförmigen Normalverteilung an, solange die Laplace-Bedingung erfüllt ist, also die Standardabweichung Sigma grösser als drei ist.
>
> 🎙️ **Lina:** Dabei musst du die drei heiligen Sigma-Regeln auswendig singen können! Im Bereich von plus minus einem Sigma um den Erwartungswert liegen rund achtundsechzig Prozent aller Werte. Bei zwei Sigma sind es gut fünfundneunzig Prozent, und bei drei Sigma fast alle, nämlich neunundneunzig Komma sieben Prozent!
>
> 🎧 **Alex:** Perfekt! Bevor wir ins Quiz starten, schalten wir die rote Sirene an: Prüfungsfallen-Alarm! Wo fliegen die meisten Passerelle-Kandidaten in diesem Kapitel raus?
>
> 🎙️ **Lina:** Falle eins: Skalarprodukt und Kreuzprodukt verwechseln oder versuchen, das Kreuzprodukt auf einen Schnittwinkel loszulassen. Denke immer an Zahl versus Pfeil! Falle zwei: Bei Geraden im Raum vergessen, auf windschief zu prüfen.
>
> 🎧 **Alex:** Falle drei in der Stochastik: P von A unter Bedingung B mit P von B unter Bedingung A verwechseln! Das haben wir beim Medizin-Test gesehen, das ist ein Unterschied wie Tag und Nacht!
>
> 🎙️ **Lina:** Und Falle vier: Bei einer Drei-M-Aufgabe kommt beim Logarithmus zum Beispiel zwölf Komma eins raus, und viele runden ab auf zwölf. Falsch! Bei mindestens musst du immer aufrunden, also auf dreizehn! Und Achtung beim Teilen durch einen negativen Logarithmus: Das Ungleichheitszeichen dreht sich um!
>
> 🎧 **Alex:** Goldwert! Jetzt her mit dem Vier-Fragen-Schnell-Quiz! Ich bin heiss!
>
> 🎙️ **Lina:** Frage eins: Zwei Vektoren u und v haben das Skalarprodukt Null. Was bedeutet das geometrisch? Kurz überlegen.
>
> 🎧 **Alex:** Easy! Skalarprodukt gleich Null heisst, die beiden Vektoren stehen exakt orthogonal, also im neunzig-Grad-Winkel aufeinander!
>
> 🎙️ **Lina:** Richtig! Frage zwei: Wie erkennst du an der Koordinatenform einer Ebene zwei x minus drei y plus fünf z gleich sieben sofort ihren Normalenvektor? Kurz überlegen.
>
> 🎧 **Alex:** Ich lese einfach die Zahlen vor x, y und z ab! Der Normalenvektor ist zwei, minus drei, fünf!
>
> 🎙️ **Lina:** Volltreffer! Frage drei: Beim Ziehen ohne Zurücklegen und ohne Beachtung der Reihenfolge, welche Formel aus dem Urnenmodell greift da? Kurz überlegen.
>
> 🎧 **Alex:** Das ist der Lotto-Fall, also Kombination ohne Wiederholung: der Binomialkoeffizient n über k!
>
> 🎙️ **Lina:** Drei von drei! Letzte Frage, Frage vier: Wie viel Prozent der Daten liegen bei einer Normalverteilung im Bereich von plus minus zwei Standardabweichungen um den Erwartungswert? Kurz überlegen.
>
> 🎧 **Alex:** Ein Sigma war rund achtundsechzig Prozent, zwei Sigma sind rund fünfundneunzig Prozent, genau gesagt fünfundneunzig Komma vier Prozent!
>
> 🎙️ **Lina:** Vier von vier, absolut prüfungsreif! Hier kommt dein kurzes Takeaway für den Kopf: In der Vektorgeometrie liefern Skalarprodukt den Winkel, Kreuzprodukt den Normalenvektor und die Fläche, und die Hessesche Normalform jeden Abstand im Schlaf.
>
> 🎧 **Alex:** In der Stochastik ordnest du jede Zählaufgabe ins Urnenmodell ein, löst Drei-M-Aufgaben über das Gegenereignis und lässt dich dank dem Satz von Bayes niemals von seltenen Grundraten täuschen. Bleib dran, in der nächsten Folge zünden wir die Physik!
>

---

## 🔗 Vernetzungen
- [[00_MOC_Podcasts]] · [[00_MOC_Grafiken_und_Infografiken]] · [[00_HOME_Passerelle_2027]]
