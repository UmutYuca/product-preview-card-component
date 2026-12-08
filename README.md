# Frontend Mentor - Product preview card component solution

This is my solution to the Product preview card component challenge on Frontend Mentor.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [What tripped me up](#what-tripped-me-up)
  - [Continued development](#continued-development)
  - [AI collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive product preview card featuring a perfume product, including its image, description, pricing and an add-to-cart button. The layout adapts to different screen sizes using responsive images and CSS media queries.

### The challenge

Users should be able to:

- View the product card on different screen sizes.
- See the appropriate product image depending on the screen size.
- View hover and keyboard focus states for the add-to-cart button.

### Screenshot

![Product preview card](./screenshot.jpg)

### Links

- Repository URL: [GitHub Repository](#https://github.com/UmutYuca/product-preview-card-component)
- Live Site URL: [Live Demo](#https://product-preview-card-component-one-sable.vercel.app/)

## My process

I started by building the HTML structure and then moved on to styling the product card with CSS. I followed a mobile-first approach and used a media query to create a two-column layout for larger screens. I also used the `<picture>` element to display different product images depending on the screen size.

### Built with

- Semantic HTML5 markup
- CSS custom properties for the color palette
- Flexbox for layout and alignment
- CSS Grid for centering the card
- Mobile-first workflow
- CSS media queries
- Responsive images using the `<picture>` element
- Google Fonts (Montserrat and Fraunces)

### What I learned

**Using the `<picture>` element for responsive images**

I learned how to use the `<picture>` element with the `<source>` element and its `media` attribute to display different images depending on the screen width.

```html
<picture>
  <source
    media="(min-width: 48em)"
    srcset="./images/image-product-desktop.jpg"
  />
  <img
    src="./images/image-product-mobile.jpg"
    alt="Gabrielle Chanel perfume bottle"
  />
</picture>
```

**Adjusting text appearance with CSS**

I practiced using `letter-spacing` to control the spacing between letters and `text-transform` to change the capitalization of text.

**Using `object-fit: cover`**

I had previously read about `object-fit`, but this was the first time I used `object-fit: cover` in a project. It helped me make the product image fill its container while preserving its aspect ratio.

### What tripped me up

**Managing the image and content heights in the desktop layout.**

One thing I had to look more closely at was how Flexbox handles the height of its immediate children. When the content section stretches to match the image height, the image itself does not automatically fill that height when using `height: auto`.

I explored how `height: 100%` and `object-fit: cover` work together to make the image fill its container without distorting it.

### Continued development

- Improve my understanding of responsive images and layouts.
- Become more confident with Flexbox and sizing behavior.
- Keep improving typography and spacing decisions.
- Practice writing cleaner and more maintainable CSS.

### AI collaboration

I used ChatGPT as a learning and review partner during this project.

- I asked questions about HTML elements and CSS properties to understand how they work.
- I used feedback to identify areas for improvement and make adjustments myself.
- I focused on understanding the reasoning behind responsive layouts, image sizing and accessibility decisions.

## Author

- Frontend Mentor - [@UmutYuca](https://www.frontendmentor.io/profile/UmutYuca)
- GitHub - [@UmutYuca](https://github.com/UmutYuca)
