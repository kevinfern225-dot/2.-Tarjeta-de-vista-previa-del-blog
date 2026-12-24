# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Frontend Mentor - Blog preview card solution](#frontend-mentor---blog-preview-card-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
  - [Author](#author)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

A blog preview card about HTML and CSS, featuring informative text alongside the developer's profile photo and name.

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Screenshot of the solution](./assets/images/Captura%20de%20pantalla%202026-12-24%20173109.png)

### Links

- Solution URL: [GitHub Repository](https://github.com/kevinfern225-dot/2.-Tarjeta-de-vista-previa-del-blog)
- Live Site URL: [Solution website](https://kevinfern225-dot.github.io/2.-Tarjeta-de-vista-previa-del-blog/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow
- Accesibility

### What I learned

In this project, I learned:
- How to align items using CSS Flexbox, this was the main challenge during development.

```css
footer {
    display: flex;
    gap: 13px;
    align-items: center;
}
```
- New techniques for responsive design and accesibility, through this, I was able to learn how to enlarge and shrink text.

```css
h1 {
    font-size: clamp(1.2rem, 1rem + 1vw ,1.5rem);
}
```

- The `:hover` pseudo-class.

```css
h1:hover {
    color: hsl(47, 88%, 63%);
}
```

- The direct child combinator.

```css
article > p {
    color: hsl(0, 0%, 42%);
    font-weight: 500;
    font-size: 1rem;
    margin-bottom: 25px;
}
```

### Continued development

For my future projects, I want to create more complex designs using CSS Flexbox, more about CSS Grid and responsive design using media queries, and more about accesibility.

## Author

- GitHub - [kevinfern225-dot](https://github.com/kevinfern225-dot)
- Frontend Mentor - [@kevinfern225-dot](https://www.frontendmentor.io/profile/kevinfern225-dot)