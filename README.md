# More than a game
**Live site (GitHub Pages):** https://YOUR-USERNAME.github.io/YOUR-REPO/   <!-- [EDIT] replace with your tested link -->

A hand-coded HTML and CSS artwork about gaming, play and identity. No JavaScript is used.

## a) Project description

My project is a web-based artwork exploring identity and disocvering different identities through different users. The website is structured as a game that the user navigates through, and they are able to choose different players, which represent the different types of avatars throughout the history of the internet. The level select goes through levels that represent moments in internet history, linked to how people present themselves online. I have structured this through HTML pages that the user can go through in whichever direction they want. A problem i faced was that at the start, it was too linear, meaning that there was dead ends and a lack of hidden links and ways to go back in the website, initially leaving the users stuck. I fixed this by creating text that the user can click on to go back.

## b) Seminar case studies and influences


**Week 2: net.art.** The seminar described net.art as treating the internet itself as the artwork, using HTML, hyperlinks, code and browser interaction, and it listed "aesthetics of failure and play: glitch, fragmentation, and looping" as a key idea.
- **JODI, *wwwwwwwww.jodi.org* (1995):** the browser and its code as material, with broken, confusing screens. This influenced the glitch page and the corrupted save file in Slot 3.
- **Olia Lialina, *My Boyfriend Came Back from the War* (1996):** a story told through frames and hyperlinks. This influenced using links as narrative, and presenting personal stories as save files.
- **Other Week 2 artists** (Vuk Ćosić, Heath Bunting, Natalie Bookchin): 

**Week 5: GIFs and meme culture.** The seminar covered how technical limits, such as low bandwidth, became a style: chunky pixels, short loops and tiny canvases. It also covered "under construction" banners as a DIY signal, and Lialina and Lorna Mills using looping GIFs as an art form.
- **Week 2 web history (Berners-Lee, Mosaic, net.art):** the 1991, 1993 and 1996 levels follow the timeline from the seminar.
- **Richard Vijgen, *The Deleted City*:** informs the GeoCities and lost home pages idea on the save files page.
- **Pixel and low-res aesthetic:** the constraint-as-style idea links to my pixel font, scanlines and hard-edged borders.
- **Loops and repetition:** Lorna Mills' loops link to the bonus level, where the GIF coins loop and the pages loop back on themselves.
- **Under construction culture:** 

**Research on identity.** Yee and Bailenson (2007) describe the Proteus Effect, where a person's avatar can change how they behave. This shaped the character page.

**Critical reflection.** <!-- [EDIT] This section is for my own argument and I must write it. Possible questions to answer: Who gets to choose an avatar, and who is limited by the options? Does trying on an identity online change behaviour (Yee and Bailenson, 2007), and is that freedom or manipulation? What is lost when platforms and shared worlds shut down or save files corrupt (the glitch and "overwritten" ideas)? How do commercial games and social platforms shape play differently from the experimental net.art in my case studies? Use at least one source from my references to support each point. -->

## c) Online Research
During the development of the project, I used online resources to understand specific HTML and CSS techniques and to fix problems.

* MDN Web Docs –  HTML image embed element: I used this reference to check how to embed the coin and player GIFs with the src, alt, width and height attributes.
* MDN Web Docs – HTML images: I used this guide to write alt text for the images, including leaving the alt empty on the small decorative coin in the HUD so it is not read out.
* W3Schools – HTML Links: I used this tutorial to learn how <a href> works between pages. I also used its example of placing an <img> inside an <a>, which I used for the HUD coin, the player sprite and the coins in the bonus level.
* MDN Web Docs – :target pseudo-class: I used this page to understand how to hide content until a link points to it, which I used for the character sheets and the title menu without JavaScript.
* MDN Web Docs – Subsequent-sibling combinator: I used this page to write the selector that makes the whisper link appear only while the profile box before it is hovered.
* MDN Web Docs – Using CSS custom properties (variables): I used this to store my five colours on :root and reuse them with var() across the stylesheet.
* MDN Web Docs – prefers-reduced-motion: I used this page to turn off the flicker, glitch and blink animations for visitors who have asked their device for less motion.
* MDN Web Docs – Flexbox: I used this tutorial to lay out the level select boxes with display: flex and flex-wrap, and to place the image beside the text in the fake Mosaic window.
* Drew Whitworth, University of Manchester – Images as links: I read this when thinking about how visitors can tell that an image is a link. It informed the text labels such as "1UP?" and the "back" links on each page.


## d) Further development
If I had more time, I would first replace the bracketed placeholder text on the save files page (for example "[First console. The living room floor, a borrowed controller.]") with real personal stories from other people. At the moment the saves only suggest the idea of identity told through play, and real stories would make that stronger.

I would also add more levels to the level select to carry the history of internet identity past the 2000s, such as profile photos and filters on mobile, and avatars in virtual worlds. Each new level would link back into the existing pages so the site keeps its loops and hidden routes.

Many of my hidden links rely on hovering, which does not work on touchscreens. I would redesign them so phone users can find them too, for example by using :target or :focus as well as :hover. I would also test the whole site on a phone and with keyboard-only navigation.

I would ask a few people to play through the site without instructions and note where they get stuck or never find a hidden page. My early version had dead ends, so this would show whether the current links, back text and hidden routes work for people who did not make it.

Finally, I would make more of my own looping GIFs in GIMP, for example one for each character, to push the bonus level idea of repetition and loops further.



## e) Assets and credits

**Created by me:** all HTML, CSS, layout, wording, animations, CSS-drawn graphics, coin and player GIF created by me on GIMP.

**Sourced:**
- Press Start 2P font by CodeMan38 (SIL Open Font License), loaded from Google Fonts.
- JODI (1995 onward) wwwwwwwww.jodi.org. Net art.
- Lialina, O. (1996) *My Boyfriend Came Back from the War*. Net art.
- Morningstar, C. and Farmer, F.R. (1991) 'The Lessons of Lucasfilm\'s Habitat', in Benedikt, M. (ed.) *Cyberspace: First Steps*. Cambridge, MA: MIT Press. 
- Yee, N. and Bailenson, J. (2007) The Proteus Effect: The effect of transformed self-representation on behavior. *Human Communication Research*, 33(3), pp. 271-290.
- Greene, R. (2004) *Internet Art*. London: Thames & Hudson. 
