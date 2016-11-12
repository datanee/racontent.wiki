# While developing script

- open the html file
```
file://[Your location of Racontent project]/racontent_js/demo/otoxemay/www.otoxemay.vn/cong-nghe/yamaha-su-dung-tri-tue-nhan-tao-de-cai-thien-an-toan-giao-thong.1.html
```
- This HTML file use the js and css in
```
[Your location to Racontent project]/racontent_js/demo/js/racontent.otoxemay.js
[Your location to Racontent project]/racontent_js/demo/css/racontent.otoxemay.css
```

# testing script

- Install [Tampermonkey](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en) extension

- Create a new script with Tampermonkey, save and then close the script.
```Javascript
// ==UserScript==
// @name         otoxemay
// @namespace    datanee
// @version      0.1
// @description  try to take over the world with recommendation system!
// @author       nhatuan
// @match        http://www.otoxemay.vn/*
// ==/UserScript==

/*
Load js and css from external file
*/
function loadjscssfile(filename, filetype){
    var fileref = "";
    if (filetype=="js"){ //if filename is a external JavaScript file
        fileref=document.createElement('script');
        fileref.setAttribute("type","text/javascript");
        fileref.setAttribute("src", filename);
    }
    else if (filetype=="css"){ //if filename is an external CSS file
        fileref=document.createElement("link");
        fileref.setAttribute("rel", "stylesheet");
        fileref.setAttribute("type", "text/css");
        fileref.setAttribute("href", filename);
    }
    if (typeof fileref!="undefined")
        document.getElementsByTagName("head")[0].appendChild(fileref);
}

# load css file, need to specify the location of your css file here
loadjscssfile("http://cdn.racontent.com/css/racontent.otoxemay.css", "css");
# load js file, need to specify the location of your javascript file here
loadjscssfile("http://cdn.racontent.com/js/racontent.otoxemay.js", "js");
```

- That's it!

# Modifying the style

- check out the css file

# Modifying the js file

- check out the js file, I have commented on every function of the js file ...
