### Entitäten (durch Registerfunktion)

* Datum: `<date when="1900-01-01" calendar="#Gregorian"/>` [ediarum.Base]
* Personenname: `<persName key="person.2">Emil Hertzka</persName>` [ediarum.Base]
* Organisationsname: `<orgName key="org.3">Kolisch-Quartett</orgName>` [ediarum.Base]
* Ortsname: `<placeName key="place.1.1">Wien</placeName>` [ediarum.Base]     
* Werktitel: `<bibl sameAs="werke.31">Komm, Gott, Schöpfer, Heiliger Geist</bibl>` [ediarum.Base]
* Sachbegriffe:

### Hervorhebungen

* Fett: `<hi rendition="#b">` _[ediarum.Base]_
* Unterstrichen: `<hi rendition="#u">` _[ediarum.Base]_
  * `<hi rendition="#u">Bläser-Partituren-Stimmen</hi>`_[ediarum.Base]_
  * `<hi rendition="#uu">` _[ediarum.Base]_
  * gepunktete Unterstreichung: `<hi rendition="#ud">` 
* Einkreisungen: `rendition="#circle` 
* "Einkastelungen": `rendition="#rectangle`
* kursiv: `<hi rendition="#i">` _[ediarum.Base]_
* gesperrt: `<hi rendition="#g">` _[ediarum.Base]_
* hochgestellt: `<hi rendition="#sup>` _[ediarum.Base]_
* Anstreichung am Rand ohne spezifischen Ort: `<hi rendition="#mMM>` _[ediarum.Base]_
* Anstreichung links am Rand: `<p rendition="#ll">` --> "line left"
* Anstreichung rechts am Rand: `<p rendition="#rl">` --> "line right"
* Doppelte Anstreichung links am Rand: `<p rendition="#lll">` --> "line line left"
* Doppelte Anstreichung rechts am Rand: `<p rendition="#llr">` --> "line line right"

* Kombination mehrere Werte z.B.: `<hi rendition="#sup #u">`

### Streichungen

* Tilgung durch Streichung: `<del rendition="#s">` _[ediarum.Base]_
* Tilgung durch Überschreibung: `<del rendition="#ow">` _[ediarum.Base]_
* Tilgung durch Radieren: `<del rendition="#erased">` _[ediarum.Base]_

```
<subst>
  <del rendition="#s">das</del> 
  <add place="superlinear">etwas</add>
</subst>
```
_[ediarum.Base]_

### Hinzufügungen

* Über der Zeile: `<add place="superlinear">` _[ediarum.Base]_
* Unter der Zeile: `<add place="sublinear">` _[ediarum.Base]_
* Innerhalb der Zeile: `<add place="intralinear">` _[ediarum.Base]_
* Rechts der Zeile: `<add place="right">` _[ediarum.Base]_
* Links der Zeile: `<add place="left">` _[ediarum.Base]_
* Über den ursprünglichen Text: `<add place="across">` _[ediarum.Base]_

von author, addressee, person, unknow
* `<add place="above" hand="#Hoffmann">` 

### Lesbarkeit

* `<unclear reason="illegible" cert="high|medium|low|unkown">` _[ediarum.Base]_

### Korrektur durch den Herausgeber

```
<choice>
   <sic>to</sic>
   <corr>too</corr>
</choice>
```
_[ediarum.Base]_

### Normalisierte Schreibung
```
<choice>
  <orig>Clarinette</expan>
  <reg>Klarinette</reg>
</choice>
```
_[ediarum.Base]_
 
### Listen

* Über `@type` kann man steuern, ob die Liste mit Punkten, gezählt oder einfach ist.

`@rendition="simple|bulleted|numbered"`

```
<list rendition="simple">
  <item>I. 6 Klavierstücke</item>
  <item>II. Lied für Harm. Celesta u. Harfe</item>
  <item>III. Pierrot lunaire.</item>
</list>
```
### Überschrift

* `<head>`

### horizontale Trennlinie
* `<milestone unit="section" rendition="#hr"/>` _[ediarum.Base]_

### Vorgedruckt
* `<hi rendition="#mPrint">` _[ediarum.Base]_

### Einbindung der Musiknotationen als Bilder
```
<figure hand="#Schönberg" facs="1914_06_03_23854/note_example/note_example1.jpg">
  <figDesc>Notenbeispiel</figDesc>
</figure>
```
_[ediarum.Base]_

### Einbindung der Digitalisate

* `@start` referenziert auf das `<pb n="1" xml:id="page.1"/>`
* `@url` Dateiname des Digitalisats

```
<facsimile>
  <surface start="#page.1">
    <graphic url="1913_07_08_6852_1.jpg" xml:id="IMG.1"/>
  </surface>
  <surface start="#page.2">
    <graphic url="1913_07_08_6852_2.jpg" xml:id="IMG.2"/>
  </surface>
  <surface start="#page.3">
    <graphic url="1913_07_08_6852_3.jpg" xml:id="IMG.3"/>
  </surface>
  <surface start="#page.4">
    <graphic url="1913_07_08_6852_4.jpg" xml:id="IMG.4"/>
  </surface>
  <surface start="#page.5">
    <graphic url="1913_07_08_6852_5.jpg" xml:id="IMG.5"/>
  </surface>
</facsimile>
```
### Seiten und Zeilenumbruch

* @n Seitenanzahl

`<pb n="1" xml:id="page.1"/>`

`<lb/>` _[ediarum.Base]_

Abtrennung im Wort mit Abtrennungszeichen: `<g ref="#typoHyphen"/><lb break="no"/>` _[ediarum.Base]_
Abtrennung im Wort ohne Abtrennungszeichen: `<lb break="no"/>` _[ediarum.Base]_

### supplied

* `<supplied cert="high">mö</supplied>chte.` _[ediarum.Base]_
* `<supplied>[...]</supplied>`

### Gaps

chars, words, lines, pages
* Lochung, Ausriss: `<gap reason="lost" quantity="2" unit="chars"/>` _[ediarum.Base]_
* Durchstreichung, Text darunter unleserlich: `<gap rendition="#s" reason="illegible" quantity="2" unit="chars"/>` _[ediarum.Base]_

### Abkürzungen

Auflösung:
```
<choice>
     <abbr>P.T.</abbr>
     <expan>pleno titulo</expan>
</choice>
```
_[ediarum.Base]_

Unterführungszeichen:
```
<choice>
     <orig>" "</orig>
     <reg>Bei den</reg>
</choice> 
```
_[ediarum.Base]_

Instrumente und andere Sach

`<rs type="term" key="item.1">Trompete</rs>`

Mit Referenz auf das Sachbegriffregister.

### Position
Mit @rendition kann jedes Element links, rechts oder in der Mitte zentriert werden. 
* zentriert: `<p rendition="#c">` _[ediarum.Base]_
* rechts: `<p rendition="#r">` _[ediarum.Base]_
* links: `<p rendition="#l">` _[ediarum.Base]_

`<metamark rendition="#r">I</metamark>`

### Handgeschriebene Anmerkung

* `<note place="left" hand="#Schönberg" type="handwritten">` _[ediarum.Base]_

### Stempel und Briefköpfe

* `<stamp>` für alle Stempel und Vordrucke
* `<stamp sameAs="#stamp.1">` für Adressstempel und Briefköpfe; 

### Anrede 

ggf. in erste Textzeile integrieren: `<p><seg type="salute">Lieber Herr Direktor</seg> I. ich habe bereits an [...]<p>`


### 2 Briefe in einem Dokument
angeklebte, Entwurf auf Rückseite wird normalerweise getrennt in 2 Dokumente, ggf. auch neue `<div>` möglich _[ediarum.Base]_

### Header

* titleStmt 
Brieftitel, Projektteam
```
<title>Arnold Schönberg an Universal-Edition, 8. Juli 1913</title>
    <respStmt>
          <persName>
              <forename>Therese</forename>
              <surname>Muxeneder</surname>
           </persName>
           <resp>
               <term>Projektleitung</term>
               <term>Herausgeberschaft</term>
           </resp>
      </respStmt>
```

* publicationStmt
```
<publisher ref="http://d-nb.info/gnd/10000022-8">Arnold Schönberg Center</publisher>
<pubPlace>Wien</pubPlace>
<publisher ref="http://d-nb.info/gnd/10060012-8">Wissenschaftszentrum Arnold Schönberg und die Wiener Schule an der Universität für Musik und            darstellende Kunst Wien</publisher>
<availability>
    <licence target="https://creativecommons.org/licenses/by-nc-sa/4.0/">Attribution-ShareAlike 4.0 International (CC BY-NC-SA) 4.0)</licence>
</availability>

```
* seriesStmt
```

<title>The Correspondence between Arnold Schönberg and his Publishers Universal-Edition and Verlag Dreililien. A Critical Hybrid Edition</title>
    <editor>Therese Muxeneder</editor>
    <editor>Katharina Bleier</editor>
```
* msDesc

```
<msIdentifier>
   <settlement><placeName key="...">Washington, D.C.</settlement>
   <institution ref="http://d-nb.info/gnd/35626-8">The Library of Congress</institution>
   <repository>Music Division</repository>
   <collection>Arnold Schoenberg Collection</collection>
   <altIdentifier>
      <settlement key="..."><placeName>Wien</placeName></settlement>
      <institution>Arnold Schönberg Center</institution>
      <idno type="signature">ASCC ID 23854</idno>
   </altIdentifier>
</msIdentifier>
 ```              


* Kategorisierung Korrespondenzstück
Brief, Telegramm, Karte, Ansichtskarte, Postkarte, Visitenkarte, Vertrag, Prospekt, Rechnungsdokument, Liste;
ggf. Kopie, Entwurf
```
<textClass>
   <keywords>
      <term>Brief</term>
      <term>Kopie</term>
   </keywords>
</textClass>
```

### Stellenkommentar

`<seg type="comment>
    <orig>Ich bin die auserwählte Passage im Originaltext</orig>
    <note xml:id="xxx"><ref target=url"<Korrekturabzug (Probeseite)</ref> von S. 4 (T. 5–12) und du bist meine Sachanmerkung!</note>
 </seg>` _[ediarum.Base]_

### Sonstige

* P.S. `<postscript>`_[ediarum.Base]_
* Unterschrift `<signed>` _[ediarum.Base]_