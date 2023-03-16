
<h3> Bouwfase 1 </h3>

Ik was iets te snel begonnen met bouwen en had een eigen map aangemaakt op mijn laptop om eerst zelf even de oefenen met het installeren van Node en Express. Omdat ik niet meer goed wist hoe dit nou moest kreeg ik het in de eerste instantie niet voor elkaar om het mapje node_modules te installeren. Uiteindelijk kregen wij woensdag hier een duidelijke uitleg over en is het uiteindelijk gelukt om het te installeren. Ik was gewoon iets te snel begonnen. Hierdoor had ik wel al de basis van de navigatiebalk gemaakt met CSS en JS en dit scheelde mij later werk.

Ik heb uiteindelijk server-side-rendering geforkt en in deze nieuwe map npm init en npm install uitgevoerd. Het is gelukt om met het voorbeeld de database van Vini Mini te linken in index.js.

<br>

<h4> Code productpagina</h4>
<br>

Ik kreeg steeds een error in de terminal waardoor de plaatjes niet zichtbaar werden in mijn design. Ik begreep hier niks van en had echt alles al geprobeerd. Uiteindelijk hebben studenten uit het tweede leerjaar mij hierbij kunnen helpen, ondanks dat dit voor hun ook een hersenkraker bleek. Omdat de in de database bij sommige producten geen URL naar een plaatje was ingevoerd, kreeg ik bij alle plaatje een null melding door.
Door onderstaande code is dit nu uiteindelijk opgelost: 

```html
                    <!-- dit zorgt ervoor dat je plaatjes uit de database krijgt, ook als er geen plaatje is ingevoerd -->
                        <% if(product.plaatjes.length) { %>
                            <a href="/detail/?detailSlug=<%= product.slug %>"><img src="<%= product.plaatjes[0].url %>"
                                    alt="plaatje" class="plaat" /></a>
                            <!-- Als er bij een product geen url naar een plaatje is, laat dan deze placeholder image zien-->
                            <% }else{ %>
                                <img src="/img/placeholder.png" alt="Placeholder pinda" class="plaat" />
                                <% } %>

                                    <div class="product-data">
                                        <h3 class="product-name">
                                            <!-- laat de product titel zien op de pagina-->
                                            <%= product.titel %>
                                        </h3>
                                        <span class="product-price">
                                            <!-- laat de prijs zien op de pagina-->
                                            € <%= product.prijs %>
                                        </span>
                                    </div>
```

<br>

<h4> Error Detailpagina </h4>
<br>
Het is mij uiteindelijk niet gelukt om te linken naar een bepaald product. Bij navragen bleek dit waarschijnlijk een probleem te zijn in de database, omdat deze niet bestond. Er was een ingewikkelde manier om het alsnog voor elkaar te krijgen, maar dit is mij helaas niet gelukt. Onderstaand de error die nog opgelost moet worden in de volgende print:
<br>
<br>

<img width="1023" alt="Schermafbeelding 2023-03-16 om 21 37 56" src="https://user-images.githubusercontent.com/112857444/225747523-f3e7bf0c-7053-4ef5-9cf1-e9dd328aa0d8.png">


<br>

<h3> Bouwfase 2 </h3>
Bij bouwfase twee is uiteindelijk mijn gemaakte design uitgekozen en hebben we met het team issues ingeschoten van de verbeterpunten. Uiteindelijk hebben we de kaarten van een medestudent uit het team toegevoegd aan mijn gemaakte design en dit is zeker een toffe toevoeging geweest. We hebben de issues verdeeld en iedereen heeft een taak op zich genomen. Uiteindelijk is het gelukt om de geselecteerde squad actief te krijgen met onderstaande code. 

<h4>Code active links</h4>

```html
                 <!-- bij filter animatie: als de slug 'squad-a-2022' wordt gebruikt krijgt 'Squad A' een active class toegewezen en blijft deze wit-->
                    <a class="A<% if (squad.slug === 'squad-a-2022') { %> active<% };%>"
                      href="/?squad=squad-a-2022#cards">Squad A</a>
                  </li>
                  <li>
                    <a class="B<% if (squad.slug === 'squad-b-2022') { %> active<% };%>"
                      href="/?squad=squad-b-2022#cards">Squad B</a>
                  </li>
                  <li>
                    <a class="C<% if (squad.slug === 'squat-c-2022') { %> active<% };%>"
                      href="/?squad=squat-c-2022#cards">Squad C</a>
                  </li>
```

<br>

<h4> Comments Node.js </h4>

```js

// Stel in hoe we express gebruiken
app.set('view engine', 'ejs') // verwijst naar de htmlcode
app.set('views', './views') // verwijst naar de footer, header en de index
app.use(express.static('public')) // verwijst naar alle zichtbare onderdelen in de public map

// Maakt een route voor de index, get = informate die je terugkrijgt vanuit de database
app.get('/', (request, response) => { // Dit zorg ervoor dat je de informatie ontvangt. Je vraagt en krijgteen antwoord terug
  console.log(request.query.squad) // test met de onderstaande slug squad-a-2022

  let slug = request.query.squad || 'squad-a-2022' // Deze squad is standaard zichtbaar bij een request
  let orderBy = request.query.orderBy || 'name' // Voor als je wilt sorteren op naam ipv op squad
  let squadUrl = url + slug + '?orderBy=' + orderBy + '&direction=ASC' // bovenstaande url regel 4 + slug + orderby + volgorde voor naar achter

  fetchJson(squadUrl).then((data) => { // bij gebruik url -> zie je data -> vervolgens response met de index +  data
    response.render('index', data)
  })

})
```