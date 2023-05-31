## What is Progressive enhancement?
![progressive enhancement](https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/progressive_enhancement.png)

Progressive enhancement improves the user's experience. You can do this by providing feedback or making a feature easier. When you turn off JavaScript on a site, the site should still work and the content should still be visible. Only the function becomes less easy, the website should still work. 

So Progressive Enhancement enables the user experience to be improved, you do this using client-side javascript. You can build components that enable the user experience to be improved.

## Why to use?
* provides a baseline of essential content
* provides a baseline of essential functionality
* good for user experience
* easy to maintain

## How to use?
You need 3 different layers to apply Progressive Enhancement to the concept. 
This layers are HTML, CSS and JavaScript file.

HTML is the most basic file that user can see, there is no styling or any other features. CSS is where all the styling is done and JavaScript is for more complicated functions or features.

## Examples of Progressive Enhancement 
### YouTube
![YouTube (youtube logo)](https://blog.ipleaders.in/wp-content/uploads/2020/12/YouTube-2.png)

Consider browsing the YouTube app without a network connection. Users receive nothing. There is a user-friendly 'No connection' notification but the application can still be used, especially if videos have been downloaded. As soon as the network is restored, the app displays 'Back online' and starts syncing the data. Although not perfect, the behavior is far superior to a web program that accomplishes nothing without a network connection.

### Web fonts
![web fonts (web fonts)](https://blogger.googleusercontent.com/img/a/AVvXsEg3MzeGbLON54zwr0YVn5R65VHeqz9sVDaVxMN2lugQgg79uDYnP7eISbDgwxnlNMBMM6kayR3svQqAgjbCHVdi8uZHjTJWNdpMSaitwLoNa7dhDPTr_UlrirCHP-bLxhU2oKaZIrnsWY5ILOnaBhjrA9CIkPM98yo2dLlkHOcR15VB3rg-LDY-mNrT=w640-h314)

Another example of progressive enhancement is web fonts. Custom fonts may not be supported by all browsers or may take a long time to load when used to style a website. The developer offers a fallback font if the custom font fails to load.


## How is it being implemented in my project?
To make sure my project follows progressive enhancement principles, I've added a feature using forms for the login and sign-up pages. Even if you turn off JavaScript, the forms still work fine. The only thing that won't work is external APIs, but I've included a message using <noscript> to let users know. If you disable CSS, the design might not look perfect, but the login feature and error validations still functions. Additionally, by using semantic HTML, the login feature benefits from improved structure and meaning. Semantic HTML elements enhance accessibility and understanding for users and search engines. 
This way, everyone can use the login feature no matter their browser settings. It's all about making it easy for everyone to access and use.

### Some images from login page
#### No JavaScript | No CSS
<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/login-noscript-nocss.png" width="700px">

#### No JavaScript | No CSS
<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/login-noscript-welcss.png" width="700px">


### Some images from profile page
#### No JavaScript | No CSS
<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/noscript-nocss.png" width="700px">

#### No JavaScript | With CSS
<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/noscript-welcss.png" width="700px">

#### With JavaScript | No CSS
<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/welscript-nocss.png" width="700px">

#### With JavaScript | With CSS
<img src="https://github.com/Sensinki/Blok-tech/blob/main/static/wiki-images/welscript-welcss.png" width="700px">


## Sources 
* https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement
* https://medium.com/eqs-tech-blog/progressive-enhancement-to-pwas-4315b821b2ad
* https://blog.logrocket.com/understanding-progressive-enhancement/#:~:text=Web%20fonts%20are%20another%20example,developer%20provides%20a%20fallback%20font.
