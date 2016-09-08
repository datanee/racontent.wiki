# Menu
* [The generic widgets](https://github.com/datanee/racontent/wiki/Racontent-widgets#the-generic-widgets)
   + [The top widget](https://github.com/datanee/racontent/wiki/Racontent-widgets#the-top-widget)
   + [The bottom widget](https://github.com/datanee/racontent/wiki/Racontent-widgets#the-bottom-widget)
* [Emdep.vn and Otoxemay.vn](https://github.com/datanee/racontent/wiki/Racontent-widgets#the-embedded-widgets-for-otoxemayvn-and-emdepvn)
   + [Emdep.vn](https://github.com/datanee/racontent/wiki/Racontent-widgets#emdepvn)
      - [Embedded version](https://github.com/datanee/racontent/wiki/Racontent-widgets#the-embedded-version)
      - [The ribbon version](https://github.com/datanee/racontent/wiki/Racontent-widgets#the-ribbon-version)
   + [Otoxemay.vn](https://github.com/datanee/racontent/wiki/Racontent-widgets#the-ribbon-version)

# The generic widgets

For our customers who do not have enough time to design their own widget with our API, we provide two generic widgets: the top widget and the bottom widget. Note that, both of them will appear if you scroll down the page and stay on top of the window.

In case your user does not want to see the widget, we also provide the hide and show button. When a user clicks on the button, the widget will be closed or opened automatically.

Normally, our API returns more than 10 recommended items per request. To show all of the recommended items, we used jcarousel to move around them.

The generic widget will have the following format (int html code), one can always change the css to suite your need and the style of your website. 
```html
<div id="datanee_recbox" style="visibility: visible;">
   <div id="datanee_header" style="text-align:right;">
      <table style="width: 100%;table-layout: fixed;">
      <tbody><tr>
         <td class="datanee_welcome">Dành riêng cho bạn từ your_website</td>
         <td class="datanee_minimize"><div class="datanee_down_button"></div></td>
         <td class="datanee_discover"><a href="https://racontent.com/" class="datanee_logo">Discovered by ©RaContent</a></td>
      </tr></tbody>
      </table>
   </div>
   <div class="datanee_slider" id="datanee_related">
      <ul class="datanee_list">
         <li class="datanee_item">
            <div>
               <a href="recommended_link" title="recommended_title" class="datanee_imgblock">
                  <img src="http://imgs.emdep.vn/Share/Image/2015/10/19/ava-11-133916481.jpg" width="60" height="60" class="datanee_imgblock">
               </a>
               <a href="recommended_link" title="recommended_title" class="datanee_title"> recommened_title </a>
            </div>
         </li>
         <li class="datanee_item">
            <div>
               <a href="recommended_link" title="recommended_title" class="datanee_imgblock">
                  <img src="http://imgs.emdep.vn/Share/Image/2015/10/19/ava-11-133916481.jpg" width="60" height="60" class="datanee_imgblock">
               </a>
               <a href="recommended_link" title="recommended_title" class="datanee_title"> recommened_title </a>
            </div>
         </li>
         <li class="datanee_item">
            <div>
               <a href="recommended_link" title="recommended_title" class="datanee_imgblock">
                  <img src="http://imgs.emdep.vn/Share/Image/2015/10/19/ava-11-133916481.jpg" width="60" height="60" class="datanee_imgblock">
               </a>
               <a href="recommended_link" title="recommended_title" class="datanee_title"> recommened_title </a>
            </div>
         </li>
         ...
      </ul>
      <a href="#" class="datanee-control-prev" data-jcarouselcontrol="true">‹</a>
      <a href="#" class="datanee-control-next" data-jcarouselcontrol="true">›</a>
   </div>
</div>
```

## The top widget
![racontent_top](https://raw.githubusercontent.com/datanee/racontent/master/imgs/racontent_top.png)

The top widget will appear at the top of the browser window as can be seen from the image above. To use this template, just embed the following lines into the header of your news content page.
```javascript
<link rel="stylesheet" type="text/css" href="css/racontent.top.css">
<script src="js/racontent.top.js"></script>
```

## The bottom widget
![racontent_bottom](https://raw.githubusercontent.com/datanee/racontent/master/imgs/racontent_bottom.png)

The bottom widget will appear at the bottom of the browser window as can be seen from the image above. To use this template, just embed the following lines into the header of your news content page.
```javascript
<link rel="stylesheet" type="text/css" href="css/racontent.bottom.css">
<script src="js/racontent.bottom.js"></script>
```

# The embedded widgets for Otoxemay.vn and Emdep.vn

We also provide two special embedded version for our first customers: Otoxemay.vn and Emdep.vn. To use this script just embed the given code into the header of your content pages

## Emdep.vn

We have two different version for emdep.vn.
### The embedded version
```javascript
<link rel="stylesheet" type="text/css" href="css/racontent.emdep.embedded.css">
<script src="js/racontent.emdep.embedded.js"></script>
```

And the result will be

![racontent_emdep](https://raw.githubusercontent.com/datanee/racontent/master/imgs/racontent_emdep.png)

### The ribbon version
```javascript
<link rel="stylesheet" type="text/css" href="css/racontent.emdep.css">
<script src="js/racontent.emdep.js"></script>
```

And the result will be

![racontent_emdep_2](https://raw.githubusercontent.com/datanee/racontent/master/imgs/racontent_emdep_2.png)


## Otoxemay.vn
```javascript
<link rel="stylesheet" type="text/css" href="css/racontent.otoxemay.css">
<script src="js/racontent.otoxemay.js"></script>
```

And the result will be

![racontent_otoxemay](https://raw.githubusercontent.com/datanee/racontent/master/imgs/racontent_otoxemay.png)