# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

**Note: Delete this note and update the table of contents based on what sections you keep.**

## Overview

This is my first frontend Mentor Challenge. It is called the QR Code Challenge. While the overall display looks simple, it is unwise to underestimate the coding process behind it.

I learned that the hard way T_T

### Screenshot

![Final Image of the QR Code Challenge](image.png)


### Links

- Solution URL: [Add solution URL here](https://github.com/latefireqwerty/1-QR-Code-Challenge)
- Live Site URL: [Add live site URL here](https://latefireqwerty.github.io/1-QR-Code-Challenge/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox

### What I learned

I started with putting all written contents and the QR image in HTML. It was rather a simple task of deciding which part is the header and the paragraph.

To see how you can add code snippets, see below:

```html
</head>
<body>
  <div class="qr">
    <img src="images/image-qr-code.png" alt="QR code to visit Frontend Mentor">

    <div class ="card_content">
  <h1>Improve your front-end skills by building projects</h1>

  <p>Scan the QR code to visit Frontend Mentor and take your coding skills to the next level</p>
  </div>
</div>
  <footer class="attribution">
    Challenge by <a href="https://www.frontendmentor.io?ref=challenge">Frontend Mentor</a>. 
    Coded by <a href="#">Your Name Here</a>.
  </footer>
</body>
</html>
```
I did not change anything to the footer and left the head section as it is. In this challenge, the style.css file is not added since the simplicity of the challenge allows me to edit it using the 'style' property instead.

Now, let's move on to CSS

I admit, this part is rather.... complex as to what I expected. Putting the background-color and deciding the font size is rather easy but positioning the properties in its intended place proves to be harder than simply dragging a box in Microsoft PowerPoint.

I had to refer to W3School reference on Flexbox display, and even that it did not work; I can't seem to manage to place the div .qr box in the middle of the screen! 

After tinkering with the flexbox position multiple times I decided to ask AI what was going on. It turns out that to vertically position the box, I have to change property of it's parent element. Which is the body.

```css
body{
      background-color: hsl(212, 45%, 89%);
      min-height: 100vh;
      margin: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      flex-direction: column;
      font-family: 'Outfit', Arial, sans-serif;
    }
```
After I changed the display to flex, will then the box is aligned to the middle of the screen.

```css
.qr{
      display: flex;
      flex-direction: column;
      width: min(90vw, 320px);
      margin: auto;
      padding: 1.5rem;
      background-color: hsl(0, 0%, 100%);
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
      border-radius: 16px;
    }
```
After solving the positioning, it is just the matter of making the size of each property equivalent to the size of the screen. Again that's the hard part for me. I played around px, % and em but it all doesn't make any sense. Again, I asked AI for assistance and learned the signiicane of vw and the syntax for min (size, size). But.... I still need to learn more about that.

To pour salt in the wound. I had a difficult time trying to submit my solution. The concept of typing something in the terminal and transferring the code into GitHub feels like some Matrix-esque task. It was so confusing for me. Luckily AI guided the step by step and I can now commit(copy the code) and push (send the code) to GitHub.


### Continued development

This exercise helped me detect my own weakness which is positioning and relative sizing. I need to sit down, review my notes, perhaps look at tutorials and explanation so that I can better understand how it works.

### Useful resources

- [W3School](https://www.example.com) - Helped me understand the syntax for FlexBox display.

### AI Collaboration

I first used Copilot to assist me in understanding the syntax for FlexBox display.

I also used the AI in VSC to assist me in analyzing the code and how to transfer it to GitHub



## Author

- GitHub - [@latefire](https://github.com/latefireqwerty)
- Frontend Mentor - [@latefireqwerty](https://www.frontendmentor.io/profile/latefireqwerty)


## Acknowledgments

Thank you to Frontend Mentor for guiding me on my first challenge.