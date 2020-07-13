To override the CSS (styling), you can add css files to the /public/css/themes/ directory. Any .css-file added here will be added as a `<link>` to the bottom of the `<body>`-element.

Sample CSS for modifying colors. Add the contents of this code block to a text file named `mytheme.css`. Add this file to /public/css/themes/ and on reload (a force reload might be necessary) your new colours will show up. Please make sure proper contrast is maintained. To check contrast between color values, use a tool such as the [WebAIM contrast checker](https://webaim.org/resources/contrastchecker/).

```
/* Text */
body,
table th a,
table th a:visited,
tbody tr,
#sidebar a {
	color: #333; /*$text-color*/
}

/* Main highlight color */
a,
#content .highlight a:hover,
.link a.menu:visited,
.link a.menu:hover {
	color: red; /*$primary-color*/
}

a:visited {
	color: darkblue; /*$visited-color*/
}

a:active {
	color: lightblue; /*$active-color*/
}

/* Main highlight color */
nav.main,
thead tr,
#content .sortable > *:hover input[type=submit] { 
	background: red; /*$primary-color*/
}

#sidebar a:hover, #sidebar a:focus,
li.previous a, li.previous a:visited,
#bottom .next a, button, input[type=submit] {
	color: red; /*$primary-color*/
}

aside, blockquote, 
#content blockquote, #content .sources,
#content .sortable > .node:hover,
.node.discussion form .discussionstatus { 
	background: #eeeeee; /*$light-background-color;*/
	border-color: blue; /*secondary-color; */
}

a.hasaside::after,
a.hasaside.active {
	color: blue; /*secondary-color;*/
}

button:hover, 
input[type=submit]:hover,
button.delete:hover,
input[type=submit].delete:hover {
	background: #424242; /*$button-hover-color*/
}

button:active, 
input[type=submit]:active,
button.subtle:active,
input[type=submit].subtle:active {
	background: #494949;
}

button.subtle, input[type=submit].subtle  {
	color: #333; /*$text-color*/
}

button.delete,
input[type=submit].delete {
	color: red; /*$primary-color;*/
}

form div.feedback.incorrect, div.incorrect,
form div.feedback.correct, div.correct {
	color: #333; /*$text-color;*/
}

nav.quiz ol,
.long nav.quiz,
.isediting div.layout,
.link a.menu {
	border-color: red; /*primary-color*/
}

tbody tr {
	background: #eeeeee; /*$light-background-color;*/
}

.bar,
.message.mine,
.turbolinks-progress-bar {
	background: blue; /*$secondary-color */
}

.bar div.filled {
	background: red; /*$primary-color*/
}

```