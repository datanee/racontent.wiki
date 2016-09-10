# Menu
* [Otoxemay.vn](https://github.com/datanee/racontent/wiki/Racontent-widgets-otoxemay.vn#widgets-for-otoxemayvn)
* [The generic widgets](https://github.com/datanee/racontent/wiki/Racontent-widgets-otoxemay.vn#the-generic-widgets)
   + [The top widget](https://github.com/datanee/racontent/wiki/Racontent-widgets-otoxemay.vn#the-top-widget)
   + [(Optional) The bottom widget](https://github.com/datanee/racontent/wiki/Racontent-widgets-otoxemay.vn#the-bottom-widget)
   + [(Optional) Customize generic widget](https://github.com/datanee/racontent/wiki/Racontent-widgets-otoxemay.vn#customize-generic-widget) 

# Note

If we had asked you to add [tracking script](https://github.com/datanee/racontent/wiki/Speeding-up-the-process#tracking-scripts) (see [speeding up the process](https://github.com/datanee/racontent/wiki/Speeding-up-the-process) of recommendation engine). Please remove it after using these widgets.

If we had not, ignore this note. ;)

# Widgets for Otoxemay.vn

We also provide a special embedded version for our first customer: Otoxemay.vn. To use this script just embed the given code into the header of your content pages


This version will automatically embed the Racontent ribbon into our predefined position
```html
<head>

<!-- begin embedded script here -->
    <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.otoxemay.css">
    <script src="http://cdn.racontent.com/js/racontent.otoxemay.js"></script>
<!-- end embeded script here -->

</head>
```

This version will automatically embed the Racontent ribbon into your predefined position
```html
<body>
   <!-- begin embedded script here -->
   <div id="racontent_recs">
                <script src="http://cdn.racontent.com/js/div/racontent.otoxemay.js"></script>
                <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.otoxemay.css">
   </div>
   <!-- end embeded script here -->
</body>
```

And the result will be

![racontent_otoxemay](https://raw.githubusercontent.com/datanee/racontent/master/imgs/racontent_otoxemay.png)

Here's a demo: [http://cdn.racontent.com/demo/otoxemay/www.otoxemay.vn/cong-nghe/yamaha-su-dung-tri-tue-nhan-tao-de-cai-thien-an-toan-giao-thong.1.html](http://cdn.racontent.com/demo/otoxemay/www.otoxemay.vn/cong-nghe/yamaha-su-dung-tri-tue-nhan-tao-de-cai-thien-an-toan-giao-thong.1.html)

# The generic widgets

For our customers who do not have enough time to design their own widget with our API, we provide two generic widgets

## The top widget

Check [detail](https://github.com/datanee/racontent/wiki/Generic-top-widget)

## The bottom widget

Check [detail](https://github.com/datanee/racontent/wiki/Generic-bottom-widget)

# Customize your widget

If you're using generic widget and want to modify it, check [this](https://github.com/datanee/racontent/wiki/Customize-generic-widget).