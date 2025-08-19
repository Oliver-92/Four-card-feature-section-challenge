# Frontend Mentor - Four card feature section solution

Este proyecto es una solución al reto [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). 

## Tabla de contenidos

- [Descripción general](#overview)
  - [El desafío](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [Mi proceso](#my-process)
  - [Tecnologías utilizadas](#built-with)
  - [Lo que aprendí](#what-i-learned)
- [Autor](#author)
- [Agradecimientos](#acknowledgments)

## Descripción General

### El desafío

Los usuarios deberían poder:

- Ver el diseño óptimo para el sitio según el tamaño de la pantalla de su dispositivo

### Screenshot

![](./images/screenshot.jpg)

### Links

- [Solución](https://www.frontendmentor.io/solutions/four-card-feature-section-using-css-grid-CcpvxnWwne)
- [URL del sitio](https://oliver-92.github.io/Four-card-feature-section-challenge/)

## Mi proceso

### Tecnologías utilizadas

- HTML5
- Propiedades personalizadas de CSS
- Grid
- Metodología mobile-first

### Lo que aprendí

Durante el desarrollo de este proyecto, reforcé mis conocimientos sobre maquetación con Grid y buenas prácticas para el diseño responsivo, utilizando grid-areas para estructurar el HTML. También trabajé en mantener una estructura clara del HTML antes de aplicar estilos.

Ejemplo de código que me gustó cómo quedó:

```css
.card_container {
        grid-template-columns: repeat(3, 1fr);
        grid-template-areas: 
        ".     card-1       ."
        "card-2 card-1 card-3"
        "card-2 card-4 card-3"
        ".      card-4      .";
        gap: 2em;
    }
```

## Autor

- Website - [Ezequiel Oliver](https://oliver-92.github.io/Portafolio/)
- Frontend Mentor - [@Oliver-92](https://www.frontendmentor.io/profile/Oliver-92)

## Agradecimientos

Gracias a la comunidad de Frontend Mentor por el desafío y al autor del diseño original por el excelente layout de práctica.