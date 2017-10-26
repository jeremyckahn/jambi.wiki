# Jambi: An HTML5 game development platform

The goal of Jambi is to make game development approachable, collaborative, and open.

## Roadmap

The first step of this involves developing a self-contained IDE that is streamlined for developing Phaser-based games.  This IDE will not interact with external services.  This will be a fairly traditional IDE that is focused on game code editing and playtesting.

The second step involves creating a web service to support the IDE.  This will be a cloud-based platform that the IDE uses as a means to store and publish game projects created by users.  This will be fully integrated into the IDE user experience.  This web service should also offer some means of sharing games and making them easily discoverable by gamers.

The fourth step involves creating "rich" authoring tools implemented at IDE modules.  Think graphical sprite editors, animation tools, and audio editors.  Basically, anything an indie game developer might need in order to create a fun video game.  This step doesn't really have a clear image of "done;" it will be an ongoing part of Jambi's development.

* These modules should be composable and configurable so that users can easily create a game IDE that suits their needs.

***

The ultimate goal of Jambi is to provide an open source alternative to [RPG Maker](https://en.wikipedia.org/wiki/RPG_Maker).  Building upon the systems developed as a result of the previous steps, Jambi should facilitate end-to-end development and publishing of high-quality JRPG video games.