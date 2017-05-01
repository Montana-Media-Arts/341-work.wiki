# Your First CSS HW; with Colors and Typography

_Due: Monday, April 3rd_

For your first CSS based homework you are to create a web page with either a fictional story, or a news-like report. The goal of this page will be to present the content in a way that _supports_ & _presents_ the content as best it can.

## Content Specs

- As mentioned, your content should be a fictional story or news-like report. This should be well written. Marks will be deducted for sloppy or poorly written content.

- The page should have a clear Title.


## CSS Specs

You will be able to accomplish this task through a mixture of well written HTML that follows best practices for structure and style rules applied via Cascading Style Sheets or CSS.

Through your CSS you should accomplish, at a minimum, the following;

#### Typography

- The use of two complimentary fonts, each imported through the [google fonts API](https://montana-media-arts.github.io/mart341-webDev/modules/week-8/external-fonts-web/), or by including and linking to [external font-package files](https://montana-media-arts.github.io/mart341-webDev/modules/week-8/external-fonts/).
    - These fonts should support the affect of the pages content.
    - The fonts should be visually appealing, without distracting from the content.
- Your story should be embellished visually through the use of; emphasized text, strong text, colored text.
    - This means you will need to import all of the appropriate font-family varieties for your body font.
    - Remember; One way of selecting specific words to alter with color, is to wrap them in a `<span>...</span>` element with a unique ID or class name.
- You should be purposeful and deliberate in your text setting with the following properties;
    - `font-size:`
    - `text-align:`
    - `line-height:` - Leading
    - `letter-spacing:` and/or `word-spacing:` - Kerning
    - `font-variant:` and/or `text-transform:`
    - `text-indent:`
    - `text-decoration:`
        - This includes with links, if you have any.
    - Regardless of whether you actually use all of these properties, you need to justify your choices about the use of all of these properties in your weekly readme.md/write-up.
- You must use at least one ["pseudo-element"](https://montana-media-arts.github.io/mart341-webDev/modules/week-8/fist-letter-line/).
    - `::first-letter {}`
    - `::first-line {}`
- You must use at least one ["pseudo-class"](https://montana-media-arts.github.io/mart341-webDev/modules/week-8/psuedo-classes/).
    - `:hover {}`
    - `:active {}`
    - [View More Here](https://www.smashingmagazine.com/2016/05/an-ultimate-guide-to-css-pseudo-classes-and-pseudo-elements/)

#### Color

- You should identify and choose a color palette that you will utilize for your page.
    - You should discuss why you choose the colors you did.
    - This color palette should be used to color the;
        - background
        - emphasized text
        - headings
        - headings background
    - You may choose to use a neutral color such as black, dark gray, or light gray (depending on your background color) for the text color itself.

#### Specific Parts

##### Title

The title should be styled uniquely from the rest of the content.
    - The title should be visually clear.
    - The styling of the title should help the reader identify it.
    - But the styling of the title should relate to, and complement the rest of the page.

##### Headings

In addition to a title, your content should be distinguished, separated, and prepared with logical headings and possible sub-headings.

As with the page title, these should be;

- Visually clear
- Not detract from the page
- But work with the rest of the content on the page.

##### Body Text

The main text of this document should be easy to read. You can accomplish this by thinking about the points discussed above in CSS Specs.

As mentioned above, you body text should be embellished by marking some of it as strong, emphasized, and using color to further set text apart.

You should also have one paragraph element that requires special styling. An example of this may be a "long quote" in which you make the entire thing italic, and slightly alter the text color and background color.


## HTML Specs

Your HTML document should be a well formatted document leveraging all of the skills gathered during the past 6 weeks from our HTML section.

This means proper use of all elements, including the `<head>` & `<body>` elements, as well as structural elements that define headings, paragraphs, sections, etc, and semantic elements.

Your document should use proper indentation, line breaks, and generally be highly readable.


## Directory Structure

You are to write you CSS in a separate `.css` file that is placed in a `css/` directory.

This means your directory structure should probably look like;

```bash
.
├── css
│   └── style.css
└── index.html
```

Unless you are using external fonts (as opposed to the google fonts API), in which case it might look like;

```bash
.
├── css
│   ├── fonts.css
│   └── style.css
├── fonts
│   ├── myFont-1-bold-italic.otf
│   ├── myFont-1-bold.otf
│   ├── myFont-1-italic.otf
│   ├── myFont-1-normal.otf
│   └── myFont-2-normal.otf
└── index.html
```

#### Linking to the CSS

Since you are to link to an external style sheet, you will need to remember to tell the browser to grab it from the `index.html` file. Assuming the directory structure we just specified, you could accomplish by placing the following line at the end of your `<head>` element.

```html
<link rel="stylesheet" href="./css/style.css">
```

<br /><hr />


# SUBMISSIONS

_Please add your submission links here._


## Section 50 (Moles)

- Tylissa Gordon [HW 8 Repo Directory](https://github.com/gordonty/341-work/tree/master/week-8-hw), [live Website](https://gordonty.github.io/341-work/week-8-hw/)
- Katherine Cier [HW 8 Repo Directory](https://github.com/katecier/340-work/tree/master/week-08-hw), [live Website](https://katecier.github.io/340-work/week-08-hw/)
- Stephen Round [HW 8 Repo Directory](https://github.com/StephenRound/341work/tree/master/week-08#decoration), [Live Website](https://stephenround.github.io/341work/week-08/)
- Karli Cotton [HW 8 Repo Directory](https://github.com/kccotton/341-work/tree/master/week-08-hw), [Live Website](https://kccotton.github.io/341-work/week-08-hw/)
- Marc Hendrickson [HW 08 Repo Directory](https://github.com/marchendrickson/341-work/tree/master/HW-08), [Live Website](https://marchendrickson.github.io/341-work/HW-08/)
- Sierra Shaw [HW 08 Repo Directory](https://github.com/MistaSierra/341-work/tree/master/week-08-hw), ["Live" Website](https://MistaSierra.github.io/341-work/week-08-hw/)
- Hyein Kang [HW 08 Repo Directory](https://github.com/hyeink/341-Work2/tree/master/HW-8), [Live Website](https://hyeink.github.io/341-Work2/HW-8/)
- Aspen Runkel [HW 08 Repo Directory](https://github.com/aspen-runkel/mart341-S17/tree/master/week-08-hw), [Live Website](https://aspen-runkel.github.io/mart341-S17/week-08-hw)
- Zachary Krell [HW 08 Repo Directory](https://github.com/ZachKrell/341-work/tree/master/Week-08-HW), [Live Website](https://zachkrell.github.io/341-work/Week-08-HW/)
- Valerie Rinder [HW 08 Repo Directory](https://github.com/ARoomFullofBees/341-work/tree/master/HW-08), [Live Website](https://aroomfullofbees.github.io/341-work/HW-08/)
- Shanelle Parker [HW O8 Repo Directory](https://github.com/shanellerparker/341-Homework/tree/master/week-08-assignment), [Live Website](https://shanellerparker.github.io/341-Homework/week-08-assignment/)
- Emily Griffin [HW O8 Repo Directory](https://github.com/egriffin2/341-work/tree/master/HW-8), [Live Website](https://egriffin2.github.io/341-work/HW-8/index.html)
- Jackson Wagner [HW 08 Repo Directory](https://github.com/jackson-wagner/340-work/tree/master/week-08-assignment), [Live Website](https://jackson-wagner.github.io/340-work/week-08-assignment/)
- Ashlyn Lyons [Hw 08 Repo Directory](https://github.com/ashlynlyons13/341-work/tree/master/week-08), [Live Website](https://ashlynlyons13.github.io/341-work/week-08)
- Shelby Swanson [HW 08 Repo Directory](https://github.com/shelbsjean/340-work/tree/master/week-08-hw), [Live Website](https://shelbsjean.github.io/340-work/week-08-hw/)
- Mason Birgenheier [HW 08 Repo Directory](https://github.com/mason-birgenheier/341-Work/tree/master/Week%208), [Live Website](https://github.com/mason-birgenheier/341-Work/blob/master/Week%208/Index.html)

## Section 51 (Evans)

- Olivia Coleman [HW 8 Repo Directory](https://github.com/OliviaColeman/341-Work/tree/master/hw-08), [Live Website](https://oliviacoleman.github.io/341-Work/hw-08/)
- Jacob Williams [HW 8 Repo Directory](https://github.com/JakeTheFlare/341-work/tree/master/HW-8), [Live Website](https://jaketheflare.github.io/341-work/HW-8/index.html)
- Tim Kolberg [HW 8 Repo Dir](https://github.com/timkolberg/341-work/tree/master/week-08-hw), [Live Website](https://timkolberg.github.io/341-work/week-08-hw/index.html)
- Micah Pengilly [HW 8 Repo Directory](https://github.com/mcpengilly/341-work/tree/master/week-08-hw), [Live Website](https://mcpengilly.github.io/341-work/week-08-hw/)
- Alyssa Blank [HW 8 Repo Directory](https://github.com/AlyssaBlank/341-work/tree/master/week-08-hw), [Live Website](https://alyssablank.github.io/341-work/week-08-hw/)
- Marcus Milyko [HW 8 Repo Directory](https://github.com/akasharose/MART341_WebDev/tree/master/week_08_homework), [Live Website](https://akasharose.github.io/MART341_WebDev/week_08_homework/index.html)
- Victoria Lassettre [HW 8 Repo Directory](https://github.com/VictoriaLassettre/341-work/tree/master/hw-8), [Live Website](https://victorialassettre.github.io/341-work/hw-8/index.html)
- Olivia Gomes [HW 8 Repo Directory](https://github.com/livgomes/week-08-Hw.git), [Live Website](https://livgomes.github.io/week-08-Hw/index.html)
- Marc Lenahan [HW 8 Repo Directory](https://github.com/MarcLenahan/341-work/tree/master/HW-8), [Live Website](https://marclenahan.github.io/341-work/HW-8/)
- Jessie Devine [HW 8 Repo Directory](https://github.com/Jessie-Devine/341-work/tree/master/week-08-hw), [Live Website](https://jessie-devine.github.io/341-work/week-08-hw/)
- David Cowan [HW 8 Repo Directory](https://github.com/DaveCowan636/HomeWork-08), [Live Website](https://davecowan636.github.io/HomeWork-08/)
- Scott LaForest [HW 8 Repo Directory](https://github.com/scottyla19/341-work/tree/master/WK-08), [Live Website](https://scottyla19.github.io/341-work/WK-08/)
- Cathryn Haberman-Fake [HW 8 Repo Directory](https://github.com/cathryn-haberman/341_work/tree/master/week-08-hw), [Live Website](https://cathryn-haberman.github.io/341_work/week-08-hw/index.html)
- Jackson Carol [HW 8 Repo Directory](https://github.com/JackCarol59/MART-341-Work/tree/master/Week-08-HW), [Live Website](https://jackcarol59.github.io/MART-341-Work/Week-08-HW/index.html)
- Ellen Kuehl [Hw 8 Repo Directory](https://github.com/ellenkuehl/341Work/tree/master/Week-07-hw), [Live Website](https://ellenkuehl.github.io/341Work/Week-07-hw/index.html)
- Cody Decker [Hw 8 Repo Directory](https://github.com/ellenkuehl/341Work/tree/master/Week-07-hw), [Live Website](https://github.com/CRDecker96/WebDev341/blob/master/HW-8/index.html)
