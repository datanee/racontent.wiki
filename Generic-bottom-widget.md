For our customers who do not have enough time to design their own widget with our API, we provide a generic widgets. Note that, it will appear if you scroll down the page and stay on top of the window.

In case your user does not want to see the widget, we also provide the hide and show button. When a user clicks on the button, the widget will be closed or opened automatically.

Normally, our API returns more than 10 recommended items per request. To show all of the recommended items, we used jcarousel to move around them.

![racontent_bottom](https://raw.githubusercontent.com/datanee/racontent/master/imgs/racontent_bottom.png)

The bottom widget will appear at the bottom of the browser window as can be seen from the image above. To use this template, just embed the following lines into the header of your news content page.

This version will automatically embed the RaContent ribbon into our predefined position
```html
<head>

<!-- begin embeded script here -->
    <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.bottom.css">
    <script src="http://cdn.racontent.com/js/racontent.bottom.js"></script>
<!-- end embeded script here -->

</head>
```

This version will automatically embed the RaContent ribbon into your predefined position
```html
<body>
   <!-- begin embedded script here -->
   <div id="racontent_recs">
                <script src="http://cdn.racontent.com/js/div/racontent.bottom.js"></script>
                <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.bottom.css">
   </div>
   <!-- end embeded script here -->
</body>
```


If you want to customize the widget, check [here](https://github.com/datanee/racontent/wiki/Customize-generic-widget).