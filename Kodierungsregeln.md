### Hervorhebungen

@rend markiert etwas wie es in der Quelle ist und @rendition wie es dargestellt werden soll (zB in einem CSS)

* Fett: `<hi rend="bold">`
* Unterstrichen: `<hi rend="underline">`
  * `<hi rend="underline">Bläser-Partituren-Stimmen</hi>`
  * `<hi rendition="#uu"> doppelt unterstrichen
* Einkreisungen: `@rend = circle` 
* "Einkastelungen": `@rend = rectangle`
* kursiv: `@rend = italic`

### Streichungen

```
<subst>
  <del rend="strikethrough">das</del>
  <add place="above">etwas</add>
</subst>
```
### Hinzufügungen

* Über der Zeile: `<add place="above">`
* Unter der Zeile: `<add place="below">`
* Innerhalb der Zeile: `<add place="inline">`

### Listen

* Über `@rend` kann man steuern, ob die Liste mit Punkten, gezählt oder einfach ist.

`@rend="simple|bulleted|numbered"`

```
<list rend="simple">
  <item>I. 6 Klavierstücke</item>
  <item>II. Lied für Harm. Celesta u. Harfe</item>
  <item>III. Pierrot lunaire.</item>
</list>
```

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

`<lb/>`

### supplied

`<supplied cert="high">mö</supplied>chte.`

### Gaps

`<gap reason="lost" quantity="2" unit="chars"/>`

### Sonstige



### Position

Mit @rend kann jedes Element links, rechts oder in der Mitte zentriert werden. 

* `@rend = left|right|center`

`<metamark rend="right">I</metamark>`

### Stempel und Briefköpfe
* `<stamp>` für alle Stempel
* `<stamp sameAs="#stamp.1">` für Adressstempel
