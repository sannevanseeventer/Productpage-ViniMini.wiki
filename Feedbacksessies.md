<h3> Feedbacksessie 1 </h3>
Omdat deze sprint maar 2 weken duurde heb ik maar 1 code & design review gedaan met studenten van de opleiding. De bedoeling was om met 3 studenten een lijst op te stellen met de punten waar we naar kunnen kijken tijdens de review en met 3 studenten waar je nog wat van kon leren naar je code te gaan kijken. Ik heb met meerdere studenten gezeten en heb erg goede feedback ontvangen over mijn code. Diego had een issue ingeschoten die ik niet helemaal goed begreep. Ik ben daarom nog even met Diego gaan zitten om te begrijpen wat hij precies bedoelde en hoe ik dit dan de volgende keer kan aanpakken. Het was waardevolle feedback. 
<br>
<br>
Zie onderstaand de issue waar dit over gaat:
<br>
<br>
Classes als nav-list, nav-item, nav-link kunnen allemaal aangespronken door gerichte css.

Inplaats van:

```css
.nav-link {
color: var(--darkblue);
font-weight: 400;
font-family: 'Montserrat', sans-serif;
}

.nav-link:hover {
color: var(--green);
}
```

Maak ervan:

```css
.nav-menu>ul>li>a {
color: var(--darkblue);
font-weight: 400;
font-family: 'Montserrat', sans-serif;
}

.nav-menu>ul>li>a:hover {
color: var(--green);
}
```



