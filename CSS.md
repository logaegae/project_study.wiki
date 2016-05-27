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

# Clear

* Specifies on which sides of an element where floating elements are not allowed to float
```
ex> clear:left;
    clear:right;
    clear:both;
```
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
SELECTOR                EXAMPLE                         DESCRIPTION                                  
.class                  .intro	                        Selects all elements with class="intro"
#id                     #firstname                      Selects the element with id="firstname"         
*                       *                               Selects all elements	                        
element	                p                               Selects all <p> elements	                
element,element         div, p                          Selects all <div> elements and all <p> elements	
element element         div p                           Selects all <p> elements inside <div> elements	
element>element	        div > p	                        Selects all <p> elements where the parent is a <div> element	
element+element	        div + p	                        Selects all <p> elements that are placed immediately after <div> elements	
element1~element2       p ~ ul                          Selects every <ul> element that are preceded by a <p> element	
element:first-child     li:first-child                  Select first li
[attribute^=value]      a[href^="https"]                Selects every <a> element whose href attribute value begins with "https"
[attribute$=value]      a[href$=".pdf"]	                Selects every <a> element whose href attribute value ends with ".pdf"
[attribute*=value]      a[href*="111"]	                Selects every <a> element whose href attribute value contains the substring "111"
::after                 p::after{content:"text"}        Insert something after the content of each <p> element
::before                p::before{src(1.jpg)   }        Insert something before the content of each <p> element
```