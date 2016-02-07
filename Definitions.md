## `<html>`

the main enchilada, the whole `document`, that which wraps all the others... except for [`<!DOCTYPE>`](#doctype), for some reason.

* _parents_: none, it's the top
* _content_: _only_ [`<head>`](#head) and [`<body>`](#body)
* _display_: `block`, maybe? I mean, I can see it... RESEARCH!

### Attributes

* `class` -- a space-separated list of category names
* . . .

. . .

## `<div>`

A generic page division that should only be used if no other, more semantic choice is appropriate.

* _parents_: anything that accepts [Flow Content][1], which is apparently a lot of things.
* _content_: any [Flow Contant][1], palpable content (WTF?)
* _display_: `block`

. . .

## `<!DOCTYPE>`

 A browser sees this and it's like: woah. You're about to tell me what this whole file's Document Type is. It doesn't even need a closing tag, it is the closing tag. This is the sign on the information superhighway that lets the transport trucks of the future know what to expect.

* _parents_: This is the ultimate tag. This is the first thing that the browser sees. It is the parent.
* _content_: `<html>`
* _display_: This is the display.

## `<!-- -->`
  Comments go here! Everything between the dashes is completely ignored by the browser. It's from one developer to another. These are used to explain the next bit of code, talk about decisions made in writing the code, and let the next person through the system have an idea of where they are. Akin to leaving a trail of pebbles in the forest to find your way back out again.

  * _parents_: This is the Oliver Twist of tags. Sorry little guy.
  * _content_: Words...nothing that shows up on screen. Nothing that the user should see.
  * _display_: Not really relevant here - comments aren't displayed.


## `<html>`



## `<head>`

  This is like the intro to the HTML. It's something that the browser looks at to see if there is any meta-data involved in the website, such as a CSS or JS file.

  * _parents_: `<html>`
  * _content_: `<title>` (this is the tab name, which I think is cool), `<rel>`, which is the bit that links CSS and JS
  * _display_: Kinda not relevant, because the only thing that anyone sees is the tab name. Everything else is hidden from the user.

`<body>`

This is the jimmy-jams, and where the magic of the web happens. This is where all of the visible website lives.

* _parents_: `<html>`
* _content_: Holy moly, there's too much to list. It's every tag that's meant to be seen by the outside world.
* _display_: Also not really relevant, while this houses all of the elements that are displayed, there's not a whole lot that it displays.

###### Footnotes

[1](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Content_categories#Flow_content)
