# CSS?

* CSS stands for Cascading Style Sheets

* Styling can be added to HTML elements in 3 ways:
```
1. Inline CSS   - using a style attribute in HTML elements

    ex> <div style="border:1px red solid; width:100px; htight:100px;"> text </div>

2. Internal CSS - using a `<style>` element in the HTML `<head>` section 

    ex> <head>
        .green {background-color:green;}
        </head>
        <body>
        <p class="green"> text </p>
        </body>

3. External CSS - using one or more external CSS files

    ex> <link rel="stylesheet" href="external.css">
        rel="불러올 언어"
```

* [[External.css Example]]

# Box

  * [[Border]]:   defines visible element border line
    
       ex> border: 1px solid black;

  * [[Padding]]:  defines space inside the border


  * [[Margin]]:   defines space outside the border


  * [[Width & Height]]


# Background

* The CSS background properties are used to define the background effects for elements:
```
* background-color
* background-image
* background-repeat
* background-attachment
* background-position
```
* [[Background Example]]

# Float

* The float property specifies whether or not an element should float

* [[Float Example]]
```
cf) <clear> specifies on which sides of an element floating elements are not allowed to float
    ex> clear : left;
```

# Fonts
```
  * Color
    ex> color: blue;

  * Font-size
    ex> font-family: verdana;  

  * Font-family
    ex> font-size: 300%;
```

# Id & Class Attribute

*    Use id to address a single element. Use class to address groups of elements
```
ex> <p id="p01">I am different</p> 
    <p class="error">I am different</p> 
```

# Overflow

# Selector

```
.class	.intro	Selects all elements with class="intro"	1
#id	#firstname	Selects the element with id="firstname"	1
*	*	Selects all elements	2
element	p	Selects all <p> elements	1
element,element	div, p	Selects all <div> elements and all <p> elements	1
element element	div p	Selects all <p> elements inside <div> elements	1
element>element	div > p	Selects all <p> elements where the parent is a <div> element	2
element+element	div + p	Selects all <p> elements that are placed immediately after <div> elements	2
element1~element2	p ~ ul	Selects every <ul> element that are preceded by a <p> element	3
[attribute]	[target]	Selects all elements with a target attribute	2
[attribute=value]	[target=_blank]	Selects all elements with target="_blank"	2
[attribute~=value]	[title~=flower]	Selects all elements with a title attribute containing the word "flower"	2
```