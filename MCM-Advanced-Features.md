People interested in advanced features shouldn't need guides. Just look at the [API Reference](MCM-API-Reference) and put 2+2 together!

(Translation: This guide will be added later.)

Topics to cover:
* Pages
* Option flags
* Grouped updating (may not be necessary anymore after next skse update because UI functions should execute instantly)
* Keymap conflict management
* Script versioning
* Loading/unloading custom content
* Localization

## Pages

If your config menu contains a lot of options, you might want to consider diving them into several categories. Or, even if all options would fit into a single page, it might still be a good idea to separate general from advanced settings.

For this purpose config menus can have multiple pages. Setting them up is straightforward:

#### Setting the page names
Define your page names by setting the `Pages` property of your config menu. You can either do that in the Creation Kit property editor, just like you set `ModName`, or you can do it in the `OnInit` of your script. An example for the scripted variant:
```
event OnInit()
	parent.OnInit()
	Pages = new string[2]
	Pages[0] = "Page 1"
	Pages[1] = "Page 2"
endEvent
```
Now, whenever your config menu is active, the list of pages will be shown below the mod name.

#### Setting up the page contents
In general, setting up options for multiple pages works exactly the same as using a single page; you add them in `OnPageReset`. The only difference is that you check the `page` parameter when deciding which options to add:
```
event OnPageReset(string page)
	if (page == "Page 1")
		; Add page 1 options
	elseIf (page == "Page 2")
		; Add page 2 options
	endIf
endEvent
```
By default, after selecting your mod from the main list, no page is active and the `page` parameter is is `""`. Since we didn't handle this case in our example, the option list will be blank until the user has chosen a page. On way to fill that void is adding a custom logo of your mod . For further details on this topic, see Loading custom content.

#### Pages and other events
Since each option ID is unique, for all the other events it won't matter which option a page is on. However, if you have a lot of options, you may want to spread your code over several functions instead of doing it all in the event handler itself.

In this scenario, it's helpful being able to check the current page even outside of `OnPageReset`; you do that by accessing the `CurrentPage` property:
```
event OnOptionSelect(int option)
	if (CurrentPage == "Page 1")
		HandlePage1OptionSelect(option)
	elseIf (CurrentPage == "Page 2)
		HandlePage2OptionSelect(option)
	endIf
endIf
```
Be aware that this makes moving around options between several pages, or renaming pages, slightly more tedious, since you have to change more than just `OnPageReset`.