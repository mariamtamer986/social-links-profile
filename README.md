# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![Screenshot of my solution](./assets/images/image.png)

### Links

- Solution URL: [Github Repo](https://github.com/mariamtamer986/social-links-profile)
- Live Site URL: [Live site URL](https://mariamtamer986.github.io/social-links-profile/)

## My process

### Built with

- HTML5 markup
- CSS
- Flexbox
- CSS transitions
- [Google Fonts](https://fonts.google.com/) - Inter

### What I learned

**Centering the card with Flexbox**

At first I only had Flexbox on the card, so its *contents* were centered, but the card itself wasn't. I learned that an element can't center itself by centering its own contents — its **parent** decides where it sits. Making `body` a flex container fixed it.

**`max-width` vs `min-width`**

When I centered the card, it suddenly got narrower. That's because `align-items: center` stops a child from stretching, and `max-width` only means "**at most** this wide" — it doesn't force the element to be that wide. `min-width` means "**at least** this wide", but that made the card overflow on small phone screens.

The fix was to combine three rules: a percentage width to push the card wide, plus a maximum and minimum to keep it within limits:

```css
.card {
    width: 50%;
    max-width: 400px;
    min-width: 300px;
}
```

**Hover and focus states with transitions**

I learned that `transition` only describes *how* a change happens (which property, how long, what easing), not *what* it changes to. The new colors go in the `:hover` rule, and the `transition` goes in the normal rule so the effect is smooth both on and off.

I also found out that `:hover` only works with a mouse. Keyboard users who press Tab need `:focus-visible`. Using a comma, one rule can cover both:

```css
.card button:hover, .card button:focus-visible {
    background-color: #C4F82A;
    color: #141414;
}
```

**The `:not()` selector**

I learned that CSS can select "everything except" something using `:not()`, for example all paragraphs in the card except the one with a certain class.

### Continued development

- **Semantic HTML:** The social buttons take the user to other websites, so they should really be links (`<a>`) instead of `<button>` elements. I want to get better at choosing the right element for the job.
- **Responsive design:** I want to practice media queries for cases where a layout needs to look different on mobile, not just shrink.
- **Accessibility:** Keep thinking about keyboard and screen reader users from the start of a project.

### Useful resources

- [MDN - :not()](https://developer.mozilla.org/en-US/docs/Web/CSS/:not) - Explains how to exclude elements from a selector.
- [MDN - transition](https://developer.mozilla.org/en-US/docs/Web/CSS/transition) - Helped me understand what goes inside the `transition` property.
- [MDN - :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - Showed me how to style elements for keyboard users.
- [MDN - Using media queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Using_media_queries) - For making layouts change on different screen sizes.

### AI Collaboration

I used **Claude Code** in VS Code as a mentor during this project. It was set up (through the challenge's `AGENTS.md` file) to give hints and explanations instead of writing the code for me.

- **How I used it:** asking questions when I got stuck, like why my card stopped being centered, why its width changed, and why my transition wasn't working.
- **What worked well:** the analogies (like "`max-width` is *at most* 10 cookies, not *exactly* 10") made things click, and having to find the fix myself helped me remember it.
- **What didn't:** sometimes the explanations were too long and I got lost. Asking it to explain more simply helped.

## Author

- GitHub - [Mariam Tamer](https://github.com/mariamtamer986)
- Frontend Mentor - [@mariamtamer986](https://www.frontendmentor.io/profile/mariamtamer986)
