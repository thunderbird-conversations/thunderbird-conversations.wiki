Here's a sample `userChrome.css` file that will give your conversation a more native look on Windows. Consider using the Stylish addon, it really does make things much easier, and you don't need the extra `@-moz-document`.

```
@-moz-document url(chrome://conversations/content/stub.xhtml)
{

/* changes background color of the message body*/

body
{
background-color: #FFF !important;
}

/*removes background image of the buttons in the header and changes the background color*/

button
{
background-image: none !important;
background-color: #FFF !important;
}

/*eliminates the box shadow*/

#conversationHeaderWrapper
{
-moz-box-shadow: none !important;
}

/*changes attributes of the conversation header*/

#conversationHeader
{
padding: 4px 10px !important;
background-image:none !important;
border-bottom: 1px solid threedshadow !important;
border-top: 1px solid threedhighlight !important;
background-color: #BAD0EF !important;
min-height: 33px !important;
max-height: 33px !important;
}

/*changes text from bold to normal, changes font size, and centers text top to bottom*/

.subject
{
font-weight: normal !important;
padding-top: 0px !important;
padding-bottom: 12px !important;
margin-top: 0px !important;
margin-bottom: 12px !important;
font-size: 14px !important;
}

/*changes border around  the message and eliminates the shadow*/

.message


.message
{
border: 1px solid #BAD0EF !important;
-moz-box-shadow: none !important;
}

} 
```