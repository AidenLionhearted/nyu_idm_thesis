---
title: "Week 12 Process"
date: 2026-11-22T08:26:12-05:00
draft: false
description: ""
tags: []
categories: []

toc:
  enabled: true
  ordered: false
  startLevel: 1
  endLevel: 3
---

# 11/22/2026

## Content Warnings

I decided to make the content warnings more specific around the themes the game contains.

I also edited the title screen to say that the game includes themes of grief and loss.  Those topics are broad enough that I don't believe they are spoilers.  I also wrote that the content warnings page will contain spoilers.  I'm not sure if this is the best way to implement it.  But I think it's a good idea.


Title Screen
```
Hello Player,

You are about to experience the story of Gwen and their friend Avery.

This game explores themes of grief and loss.  
If you would like more detailed content warnings, click the link below.  
They do contain spoilers.

You will be able to start the game from here and from the content warnings page.

[[View Content Warnings->content-warnings]] 
[[Play->intro-1]]
```

Content Warnings Page
```
This game has themes of:
* Death
* Depression
* Disenfranchised grief
* Grief from loss of ability
* Pet loss

Disenfranchised grief is when others do not see the person's grief as legitimate or worthy of feeling.

[[Play->intro-1]]
```
# 11/25/2026

## Dedication Page

### First Pass

I thought that making a dedication page would take 15 minutes tops.  But of course I didn't take into account the time I needed to make it look good.

I started by making the dedication it's own passage.  But Twine doesn't support automatically going to another passage with a delay.  The macro `go-to` is immediate.  The only other option would be to apply transitions to links, but that's not what I wanted to do.

So the dedication page is in the same passage as the "And I breathe" passage.  I discovered the `after` macro that performs the code it's attached to after a specified amount of time.  I also used `replace` to replace the "And I breathe" hook with the dedication hook.

```
{
	(align:"=><=") + (transition:"fade") + (transition-time: 3s)|breathe>[And I breathe.]

    (after: 5s)[
    	(align:"=><=") +  (transition:"fade") + (transition-time: 5s) + (replace: ?breathe)  \
        [<img 	src="gwen.jpg" alt="Picture of my dog, Gwen" width="378" height="504">
		<br>
		In Memory of Gwen<br>
		July 25, 2010 - June 27, 2025]
	]
}
```

I edited the story's CSS.  I created a new tag for passages called "Borderless".  This is so tagged passages won't have a border.  I wanted this because even though the dedication is replacing the "And I breathe" text, the border was still accommodating for the size of the dedication.

### Second Pass

I really didn't like that the `replace` macro made a sudden switch from the "And I breathe" text to the dedication.  So I looked online for another idea and saw that you can use `go-to` for this.  You use the `after` macro as the delay instead of `transition-delay`.  Then you can tag the `go-to` like you would a link.  I used `transition-depart` for the text to fade out. Then, in the dedication passage, I used a regular `transition-time` to slowly have the dedication fade in.

It's cool because using transitions for both passages has one fade out while the other fades in.  I can change this with `transition-time` but for now, I like how it looks.

Ending Passage

```
{
	(align:"=><=") + (transition:"fade") + (transition-time: 3s)[And I breathe.]
    (after: 5s)[
    	(transition-depart:"fade") + (transition-time: 5s)(go-to: "dedication")
    ]
}
```

Dedication Passage

```
{
	(align:"=><=") +  (transition:"fade") + (transition-time: 3s)\
    [<img src="gwen.jpg" alt="Picture of my dog, Gwen"><br>
	In Memory of Gwen<br>
	July 25, 2010 - June 27, 2025]
}
```
### CSS Tweaks

I noticed that when I ran the game that the size of the image caused the pages to have vertical scrolling.  And it just looked weird when one passage is entirely on the page and doesn't show a scroll bar to the dedication fading in and adding the scroll bar.  So initially I thought, let me just resize the image.  But what if someone is on a different screen size?  So I Googled and found that you can use CSS for this.  You can use `max-height` and `width` to make sure the image scales properly.

So I added a new CSS element `tw-passage img` so it only applied to images.  But it still wasn't quite right because even with the image scaled, the text underneath was creating the scrolling.  I played around with the passage CSS itself and discovered `vw/vh` which is used to base the scaling on the browser's view size.  But nothing really looked great.  I might play with it again later but for now, I need a break.

CSS Code

```
tw-passage img {
  max-width: 75%;
  max-height: auto
}
```
