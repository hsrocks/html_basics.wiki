**HyperText MarkUp Language** 

> Its the structure and content of page .

Html allows to hyperlink i.e linking the documents together that can be directly accessed by clicking , hovering over it and tapping.

**The general rule for HTML**


`<tag>Some Text</tag>`

The content in HTML is put between the opening closing tags

Eg.

` <h1>Hello</h1>`

The hello is a text that is placed between the header text telling the browser its a heading 

> Note : Whenever you got stuck do visit [MDN](https://developer.mozilla.org/en-US/docs/Learn/HTML/Introduction_to_HTML)

***

# BoilerPlate

Every HTML has some code in common which is a BoilerPlate .BoilerPlate is the underlying structure that every HTML needs to have.

```
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <title>Basics of HTML</title>
  </head>
  <body>
  </body>
</html>

```

**DOCTYPE** : Tells the browser which **version of HTML we are using** . In the above case we are telling that our HTML content uses HTML5 . In case my browser does not support HTML5 , it will let the browser enter in Standard mode and browser will interpret the supported feature of long established html in an HTML5 way while _ignoring the new features_.

**HTML** : Root element .All element will be inside the HTML element. HTML element is __followed by one HEAD and then BODY__ .

**HEAD** : Provides the metadata information about our HTML like title, links or definition to scripts and style-sheets.
**charset** : Tells character set we are using .**UTF-8** is recommended as it simplifies character handling in documents using different scripts.

_Note_ : The charset uses 8 bit .This was done to tighten security and prevents some type of attacks

-Title-: Title tag content is displayed on the title bar of the browser and it also help the search engines for displaying the content .Eg.

[[images/Title.png]]

These highlight part all comes from title element .

_UTF_ : UTF is Unicode Transformation Format which is standard and is used in HTML, XML, Java, JavaScript, E-mail, ASP, PHP, etc. UTF-8 can represent any character in the Unicode standard. UTF-8 is backwards compatible with ASCII. UTF-8 is the preferred encoding for e-mail and web pages

**Unicode vs UTF**

|Unicode|UTF|
|-------|---|
|Unicode is a character set.|UTF is encoding|
|Unicode is a list of characters having unique decimal numbers.For example : A = 65, B = 66, C = 67 etc|UTF translates them to binary form to store in computer. Eg "hello" is stored as: 01101000 01100101 01101100 01101100  01101111|

**BODY** : Represents the content of the HTML documents. There can be only one body element  in HTML document.


***


# Comments

```
<!-- Some Comment -->
```

Comments are added to increase readability .  It does not do anything else.

***

# Block Level Elements

These elements begins on new line . Example p, h1 , h2, h3, div ,form , hr, table . It can contain other block level and inline element

***

# Inline Elements

These elements do not begin on new line . It can contain data and other inline element . Eg img,button,input,label etc.

Look at basics.html for reference : https://github.com/hsrocks/html_basics/tree/master/html_basics

***

> Note : In HTML5 every tag is semantic i.e what their structure will be .So in earlier HTML to do bold we use use `<b>` but now we call it `<strong>`

# List

Their are two types of list:
1. Ordered List
2. Unordered List

## Ordered List

```
<ol>
<li>First</li>
<li>Second</li>
</ol>
```

> Ordered list and un-ordered list does not mean anything on its own . They require the list items i.e `<li>` element

## Unordered List

```
<ul>
<li>First</li>
<li>Second</li>
</ul>
```

## Nested List 

We can create list inside list

```
  <ol>
      <li>First</li>
      <li>Second
        <ul>
          <li>Nested Second-Element</li>
        </ul>
      </li>
    </ol>
```

> Look at the example **list.html** on : https://github.com/hsrocks/html_basics/tree/master/html_basics

***

# Div(HTML Document Division Tag) And Span Tag

* They are used to grouping elements together for styling purpose.
* div is a block level generic container whereas span is a inline container .Thats the key difference between two

> Look at the example **div-span.html** on : https://github.com/hsrocks/html_basics/tree/master/html_basics

***

# Attribute

Attributes are the way by which we can _add additional information to our html elements_ . They take the key-value pair i.e the property and its corresponding value.With the help of attributes we can modify the behaviour of elements to meet my demand Eg.

> `<p class="paragraph">Something</p>`

> `<a href="www.google.com">Google</a>`

> `<img src="hd.png" alt="No image found">`

In the above example ; the attributes are class , href, src and alt.

***

# img tag

This is a empty tag that is it has no text content or closing tag .It requires one minimum attribute called src which contains path to our image

> `<img src="https://www.what-dog.net/Images/faces2/scroll0013.jpg">`

# `<a>` Tag

We make link to other file , web-pages , email-address ,other url's with the help of `<a>` tag

> `<a href="http://www.google.com">Google!!!</a>`

Here If I dont give **http://** then it wont work because since I am using File system protocol but google uses HTTP so if I dont explicitly mention it then it will try to search www.google.com on local file system

> file:///E:/html/html_basics/www.google.com

Which is wrong so we have to tell explicitly that google is using HTTP/HTTPs protocol

> For example of anchor tag and image tag go to **basic-tags.html** on https://github.com/hsrocks/html_basics/tree/master/html_basics

