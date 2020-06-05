# Week 4: Coding Standards

## Linting (research)

When researching what linting was I found this remark about it which summarizes the essential activity.

> Linting is the process of running a program that will analyse code for potential errors.
> -Oded

A very short history lesson: Lint was the name of a program that would go through your C code _to identify problems before_ you compiled.

Linters are used to enforce a specific coding style on the users, which is particularly handy if you work in a software development agency such as for example Google, Facebook, AirBnB.

Enforcing a certain coding style would mean the developers have to adjust to the set rules created in the linter for them to allow to push their code, run their code or have the same visual style of code so the codebase looks uniform and readable for every employee.

This can be intergrated in **My-Dating-App** to ensure I do not make syntactic discrepancies (syntax inconsistency) and ensure that I do write the same style of code. ex. ` `  ` 4 space tab or 2 space tab `  ` ` 

### Difference Syntax and Stylistic errors

Syntactic errors are rules that are enforced about the syntax writing for example making sure you cannnot save / commit an infinite for-loop.

Stylistic errors are rules that enforce the way your code looks. for example the forever debate of tab or 4 spaces.

### EditorConfig

EditorConfig helps the developer to maintain a consistent coding style throughout the same projectt, even across various editors and IDEs.

The difference between EditorConfig compared to for example ESLint is that it stylizes your code as you write. This allows the user to have one code style to be used consistently all over the codebase. Where as ESLint, doesn't just do style. It also checks whether you have syntactic errors that are defined in your rules.

In the case of **My-Dating-App team version** it would be wise to use as it enforces the same code style throughout editors and developers.

### My Poison

I would choose for [ESLint](https://eslint.org/) as it is highly extensible, documented to the teeth and the big boys in this industry are using it. Which is only kudos when you apply for an interview at [Google](https://careers.google.com/locations/amsterdam/).

Also I like how ESLint allows the developer to visually test their rules.

![image](https://user-images.githubusercontent.com/13199349/82723728-45b7e900-9cd1-11ea-8a31-66bd61ce9225.png)

This also allows me to improve my code style as I didn't really have one and found ESLint confusing as it was highlighting all my code as a warning or worse an error.

![](https://res.cloudinary.com/practicaldev/image/fetch/s--BdKgWQcw--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_66%2Cw_880/https://cdn-images-1.medium.com/max/800/1%2AudUEME0YgHCXqD4pjMxpUA.gif)

## Extensions

Something I am ashamed to admit, I am a hoarder of extensions of themes. I like to try out many things, and customize such things to my own preferences. ***But does my editor look good? I THINK SOOOO***.

There are a few extensions I install instantaneously when I get a fresh copy of VS Code

* **Auto Rename Tag** _(Quirky HTML extension, allows me to not go back and forth in the tags to change 1 tag)_.
* **Brackets Pair Colorizer 2** _(Colorizes the brackets, good when you have nested pairs ex: (((){})))_.
* **Code Time (or WakaTime)** _(registers the amount of time I have been developing)_
* **Indent-rainbow** _(colors indent to make hierarchy visible)_
* **Sass (compiler)** _(CSS preprocessor)_
* **Material Theme Icons** _(adds icons to your files)_
* **Color Highlight** _(visualizes the color you use)_
* **Markdown All in One** _(live preview of the md file you editing)_

... My themes

![image](https://user-images.githubusercontent.com/13199349/82724940-d397d200-9cd9-11ea-89d8-07ee2b065c1a.png)

Top favourite themes
| place  | name  |
|---|---|
| 1  |  [laserwave](https://marketplace.visualstudio.com/items?itemName=jaredkent.laserwave) |
| 2  |  [folabelle](https://marketplace.visualstudio.com/items?itemName=cooproton.folabelle) |
| 3  |  [morgan.codes *](https://marketplace.visualstudio.com/items?itemName=morgan-codes.morgan-codes-vscode-theme) |
| 4  |  [Material theme](https://marketplace.visualstudio.com/items?itemName=Equinusocio.vsc-community-material-theme) |
| honorable  | [Nord](https://marketplace.visualstudio.com/items?itemName=arcticicestudio.nord-visual-studio-code)  |

> [Morgan](morgan.codes) is a great developer, really into her aesthetics!

## My chaotic editor with ESLint

I prefer my editor not to be too dark that I cannot read anything but also not be too bright as that feels like stabbing my eyes with knives. Also when I am not working within a folder, VSCode's statusbar will be a yellow hue.

### Within workspace (folder)

![image](https://user-images.githubusercontent.com/13199349/82724843-2cb33600-9cd9-11ea-921a-9ac6fa04122a.png)

### Outside a folder

![image](https://user-images.githubusercontent.com/13199349/82725472-7b62cf00-9cdd-11ea-8822-db820c16936b.png)

# Requirements List

Requirements for the job story

> `When` I just signed in the dating app, `I want to` set my preferences to show people that fit my taste in movie genres and miscellaneous dating settings, `So I can` join the meat market and find my potentional match or possibly something more.

|   | Must  | Should  | Could  | Won't  |
|---|-------|---------|--------|--------|
| 1 | Set preferences  |   |   |   |
| 2 | Set minimum age  |   |   |   |
| 3 | Set maximum age  |   |   |   |
| 4 |  |  Set maximum distance  |   |   |
| 5 | Set preferred sexual pref  |   |   |   |
| 6 | Set movie preferences |   |   |   |
| 7 |  |   | Set up biography  |   |
| 8 |  |   | Insert profile photos  | swipe limitations  |
| 9 |  |  Update user profile  |  |   |
| 1o |  |   | Registration system  |   |
| 11 |  |   |   | Paid interaction  |
| 12 |  |   | Video call  |   |
| 13 |  |   | Minigames to play with match  |   |

[* See sources](../wiki/Sources#project-tech-week-4)
