
<h3> Bouwfase 1 </h3>
Bij het bouwen in deze fase heb ik het voorbeeld gebruikt van de code die werd uitgelegd in de les en heb ik comments neergezet bij de gebruikte Node code om dit beter te begrijpen. Ik heb npm install uitgevoerd en gezorgd dat de mappenstructuur overeen kwam met het voorbeeld. Het is gelukt om het voorbeeld van de squadpage op een localhost te krijgen. Vanuit hier ben ik verder gaan bouwen en heb ik mijn design geprobeerd door te voeren. 

<br>

<h4> Code cards</h4>
<br>

```html
   <!-- Onderstaande regel geeft aan dat voor elke member van de squad de  class .card van toepassing is  -->
        <% squad.members.forEach(member=> { %>
          <div class="card">
            <!-- Op het kaartje wordt bij onderstaande url + de ingevulde GithubHandle de avatar laten zien die in Whois is ingevuld.   -->
            <a href="<%= " https://github.com/" + member.gitHubHandle %>" target="_blank">
              <!-- Als de avatar is ingesteld wordt onderstaande  avatar + naam van member laten zien -->
              <% if (member.avatar) { %>
                <img src="<%= member.avatar %>" alt="De avatar van <%= member.name %>" />
                <!-- Als de avatar niet is ingesteld wordt onderstaande placeholder laten zien -->
                <% }else{ %>
                  <img src="/img/placeholder.jpeg" alt="Placeholder avatar" />
                  <% } %>
                    <h2 class="name__card">
                      <%= member.name %>
                        <!-- <%= member.prefix %> -->
                        <%= member.surname %>
                    </h2>
```

<br>

<h4> Code tekstanimatie </h4>
<br>

```html
<ul>
        <li><a class="A" href="/?squad=squad-a-2022">Squad A</a></li>
        <li><a class="B" href="/?squad=squad-b-2022">Squad B</a></li>
        <li><a class="C" href="/?squad=squat-c-2022">Squad C</a></li>
        <li><a class="A" href="/?squad=squad-a-2022">Squad A</a></li>
        <li><a class="B" href="/?squad=squad-b-2022">Squad B</a></li>
        <li><a class="C" href="/?squad=squat-c-2022">Squad C</a></li>
      </ul>
    </div>
```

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