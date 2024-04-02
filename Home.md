Welkom

## Analyseren
Ik heb gekeken welke interacties de meeste uitdaging hadden en die ik ook leuk vond om te doen.

## Ontwerpen
![IMG_9157](https://github.com/Jesse-Kramer/progressive-enhancement/assets/91184609/fc483e6e-ccf5-4b5d-9737-74d9baf96ade)

Bij de ontwerpen zijn kleine stukjes code over hoe ik de HTML ga maken.

## Bouwen
Ik ben begonnen met bouwen en dit ging eigenlijk vrij gemakkelijk.

**Carousel**
Eigenlijk is de html heel simpel zoals je hieronder kunt zien. Verder voeg je wat JavaScript toe en wat styling en klaar is kees.
```HTML
			<section>
				<article>
					<blockquote>“Websites leren bouwen, én praktijkervaring opdoen?”</blockquote>
				</article>
		
				<article>
					<blockquote>“FDND is de enige HBO-opleiding voor Frontend Development in Nederland, in twee jaar stomen wij jou klaar voor het werkveld”</blockquote>
				</article>
		
				<article>
					<blockquote>“Je werkt bij ons aan échte projecten voor échte opdrachtgevers”</blockquote>
				</article>
		
				<article>
					<blockquote>“In het studiomodel werken studenten onder begeleiding van coaches en experts uit het vakgebied aan praktijkgerichte opdrachten”</blockquote>
				</article>
		
				<article>
					<blockquote>“Bij FDND leer je websites bouwen en andere belangrijke skills die jij in de praktijk toe kan passen”</blockquote>
				</article>
		
				<article>
					<blockquote>“Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5”</blockquote>
				</article>
			</section>
			<button id="prevBtn">Vorige</button>
			<button id="nextBtn">Volgende</button>

```

**Veelgestelde vragen**
Ook van deze code is de HTML eigenlijk vrij makkelijk. Het zijn simpele detals elementen met een paragraph erin.
```HTML
		<section>
			<details>
				<summary>Wat is frontend development?</summary>
			<p>
				Een frontend developer ontwerpt en bouwt websites in HTML, CSS en JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen voorkennis nodig.
			</p>
			</details>
	
			<details>
				<summary>Moet ik al kunnen coderen?</summary>
			<p>
				Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze opleiding, we kunnen je alles leren! Als je wel al voorkennis hebt, is dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en te verdiepen in de stof.
			</p>
			</details>
	
			<details>
				<summary>Wat is een Associate Degree?</summary>
			<p>
				Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5. Een Ad slaat een brug tussen het mbo-4 (niveau 4) en een hbo-bachelor (niveau 6). Met een Associate degree kies je voor een praktijkgerichte hbo-opleiding; je wordt opgeleid voor een beroep dat aansluit bij de praktijk. In dit geval word je opgeleid tot ‘frontend designer/developer' of kortweg ‘frontender’. Frontenders ontwerpen en maken interactieve, toegankelijke toepassingen voor het web. Frontenders werken binnen het gebied van software development, interactieontwerp en digitaal visueel ontwerp.
				Na afronding van deze tweejarige hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad Associate degree. Met dit Ad-diploma kun je direct aan de slag in het werkveld of doorstromen naar de bacheloropleiding Communication and Multimedia Design (CMD).
			</p>	
			</details>
		</section>
```

**Menu (Mobiel)**
Dit is een normale nav die op zowel desktop als mobiel werkt.
```HTML
		<nav id="menu">
			<ul>
				<li><a href="index.html">Home</a></li>
				<li><a href="faq.html">Veelgestelde vragen</a></li>
				<li><a href="switch.html">Switch control</a></li>
				<li><a href="menu.html">Mobiel menu</a></li>
				<li><a href="rating.html">Rating</a></li>
				<li><a href="carrousel.html">Carrousel</a></li>
				<li><a href="pickers.html">Favorieten picker</a></li>
				<li><a href="tabs.html">Tabbladen</a></li>
				<li><a href="file.html">File image upload met preview</a></li>
			</ul>

			<a class="close" href="#">
				<svg viewBox="0 0 32 32" width="32" height="32">
					<title>Sluiten</title>
					<path d="M31.708 25.708c-0-0-0-0-0-0l-9.708-9.708 9.708-9.708c0-0 0-0 0-0 0.105-0.105 0.18-0.227 0.229-0.357 0.133-0.356 0.057-0.771-0.229-1.057l-4.586-4.586c-0.286-0.286-0.702-0.361-1.057-0.229-0.13 0.048-0.252 0.124-0.357 0.228 0 0-0 0-0 0l-9.708 9.708-9.708-9.708c-0-0-0-0-0-0-0.105-0.104-0.227-0.18-0.357-0.228-0.356-0.133-0.771-0.057-1.057 0.229l-4.586 4.586c-0.286 0.286-0.361 0.702-0.229 1.057 0.049 0.13 0.124 0.252 0.229 0.357 0 0 0 0 0 0l9.708 9.708-9.708 9.708c-0 0-0 0-0 0-0.104 0.105-0.18 0.227-0.229 0.357-0.133 0.355-0.057 0.771 0.229 1.057l4.586 4.586c0.286 0.286 0.702 0.361 1.057 0.229 0.13-0.049 0.252-0.124 0.357-0.229 0-0 0-0 0-0l9.708-9.708 9.708 9.708c0 0 0 0 0 0 0.105 0.105 0.227 0.18 0.357 0.229 0.356 0.133 0.771 0.057 1.057-0.229l4.586-4.586c0.286-0.286 0.362-0.702 0.229-1.057-0.049-0.13-0.124-0.252-0.229-0.357z"></path>
				</svg>
			</a>
		</nav>
```

## Testen
Ik heb getest of de interacties werken.

## Integreren
De website is live gezet met github pages