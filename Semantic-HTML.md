# Semantic HTML

It's important to ensure that the HTML used in Adapt is semantically correct to ensure the content is accessible to as many users as possible. 

Indeed, [W3](https://www.w3.org/TR/WCAG20-TECHS/H49.html) state that "Using semantic markup to mark emphasized or special text also provides structure to the document. User agents can then make the structure perceivable to the user, for example using a different visual presentation for different types of structures or by using a different voice or pitch in an auditory presentation."

## Common mistakes

To help with the often murky subject, a brief explanation of some common HTML element mistakes has been detailed below:

### [strong](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/strong) vs [b](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/b) 

Often used interchangeably, there is a small but clear difference between the two semantically. A `<strong>` element is used "...for content that is of greater importance..." whilst the `<b>` element is used "...to draw attention to text without indicating that it's more important." 

Put simply, use the `<strong>` element when content is required to convey importance, seriousness, or urgency whilst a `<b>` element should be used to highlight text without adding importance. 

However, a `<b>` element should not be used for decoration, instead bolding text visually should be done through CSS. 

### [em](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/em) vs [i](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/i) 

In a similar vein to the `<strong>` element, the `<em>` element is designed to add further context to the text. The `<em>` element "... is for words that have a stressed emphasis compared to surrounding text, which is often limited to a word or words of a sentence and affects the meaning of the sentence itself." 

In comparison, the `<i>` element is "...for text that is set off from the normal prose for readability reasons." Examples include the representation of "...a foreign word, fictional character thoughts, or when the text refers to the definition of a word instead of representing its semantic meaning."

The `<i>` element should also not be used for decoration, instead italicising text visually should be done through CSS.

## Quotation

There are a number of HTML elements available to support semantically correct quotation but it's important to choose the right elements for the content provided.

### [blockquote](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/blockquote)

The `<blockquote>` is likely to be one of the most common HTML quote elements to be used and "...indicates that the enclosed text is an extended quotation". It should be used when quoting longer pieces of text and supports the use of other HTML elements within such as `<p>`, `<h1>`, and `<ul>`.

```
<blockquote>
  <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nam viverra ipsum in ex cursus consectetur nec vitae sapien. </p>
  <p>Nam congue, nisi quis interdum laoreet, tortor lacus tincidunt purus, ac commodo dolor felis hendrerit lectus.</p>
</blockquote>
```

<img width="909" alt="Screenshot 2022-11-29 at 17 23 22" src="https://user-images.githubusercontent.com/11569678/204599431-620ad966-f011-44aa-98f1-96ddee9f3e3d.png">

### [q](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/q)

The `<q>` element provides wrapping quote marks to the text within and is "...intended for short [inline] quotations that don't require paragraph breaks...". 

```
<p>Nulla in vulputate sapien. Mauris lobortis <q>malesuada neque ac</q> gravida. Mauris vitae tempor eros, id bibendum mauris.</p>
```

<img width="913" alt="Screenshot 2022-11-29 at 17 23 41" src="https://user-images.githubusercontent.com/11569678/204599698-4e3fe0f5-8955-4151-bd11-9d994a62ed32.png">

### [cite](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/cite)

The `<cite>` element is used in conjunction with the `<blockquote>` and `<q>` to "...describe a reference to a cited creative work, and must include the title of that work." It should not be used to contain quoted text but rather to attribute the quote to the piece of work. 

It should be noted that there is disagreement between W3 and WHATWG as to whether the `<cite>` element may include the authors name. For avoidance of doubt, the Vanilla theme is set up to support quotation using the `<figure>` element and `<figcaption>` for attribution.

```
<p>Donec vestibulum, mauris blandit molestie ullamcorper, tortor turpis suscipit sem, euismod rhoncus <cite>lorem ipsum</cite>.</p>
```

### [figure](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure) and [figcaption](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figcaption)

The `<figure>` element is not exclusively used for quotes, instead it "...represents self-contained content...". This is to say that everything within should be considered a singular piece of content. 

The `<figcaption>` element provides "A caption [that] can be associated with the `<figure>` element..." . It is for use exclusively within the `<figure>` element and must be either the first or last element within its parent. 

These two elements can be combined to create a semantically correct, browser styled, self-contained quote with either an author and / or a creative work attribution. 

```
<figure>
  <blockquote>
    <p>Donec vel justo finibus, dignissim lorem a, rhoncus metus. Suspendisse vel metus aliquet, pellentesque erat in.</p>
    <p>Suspendisse sagittis, ligula eu consequat condimentum, nulla risus convallis felis, et lobortis orci lorem eu nunc.</p>
  </blockquote>
  <figcaption><cite>Lorem ipsum</cite> by dolor sit amet</figcaption>
</figure>
```

#### figure custom class

To apply the pre-built Vanilla quote styling, add the custom class `figure-quote` to the `<figure>` element.

```
<figure class='figure-quote'>
  ...
</figure>
```
