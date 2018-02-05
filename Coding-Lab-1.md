# Setup
1. Download [VSCode](https://code.visualstudio.com/)

2. Download the [template code](https://github.com/namwkim/cs179-coding-lab/archive/master.zip)

3. Open the code folder using VSCode

4. Install the [Live Server plugin](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)
    * For Atom, install the [atom-live-server package](https://atom.io/packages/atom-live-server) 
    * Or, if Python installed, run `python -m SimpleHTTPServer 8000` on the code folder.

5. Click "Go Live" from the VSCode status bar:
![Go Live!](https://github.com/ritwickdey/vscode-live-server/raw/master/images/Screenshot/vscode-live-server-statusbar-3.jpg)

6. You will see the following page in your browser:
![](https://github.com/namwkim/cs179-coding-lab/wiki/img/initial_page.png)

# Template Code
The template code has the following structure:
```
/img
/css
  - main.css
  - nav.css
  - post.css
/js
  - main.js
  - utils.js
index.html
```
In this lab, you will only look at **`index.html`** and **`main.js`**. 

## `index.html`
In the HTML file, `main.js` file is included as a module (`type="module"`) as below:
```html
<script src="js/main.js" type="module"></script>
```
It means you can use the new `import` & `export` syntax in ES6 in the `main.js` file. This file serves as an entry point to other javascript files.

In addition, `main.js` will be loaded after all HTML elements are loaded. As a result, you no longer have to use [`window.onload`](https://developer.mozilla.org/en-US/docs/Web/API/GlobalEventHandlers/onload) in order to wait until the document is fully loaded. 

The `index.html` file also includes CSS files. For modularity, CSS files are separated into three different files. `nav.css` contains a stylesheet for the navigation bar at the top, `post.css` contains a stylesheet relevant to the post in the middle of the page, and `main.css` file contains all other styles.
``` html
<link rel="stylesheet" href="css/main.css">
<link rel="stylesheet" href="css/nav.css">
<link rel="stylesheet" href="css/post.css">
``` 

The only part relevant to this activity is the following code, which is currently empty but will be dynamically filled by using Javascript. We will get to this part soon.

```html
<main class="main">
  <div class="posts">   
  <!-- posts will be dynamically added using javascript -->
  </div>
</main>
```

## `main.js`
This javascript file contains all the code you need for this activity. The current code generates a static web page; that is, no interactions are supported. You need to fill in missing codes to make the web page (slightly) interactive such as liking a post or making comments. To be specific, I left comments where you need to work. Please look for `TODO #` in the file.


Let's briefly go over the code to get you started.

See the top line in the file. You can easily import functions in another file `utils.js` thanks to ES6. Without it, you need to include each script in the HTML file. If your app has a lot of scripts, you know what happens. For more info about the import syntax, see [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import).

```js
// import some utility functions
import { uniqueId, timespan } from './utils.js';
```

Next, you see the data that is used to create posts.
```js
// this is the underlying data of the web page
let posts = [
    {
        id: "post_jd4111h4",                     // post id
        userId: "nkim",                          // user id who created this post
        userImg: "/img/nkim.png",                // thumbnail image of the user
        img: "/img/post1.jpg",                   // post image
        likes: 0,                                // # of likes
        datetime: "2018-02-02T00:40:33.000Z",    // time posted
        comments: [                              // user comments for this post
            {
                userId: "nkim",                  // user id who commented
                text: "Let's Go Travel!"         // text of the comment
            }
        ]
    },
    {
        id: "post_jd5ikpep",
        userId: "nkim",
        userImg: "/img/nkim.png",
        img: "/img/post2.jpg",
        likes: 0,
        datetime: "2018-02-01T00:40:33.000Z",
        comments: []
    }
];
```

It is an [array](https://www.w3schools.com/js/js_arrays.asp) containing a list of posts, while each post in the array is an [object](https://www.w3schools.com/js/js_objects.asp) which has a dictionary structure with keys and properties. You also see an array of comments in each post. Technically, Array is also a subset of Object. 

### TODO 1
To familiarize yourself with JSON (JavaScript Object Notation), let's try adding a new post to the data. 

Hints:
* You can use any image (or the ones in the `/img` folder such as `posts.jpg`). 
* To generate a unique id, please use the `uniqueId` imported from `utils.js`. 
* For example, `uniqueId('post_')` will generate a unique id using a current timestamp with the prefix 'post_'. 
* To fill in the `datatime` property, you can use `new Date().toISOString()` which formats the current date to `YYYY-MM-DDTHH:mm:ss.sssZ`.
* You can add a new post by directly editing the data above or using a syntax like `posts[id] = {...}`.


### TODO 2
Similarly, add a new comment for the new post.

### TODO 3
Print the data using [`console.log`](https://developer.mozilla.org/en-US/docs/Web/API/Console/log). You can see the printed data using the Web Console. To open the Web Console using Chrome, 1) right-click on a web page, 2) click 'inspect' in the context menu, and 3) click 'Console' tab at the top tool bar as below:

![](https://github.com/namwkim/cs179-coding-lab/wiki/img/console.png)

### TODO 4-6
In order to dynamically render posts and comments as HTMLs, here are two functions that generate HTML texts for posts and comments using a [template string](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals) (ES6).

```js 
function renderComment(comment) {
    return `<div class="comment">
              <a class="id" href="/">${comment.userId}</a><span>${comment.text}</span>
            </div>`
}

function renderPost(post) {
    return `<div class="post">
                <header class="header">
                    <a class="photo" href="/">
                        <img src="${post.userImg}">
                    </a>
                    <a class="id" href="/">${post.userId}</a>
                </header>
                <div class="content">
                    <img class="image" src="${post.img}"/>
                </div>
                <div class="footer">
                    <div class="action">   
                        <a class="icon ${post.likes > 0 ? 'heart' : 'like'}" href="/">Like</a>  
                        <a class="icon comment" href="/">Comment</a>  
                        <a class="icon save" href="/">Save</a>  
                    </div>
                    <div class="likes">      
                        ${post.likes} likes
                    </div>
                    <div class="comments">
                        ${post.comments.map(c => renderComment(c)).join('')}  
                    </div>
                    <time class="time">          
                        ${timespan(post.datetime).toUpperCase()} AGO
                    </time>
                    <div class="add-comment">
                        <input type="text" placeholder="Add a comment…"></input>
                    </div>
                </div>
            </div>`
}
```

Take a careful look the code, especially the `renderPost` function, and think about how a post and its comments will be rendered on the web page. 

1. Explain in your words how comments will be rendered based on this code `comments.map(c=>renderComment(c)).join('')`.
     - Hint: refer to [map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) and [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) functions in Array.

2. Also, briefly explain what happens when `post.likes` is greater than zero
     - Hint: [multiple classes](https://css-tricks.com/multiple-class-id-selectors/)


Lastly, what is generated from the `renderPost` is a pure string, not a DOM element. How can we handle user interactions? We can add event listeners only to the DOM instance, not the string. Thus, we will add event listeners later on not in this function. 

When user actions happen on a specific post, we should be able to know which post it is. Fortunately, [data-attribute](https://www.w3schools.com/tags/att_global_data.asp) in HTML allows us to embed custom data into HTML and retrieve it later using Javascript.

3. Let's add a data-attribute called `data-post-id` in the root div (i.e., class="post") and set the value as the id of each post.

### TODO 7 - 10
