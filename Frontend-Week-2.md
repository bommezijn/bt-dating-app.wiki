# Progressive Enhancement

Progressive Enhancement is a  methodology that allows web developers to concentrate on building the best possible website while balancing issues inherent in those websites being accessed by multiple unknown user-agents(Dwyer, 2009).

Progressive enhancement is the principle of starting with a solid foundation and adding on top of that. The perfect illustration of this would be a cake.
The cake consists of the fundamental, the soft part which we all like. On top of that, when the cake itself is completed, we can decorate the cake (CSS). When we call it a day with it being pretty, we top it off with the interaction, blowing the candles.

Cake example             |  Human body example
:-------------------------:|:-------------------------:
![](https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_javascript.png?format=jpg&quality=90&v=1487158840)  |  ![](https://scontent-ams4-1.cdninstagram.com/v/t51.2885-15/fr/e15/p1080x1080/100963385_107407560893608_6736304356341673805_n.jpg?_nc_ht=scontent-ams4-1.cdninstagram.com&_nc_cat=1&_nc_ohc=4Uaa3XOWJC0AX9NVcXm&oh=a5cc57174048dad805b86160853e4d10&oe=5EF659F5)


Another example that I use when I have to explain what I am studying and what I aspire to be is the human body.
The body consists of three parts, the skeleton (HTML), the skin (CSS), and the brain (JS). It summarizes the core of web development; without the other, it cannot function, stand up or be pleasant to the eyes. The Instagram post from thecodecrumbs visually presents it well, in my opinion (thecodecrumbs, 2020).

## Core principles

No internet connection throughout the world is equal, anywhere in the world, we as developers should prepare for this by developing a solid core that can be used without CSS or JS for that matter. If the core works, you have a minimum viable product that anyone can use in the world.

**This can be further divided in six core principles**
* Basic content should be accessible to all web browsers
* Basic functionality should be accessible to all web browsers
* Sparse, semantic markup contains all content
* Enhanced layout is provided by externally linked CSS
* Enhanced behavior is provided by unobtrusive, externally linked JavaScript
* End-user web browser preferences are respected

Luna May wrote a great article about Progressive Enhancement and how to apply it. Instead of using metaphors or actual dev lingo, she categorized it into three layers **functional**. **usable** and **pleasurable** (Johansson, 2020).

The functional Layer consists and focusses on the semantic usage and concrete structure of HTML, no feature can be built the right way if the HTML isnt precise. Luna quoted the following;
> every form element such as input fields and radio buttons, should be treated as a form.
> -Luna May Johansson

The usable layer, focusses on the usability of the feature and enhancing it. Enhancement should add to the usability of the feature. Examples of such are `:hover :focus` but also basic styling.

The pleasurable layer, the creme de la creme, making it pleasurable. It focusses on the pleasure part of the UX. in this stage you add JS, animations and other functions that improve the experience. An example would be _saving on change_. This would allow the user to only have to type the change and not physically send it themselves.


## In the context of the dating app

Progressive Enhancement would be implemented by creating a solid HTML frame, making sure the feature works without CSS or JS. When the HTML validates the requirements for a minimum viable product, I will proceed to the CSS. How does it need to be visualized to convey the message, be usable, and enjoyable user experience? At last, I would look at how I can enhance the user experience further with JS. Does the dating app save on change? Does the app benefit from animations like fade out on swipe, a drawer closing type of animation to make it visually appealing?

[* See sources](../wiki/Sources#frontend-week-2)

# Progressive Disclosure

> Is an interaction technique that delays the appearance of advanced or little used options to reduce the number of errors and faciliate user learning
> -Ortega, 2018

Progressive disclosure is the art of removing complexity, simplifying and making the right choices to make a product as easy as possible for the user, while hiding semi-unrelated items for the eyes until navigating to the extra bits. An example of this would be the NS ticket machines.
![](https://www.amsterdamtips.com/news/wp-content/uploads/2019/02/ns-ticket-machine-screen.jpg)

At first glance at the machine you will not see all available options. First you get to pick between the four most important choices, then you proceed with the next step.

Probably in my opinion the easiest way to explain **Progressive Disclosure** is the following; Only show necessary information at a point of interaction, remove or hide the more advanced interaction until the user actively searches for it.

![](https://user-images.githubusercontent.com/799683/28683839-1e6314ca-72d0-11e7-98f6-0b99587635f0.png)

# Homework

[Exercise from EloquentJavascript](https://eloquentjavascript.net/14_dom.html#i_VSftnyRTsV)

## Read

Read these chapters from Eloquent JavaScript:

[Chapter 13: JavaScript And The Browser](https://eloquentjavascript.net/13_browser.html)
[Chapter 14: The Document Object Model](https://eloquentjavascript.net/14_dom.html)

**_[See sources](../wiki/Sources#frontend-week-2)_**