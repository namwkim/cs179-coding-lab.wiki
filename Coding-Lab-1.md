## Setup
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

## Template Code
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

