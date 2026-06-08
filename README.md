# Frontend Mentor - Social links profile solution

This is my solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). 

## Table of contents
- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
- [AI Collaboration](#ai-collaboration)

## Overview

### The challenge
Users should be able to:
- See hover and focus states for all interactive elements on the page.
- View the optimal layout depending on their device's screen size (Responsive Design).

### Links
- Solution URL: [Add your GitHub repository link here]
- Live Site URL: [Add your live preview link here]

## My process

### Built with
- Semantic HTML5 markup
- CSS Custom properties
- CSS Grid (For main container centering)
- CSS Flexbox (For card content alignment)
- Mobile-first workflow approach

### What I learned
During this challenge, I learned how to combine **CSS Grid** and **CSS Flexbox** effectively. Grid was perfect for centering the entire card on the screen, while Flexbox helped me align the items inside the card vertically.

I also faced a challenge with responsiveness on mobile screens where the padding was causing the layout to break. I fixed this by using:
```css
*, *::before, *::after {
    box-sizing: border-box;
}

Using box-sizing: border-box completely solved the issue because it forces the browser to include padding in the element's total width and height, keeping the card perfectly fluid and adaptable on all screens without needing complex media queries!

AI Collaboration
I used Gemini assistant during this project to help me debug the button hover states, optimize my CSS structure for mobile responsiveness, and clean up my code. It was a great learning experience!