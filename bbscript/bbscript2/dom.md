---
layout: default
title: DOM Manipulation
parent: BBScript 2
grand_parent: BBScript
permalink: /bbscript/bbscript2/dom
---
# DOM Manipulation
{: .no_toc }

<details markdown=block>
  <summary>
    Table of contents
  </summary>
  {: .text-delta }
- TOC
{:toc}
</details>

---

These are functions that allow for DOM manipulation. Many who are familiar with Javascript or the JQuery library will recognize these functions.

All of these have an optional `target` parameter. This is the selector for determining the target of the action. If the parameter is not provided, it will use the element that triggered the script action. If there is no such element, then the function will not do anything.

If a target is provided, it must resolve to a string, and will be treated as the class name selector of the intended target. It will target all elements with the given class name.

As an example, the following script will add the class `.foo` to all elements with the class `.bar`
```bbscript
(addClass "foo" "bar")
```

---

## `addClass`
Adds a class to the target.
```bbscript
(addClass className target)
```

className
: The name of the class to be added to the target. Must be a string or resolve to a string.

target <detail>optional</detail>
: If provided, will add defined class name to all elements matching the provided class selector. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `removeClass`
Removes a class from the target.
```bbscript
(removeClass className target)
```

className
: The name of the class to be removed from the target. Must be a string or resolve to a string.

target <detail>optional</detail>
: If provided, will remove defined class name from all elements matching the provided class selector. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `fadeIn`
Fades in the target over an optional amount of time in milliseconds
```bbscript
(fadeIn duration target)
```

duration <detail>optional</detail>
: The duration of the fade in animation in miliseconds (1/1000 seconds). Must resolve to a number
: *Default* - If not provided, will default to `1000` (1 second)

target <detail>optional</detail>
: If provided, perform the animation on elements matching the class name. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `fadeOut`
Fades out the target over an optional amount of time in milliseconds
```bbscript
(fadeOut duration target)
```

duration <detail>optional</detail>
: The duration of the fade out animation in miliseconds (1/1000 seconds). Must resolve to a number
: *Default* - If not provided, will default to `1000` (1 second)

target <detail>optional</detail>
: If provided, perform the animation on elements matching the class name. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `fadeToggle`
Fades out or fades in the target over an optional amount of time in milliseconds. Toggle is based on the current state of the element.
```bbscript
(fadeToggle duration target)
```

duration <detail>optional</detail>
: The duration of the fade out/in animation in miliseconds (1/1000 seconds). Must resolve to a number
: *Default* - If not provided, will default to `1000` (1 second)

target <detail>optional</detail>
: If provided, perform the animation on elements matching the class name. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `hide`
Hide the target from view.
```bbscript
(hide target)
```

target <detail>optional</detail>
: If provided, perform the animation on elements matching the class name. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `show`
Shows the target.
```bbscript
(show target)
```

target <detail>optional</detail>
: If provided, perform the animation on elements matching the class name. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `slideDown`
Display the target with a sliding motion.
```bbscript
(slideDown duration target)
```

duration <detail>optional</detail>
: The duration of the slide down animation in miliseconds (1/1000 seconds). Must resolve to a number
: *Default* - If not provided, will default to `1000` (1 second)

target <detail>optional</detail>
: If provided, perform the animation on elements matching the class name. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `slideUp`
Hides the target with a sliding motion.
```bbscript
(slideUp duration target)
```

duration <detail>optional</detail>
: The duration of the slide up animation in miliseconds (1/1000 seconds). Must resolve to a number
: *Default* - If not provided, will default to `1000` (1 second)

target <detail>optional</detail>
: If provided, perform the animation on elements matching the class name. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `slideToggle`
Hides/Shows the target with a sliding motion.
```bbscript
(slideToggle duration target)
```

duration <detail>optional</detail>
: The duration of the slide up/down animation in miliseconds (1/1000 seconds). Must resolve to a number
: *Default* - If not provided, will default to `1000` (1 second)

target <detail>optional</detail>
: If provided, perform the animation on elements matching the class name. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `getText`
Get the plain text content of the target.
```bbscript
(getText target)
```

target <detail>optional</detail>
: If provided, will get the text content of the all elements matching the selector in a combined string. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `setText`
Sets the plain text content of the target to the provided text.
```bbscript
(setText text target)
```

text
: The plain text string to replace the content in the target. Must be a string or resolve to a string.

target <detail>optional</detail>
: If provided, will set the text content of the all elements matching the selector. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `getVal`
Get the value of the target.
```bbscript
(getVal target)
```

target <detail>optional</detail>
: If provided, will get the value of the first element matching the selector. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `setVal`
Sets the plain text content of the target to the provided text.
```bbscript
(setVal value target)
```

value
: The value to set the target to. Must be a string or resolve to a string.

target <detail>optional</detail>
: If provided, will set the value of the all elements matching the selector. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.


---

## `addDiv`
Appends a div inside the target and adds the supplied class names to it.
```bbscript
(addDiv className target)
```

className
: A single string or array of strings containing the name of the class to be supplied to the new div.
: Can be empty.

target <detail>optional</detail>
: If provided, will append a div with the given class names to all elements matching the selector. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.

---

## `removeDiv`
Removes elements inside the target that match the supplied class names.
```bbscript
(removeDiv className target)
```

className
: A single string or array of strings containing the name of the class matching the element to be removed.

target <detail>optional</detail>
: If provided, will remove the element with the given class names from all elements matching the selector. Must be a string or resolve to a string.
: *Default* - If not provided, will target the element that triggered the script action.