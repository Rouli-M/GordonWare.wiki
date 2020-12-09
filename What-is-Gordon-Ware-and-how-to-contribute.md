
**What is Gordon Ware?**

Gordon Ware is a game similar to entries of the Wario Ware series, a Nintendo franchise around the character of Wario where the player have to complete a serie of very short, often absurd mini-games that plays increasingly faster. Gordon Ware is based on the universe of Gordon, Nantes University's old mascott from 2006. As you might've guessed, this is a student project made for fun.
If you're not familiar with Wario Ware, I'd recommend to watch some gameplay to get what's the game about https://youtu.be/VD84AknM-D8?t=149

![Gordon the Mighty, as displayed on Nantes Uni's website](https://i.imgur.com/eA2UAKK.png)
_Gordon the Mighty, as displayed on Nantes Uni's website_

The spirit of the project is that anyone can contribute by adding a short minigame, in order to create a variety of styles in the game.

**What are you using to create the game ?**

We're coding in C# and we're using [MonoGame](http://www.monogame.net/) to handle the ressources (sprites, sounds, musics, ...). The game is being made for Windows.

**How can I contribute ?**

I you want to participate in the project, you can create your own minigame and add it to the game. In order to do this, you will need a code editor ([Visual Studio](https://visualstudio.microsoft.com/fr/vs) is recommended) and [MonoGame](http://www.monogame.net/downloads/). Once both are installed on you computer, you can clone the repo and get started.
You'll need to create a new class (right click on the project > add > new item > Class > NameGame.cs with NameGame being the name of your mini-game, ending with Game).
Your class must inherit from the MiniGame class, but don't worry, there's a template class named TemplateGame that you can copy in your own class with everything required inside it.

There are already some mini-games in the code that you can compare your class to. We're also trying to keep the code as clear as possible. If you have any question or suggestion, please let us know!


**Where could I learn more about Gordon?**

Gordon sadly isn't very documented online, since he's an old mascott. However, we're trying to keep him alive by featuring him in many projects. I will link Gordon's related stuff below, and try to keep this page updated.

* Gordon Rush is a skate game featuring Gordon. https://rubidium37.itch.io/gordon-rush