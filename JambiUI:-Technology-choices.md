> The goal of Jambi is to make game development approachable, collaborative, and open.
>
> The first step of this involves creating a sort of "[CodePen](https://codepen.io/) for [Phaser](https://phaser.io/)" application.  In other words, an application that simplifies code editing and asset management, but streamlined for Phaser game development.  This application will be self-contained and not interact with external services.  It will be called **JambiUI**.

## Front end framework and libraries

* React
* Sass
* Codemirror

## Target platform

Options:

* Standard in-browser SPA
* Electron app
* Google Chrome App

A few things to consider in making this decision:

* Local storage capacity
* Ease of development/releases
* Vendor lock-in
* Ultimately JambiUI should be implemented as a generic component that can be integrated into a variety of HTML5-based platforms

## CSS organization

Options:

* [CSS-in-JS](https://medium.freecodecamp.org/css-in-javascript-the-future-of-component-based-styling-70b161a79a32)
* Centralized Sass files
* Styles packaged with their respective components (like [Stylie](https://github.com/jeremyckahn/stylie/tree/master/scripts/components))