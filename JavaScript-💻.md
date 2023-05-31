## ES5 vs ES6

| Based on | ES5 | ES6 |
| --- | --- | --- | 
| **Release** | 2009 | 2015 | 
| **Data types** | string, number, boolean, null, and undefined | string, number, boolean, null, undefined and symbol |
| **Variables** | var | let and const |
| **Performance** | nice | better | 
| **Support** | wide range of communities | wide but lesser than ES5 | 
| **Arrow Functions** | both function and return keywords | don't require the function keyword to define the function | 

### Why ES6?
I wanted to understand why it is more useful to use ES6 and I decided to ask ChatGPT this question. Although I didn't fully understand some of its answers, I realized that ES6 has a lot more features and is easier to use. Below you can find ChatGPT's answers.

ES6 (ECMAScript 2015) offers several advantages over ES5:

* Improved Syntax: ES6 introduces concise and readable syntax features.
* Enhanced Variable Handling: ES6 provides better control over variable scope.
* Built-in Modules: ES6 has a built-in module system for better code organization.
* Arrow Functions: ES6 offers a more concise syntax for writing functions.
* Class Syntax: ES6 introduces a class syntax for object-oriented programming.
* Promises and Async/Await: ES6 simplifies asynchronous programming.
* Improved Iteration: ES6 provides better iteration capabilities.

Choosing ES6 improves code readability, modularity, and developer productivity

### How I use ES6?
#### Arrow functions
Arrow functions are mostly look like this. But there is of course different ways, for example I used arrow function in my routings.

`const functionName = (parameter1, parameter2) => {
  // function body
};`

<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/routings.png" width="700">

#### Template literals
In my routings I used dynamic data for each handlebars document. 

<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/template-literals.png" width="700">

#### Variables
I used only `const` to declare, create or import.

<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/const.png" width="700">

in a function

<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/const-in-a-function.png" width="700">



## Scope 
Scope refers to the visibility and accessibility of objects, variables and functions in a particular part of the code. There are 2 types of scope in JavaScript:

1. Global Scope: Variables declared in the global scope are accessible throughout the entire codebase.
2. Local Scope: Variables declared inside a function and local variables inside a function are given more priority than global variables.


## Hoisting
Hoisting means that variable and function declarations are moved to the top of their containing scope. This allows you to use them before they are actually written in your code. It's like JavaScript automatically lifts these declarations to the top. Assignments or initializations are not being hoisted, only the declarations.


## Coding principles
I will consider here some of the rules that I used. If you want to learn more about my coding principles, you can check my [Coding Standarts](https://github.com/Sensinki/Blok-tech/wiki/Coding-Standarts-%F0%9F%95%B9%EF%B8%8F) document
* Using comments properly
* Semantic HTML
* Structured CSS
* Staying consistent
* Meaningful names as file names and as variable/property names
* Using root


## Enhance with CSS
### Typography
I am using Montserrat as my main typography but I also have a back-up font named Annie Use Your Telescope. 

`font-family: 'Annie Use Your Telescope', cursive;`

`font-family: 'Montserrat', sans-serif;`

I am also using Sigmar for my h1, h2 and h3 but I also have the same back-up font named Annie Use Your Telescope.

`font-family: 'Annie Use Your Telescope', cursive;`

`font-family: 'Sigmar', cursive;`

### Colors and backgrounds
I used :roots for colors. That made my work more consistent and it makes more readable code. You can check my [Coding Standarts](https://github.com/Sensinki/Blok-tech/wiki/Coding-Standarts-%F0%9F%95%B9%EF%B8%8F) document

### Responsive design
I made a responsive app/website, users can use it on any technological device. I used some ways to make it responsive.
* I used @media with min-width.
* I used for width and height viewport height(vh) and viewport width(vw)

## Fallback when JavaScript is not being used
`<noscript>` is a saver for this problem. If JavaScript is not working properly, it shows the user a message.

    `{{!-- The fallback error message if JavaScript is disabled --}}`

    `<noscript>`

        `<p>Your browser has JavaScript disabled. Please enable JavaScript to view the content.</p>`

    `</noscript>`


## Client-side JavaScript
I am not sure if this is a good example of client-side JavaScript but I used a library named [Axios](https://axios-http.com/docs/intro). Axios is a promise-based HTTP client library for making AJAX requests in JavaScript.

## Sources 
* https://www.javatpoint.com/es5-vs-es6#:~:text=Difference%20between%20ES5%20and%20ES6&text=ES5%20supports%20primitive%20data%20types,symbol'%20for%20supporting%20unique%20values.
* https://openai.com/blog/chatgpt

