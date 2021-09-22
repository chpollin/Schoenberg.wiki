### Unterstreichung, Fett

@rend markiert etwas wie es in der Quelle ist und @rendition wie es dargestellt werden soll (zB in einem CSS)

* Fett: `<hi rend="bold">`
* Unterstrichen: `<hi rend="underline">`
  * `<hi rend="underline">Bläser-Partituren-Stimmen</hi>`

### Streichungen

```
<subst>
  <del rend="strikethrough">das</del>
  <add place="superlinear">etwas</add>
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