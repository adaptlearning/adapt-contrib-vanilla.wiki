# Semantic HTML

It's important to ensure that the HTML used in Adapt is semantically correct to ensure the content is accessible to as many users as possible. 

Indeed, [w3](https://www.w3.org/TR/WCAG20-TECHS/H49.html) state that "Using semantic markup to mark emphasized or special text also provides structure to the document. User agents can then make the structure perceivable to the user, for example using a different visual presentation for different types of structures or by using a different voice or pitch in an auditory presentation."

To help with often murky subject, we have provided a brief description of some common HTML elements and explained when to use them below:

## `<strong>` vs `<b>`

Often used interchangeably, there is a small but clear difference between the two semantically. A `<strong>` element is used "...for content that is of greater importance..." whilst the `<b>` element is used "...to draw attention to text without indicating that it's more important." 

Put simply, use the `<strong>` element when content is required to convey importance, seriousness, or urgency whilst a `<b>` element should be used to highlight text without adding importance. 

However, a `<b>` element should not be used for decoration, instead bolding text visually should be done through CSS. 

[strong](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong)<br> 
[b](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/b) 

## `<em>` vs `<i>`

In a similar vein to the `<strong>` element, the `<em>` element is designed to add further context to the text. The `<em>` element "... is for words that have a stressed emphasis compared to surrounding text, which is often limited to a word or words of a sentence and affects the meaning of the sentence itself." 

In comparison, the `<i>` element is "...for text that is set off from the normal prose for readability reasons." Examples include the representation of "...a foreign word, fictional character thoughts, or when the text refers to the definition of a word instead of representing its semantic meaning."

The `<i>` element should also not be used for decoration, instead italicising text visually should be done through CSS.

[em](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em)<br> 
[i](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i) 
