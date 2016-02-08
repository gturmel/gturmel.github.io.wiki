## `<html>`

the main enchilada, the whole `document`, that which wraps all the others... except for [`<!DOCTYPE>`](#doctype), for some reason. Html stands for Hypertext Markup Language. Hyper-text refers to the fact that pages link to each other across the world. Markup means that the standard English text can be styled. Language is what html is written in, and lets us know that HTML has it's own syntax. [2]

* _parents_: none, it's the top
* _content_: _only_ [`<head>`](#head) and [`<body>`](#body)
* _display_: `block` is the default display setting of html. It means that any content in a page, or further tags, take up the entire width, or block, of the page. `Inline` displays elements on the same row, one after the other. This can run elements into each other, creating overlap. `Inline Block` gives each element it's own space, but lines them up on the same row.

### Universal Attributes

* `class` -- a space-separated list of category names
* `id`    --



## `<div>`

A generic page division that should only be used if no other, more semantic choice is appropriate. [2]

* _parents_: anything that accepts [Flow Content](1), which is a lot of things.
* _content_: any [Flow Contant][1], palpable content. This includes pretty much everything. It's very broad, which explains both how useful it is and how other choices should be used when appropriate.
* _display_: `block`, `inline-block`, `inline`. Since it is so broad a element, it can be configured any which way.

### Attributes

* Global Attributes apply to this!


## `<!DOCTYPE>`

This is the sign on the information superhighway that lets the transport trucks of the future know what to expect. It isn't a tag, but a declaration about which version of html is used to write the document.

* _parents_: This is the ultimate declaration. This is the first thing that the browser sees. It is the parent.
* _content_: `<html>`
* _display_: This is the display.

### Attributes

* Attribute aren't relevant to this declaration.

## `<!-- -->`
  Comments go here! Everything between the dashes is completely ignored by the browser. It's from one developer to another. These are used to explain the next bit of code, talk about decisions made in writing the code, and let the next person through the system have an idea of where they are. Akin to leaving a trail of pebbles in the forest to find your way back out again.

  * _parents_: This is the Oliver Twist of tags. Sorry little guy.
  * _content_: Words...nothing that shows up on screen. Nothing that the user should see.
  * _display_: Not really relevant here - comments aren't displayed.

### Attributes

* Attribute aren't relevant to this declaration.


## `<head>`

  This is like the intro to the HTML. It's something that the browser looks at to see if there is any meta-data involved in the website, such as a CSS or JS file. Will contain `<title>` (this is the tab name, which I think is cool), `<link>`, which is the bit that links CSS and JS.

  * _parents_: `<html>`
  * _content_: None. It's something that the user will never see (other than the `title`)
  * _display_: Kinda not relevant, because the only thing that anyone sees is the tab name. Everything else is hidden from the user.

  * Attributes: includes Global Attributes.


## `<body>`

This is where all of the visible website lives. [4](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/body)
)

* _parents_: `<html>`
* _content_: Holy moly, there's too much to list. It's every tag that's meant to be seen by the outside world.
* _display_: Also not really relevant, while this houses all of the elements that are displayed, there's not a whole lot that it displays.

* Attributes: includes global. Also includes a lot more, which makes sense for the fact that it contains all of the content for the whole website.

## `<section>`

Represents a generic grouping of thematic content. It should start out with a h# tag or identification of some sort. This is to be used to replace `<div>` in some instances.

* _parents_: Broad strokes here. It can be in any element that accepts [Flow Content](1), as long as it's not a child of a `<address>` element.
* _content_: [Flow Content](1), [Sectioning Content](5), and palpable content.
* _display_: I want to say typically block, since it'll encompass the whole of a chunk of a thematic grouping of content.

* Attributes: ONLY includes global Attributes.

## `<article>`

This tag will contain any self-contained composition in a document. It's intended to be able to be reproducible on it's own.

* _parents_: Any element that accepts [Flow Content](1)
* _content_: [Flow Content](1), [Sectioning Content](5), and palpable content.
* _display_: Block, Inline, inline-block.

* Attributes: ONLY includes global Attributes.

## `<nav>`

This tag will contain the bulk of the links from the site. If there's a header with a navigation bar, that lives right here.

* _parents_: Any element that accepts flow content.
* _content_: [Flow Content](1), [Sectioning Content](5), and palpable content.
* _display_: Any which way, no restrictions.

* Attributes: ONLY includes global Attributes.

## `<header>`

Labels the active view! This is the very top of the site, possibly contains a `<h#>` tag and a `<nav>` tag.

* _parents_: Any element that accepts flow content, but with a few restrictions. Not a `<footer>`, `<address>`, or other `<header>` element.
* _content_: [Flow Content](1), but with no `<header>` or `<footer>` descendant.
* _display_: No real restrictions. Will want this on the top of the page, sticky it to that, perhaps.

* Attributes: ONLY includes global Attributes.

## `<footer>`

Represents an ending content for it's nearest sectioning content or sectioning root.

* _parents_: Any element that accepts flow content, but with a few restrictions. Not a `<header>`, `<address>`, or other `<footer>` element.
* _content_: [Flow Content](1), but with no `<header>` or `<footer>` descendant.
* _display_: No real restrictions. Will want this on the bottom of the page or relevant content.

* Attributes: ONLY includes global Attributes.



###### Footnotes

[1. Flow Content](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Content_categories#Flow_content)  
[2. html](https://developer.mozilla.org/en-US/docs/Web/HTML)  
[3. Div](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/div)  
[4. Body](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/body)  
[5. Sectioning Content](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Content_categories#Sectioning_content)  
[6. Global Attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes)  
