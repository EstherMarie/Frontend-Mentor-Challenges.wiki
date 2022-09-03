 Frontend Mentor - Advice generator app solution

This is a solution to the [Advice generator app challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/advice-generator-app-QdUG-13db). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:


* View the optimal layout for the app depending on their device's screen size
* See hover states for all interactive elements on the page
* Generate a new piece of advice by clicking the dice icon


### Screenshot

![Desktop - 1440px](https://cdn.discordapp.com/attachments/998310329668862052/998311060748640388/Captura_de_tela_2022-07-17_-_16.30.40.png)

### Links

- Solution URL: [Advice Generator App Components](https://www.frontendmentor.io/solutions/advice-generator-app-with-react-typescript-nextjs-and-fetch-api-Nf-TFbfKub)
- Live Site URL: [Advice Generator App](https://frontend-mentor-challenges-esthermarie.vercel.app/advice-generator-app)
- [Figma](https://www.figma.com/file/L9aBWBHsFjWphDxthyDaER/Frontend-Mentor-Challenges?node-id=0%3A1)

## My process

### Built with

- Semantic HTML5 markup
- Accessibility:
  - Keyboard test
  - Screen reader
  - Testing tools: axe DevTools, Wave, pa11y
- Mobile-first workflow
- [React](https://reactjs.org/) - JS library
- [Next.js](https://nextjs.org/) - React framework
- [Styled Components](https://styled-components.com/) - For styles
- Fetch API
- Unit tests with Jest and jest-axe
- Soon™: BEM methodology

### What I learned

- First time using Fetch API! 

I've been having some problems with cache when fetching data. With Axios, it was very difficult to fetch new advice… all requests were being sent, but the app couldn't update the advice because of cache. My solution was to use Fetch API with a `no-cache`.

```js
fetch('https://api.adviceslip.com/advice', {
  cache: 'no-cache',
})
```

- First time using Unit Tests (and mocking fetch)!

Since fetch isn't present in Node, it was necessary to make a decision: replace Fetch API with Axios or `node.fetch`, or use a Jest mock. I decided to try mocking fetch and was very lucky to find a solution in Stack Overflow 😃 

```js
global.fetch = jest.fn(() =>
  Promise.resolve({
    json: () =>
      Promise.resolve<ApiData>({ slip: { id: 0, advice: 'Advice' } }),
  }),
) as jest.Mock;
```

- GitHub Workflow checking Unit Tests and using pa11y


### Continued development

- Apply BEM Methodology
- Fetch data with axios
- Apply some transitions with CSS
- Learn more about Unit tests!

### Useful resources

- [Adrian Bolonio's article: Automating the accessibility tests of your source code with GitHub Actions](https://www.adrianbolonio.com/en/accessibility-github-actions/) 

## Author

- Frontend Mentor - [@EstherMarie](https://www.frontendmentor.io/profile/EstherMarie)

## Acknowledgments

I would like to thank every happy person who helped me with suggestions, links and examples! 😄 
