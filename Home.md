# Jambi: An HTML5 game development platform

The goal of Jambi is to make game development approachable, collaborative, and open.

## Roadmap

The first step of this involves creating a sort of "[CodePen](https://codepen.io/) for [Phaser](https://phaser.io/)" application.  In other words, an application that simplifies code editing and asset management, but streamlined for Phaser game development.  This application will be self-contained and not interact with external services.  It will be called **JambiUI**.

The second step involves creating a platform to support JambiUI.  This will be an external service that JambiUI uses as a means to store the assets created and managed by users.  This will be fully integrated into the JambiUI user experience.  This component is not yet named and may build upon [Undertow](https://github.com/jeremyckahn/undertow).

The third step involves implementing game sharing and publishing capabilities within the client and server.  The idea is that it should be easy to prototype an idea for a game, get it in front of people, and allow them to play or fork it.

The fourth step involves creating "rich" authoring tools implemented at modules.  Think graphical sprite editors, animation tools, and audio editors.  Basically, anything an indie game developer might need in order to create a fun video game.  This step doesn't really have a clear image of "done;" it will be an ongoing part of Jambi's development.

* These modules should be composable and configurable so that users can easily create a game IDE that suits their needs.

***

The ultimate goal of Jambi is to provide an open source alternative to [RPG Maker](https://en.wikipedia.org/wiki/RPG_Maker).  Building upon the systems developed as a result of the previous steps, Jambi should facilitate end-to-end development and publishing of high-quality JRPG video games.