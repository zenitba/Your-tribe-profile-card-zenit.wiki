### Installatie🔧

Ik heb SvelteKit en Prismic geïnstalleerd door middel van de YouTube filmpjes en de artikels.

### Sveltekit

`SvelteKit is a framework for building web applications of all sizes, with a beautiful development experience and flexible filesystem-based routing.`

### Prismic.io

`Prismic is een headless CMS, waarbij ik zelf data kan toevoegen, zonder problemen. Hierdoor heb ik veel vrijheid om mijn content aan te passen en toe te voegen.`

## Stappenplan voor Sveltikt en Prismic.

1. Voer `npm create svelte@lates`t uit om Svelte te installeren. In de terminal krijg je verschillende opties te zien

2.Voer `npm install` uit om de Node-packages te installeren.

3.Voer `npx@slicemachine/init@latest` uit om Slicemachine te installeren. Nadat dit in de terminal is geïnstalleerd, word je doorgestuurd naar de lokale host.

4.De lokale host stuurt je door naar Prismic, waar je in 'Custom Types' je slices aanmaakt.

5.Nadat je de slices hebt gemaakt, push je ze bij 'Changes'.

### Profile Card

Ik heb gebruik gemaak van **custom properties**.

```css
:root {
    ---black: #000000;
    ---white: #ffffff;
    ---zalm-kleur: #fecaca;
    ---geel: #ffd877;
}
```

Voor **performance** heb ik `width` en `height` gegeven aan de img.

```html
<img class="round" src="{ data.zenit.url }" width="100px" height="100px" alt="photo"/>
```

De data is refetch van Prismic.

```html
<main>
	<div class="card-container">
		<span class="pro">{data.label}</span>
		<!-- svelte-ignore a11y-img-redundant-alt -->
		<img class="round" src="{ data.zenit.url }" width="100px" height="100px" alt="photo"/>
		<h3>{data.title}</h3>
		<p>{ data.bio[0].text }<br/></p>
                <h4>{data.locatie}</h4>
		<div class="buttons">
	        <button class="primary">{data.message}</button>
		<button class="primary ghost"> {data.follow}</button>
		</div>
		<div class="skills">
	        <h4>{data.skill}</h4>
	        <ul>
		<li>{ data.skills[0].text}</li>
		</ul>
	        </div>
	</div>
</main>
```

