# Menu
* [Emdep.vn](https://github.com/datanee/racontent/wiki/Racontent-widgets-emdep.vn#widgets-for-emdepvn)
   + [Embedded version](https://github.com/datanee/racontent/wiki/Racontent-widgets-emdep.vn#the-embedded-version)
   + [The ribbon version](https://github.com/datanee/racontent/wiki/Racontent-widgets-emdep.vn#the-ribbon-version)
* [(Bonus) The generic widgets](https://github.com/datanee/racontent/wiki/Racontent-widgets-emdep.vn#the-generic-widgets)
   + [The top widget](https://github.com/datanee/racontent/wiki/Racontent-widgets-emdep.vn#the-top-widget)
   + [The bottom widget](https://github.com/datanee/racontent/wiki/Racontent-widgets-emdep.vn#the-bottom-widget)
   + [Customize your widget](https://github.com/datanee/racontent/wiki/Racontent-widgets-emdep.vn#customize-your-widget)

# Note

If we had asked you to add [tracking script](https://github.com/datanee/racontent/wiki/Speeding-up-the-process#tracking-scripts) (see [speeding up the process](https://github.com/datanee/racontent/wiki/Speeding-up-the-process) of recommendation engine). Please remove it after using these widgets.

If we had not, ignore this note. ;)

# Widgets for Emdep.vn

We provide 2 widgets, you can use **one**, or **both**.

### The embedded version


This version will automatically embed the RaContent ribbon into our predefined position
```html
<head>

<!-- begin embedded script here -->
    <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.emdep.embedded.css">
    <script src="http://cdn.racontent.com/js/racontent.emdep.embedded.js"></script>
<!-- end embeded script here -->

</head>
```

This version will automatically embed the RaContent ribbon into your predefined position
```html
<body>
   <!-- begin embedded script here -->
   <div id="racontent_recs">
                <script src="http://cdn.racontent.com/js/div/racontent.emdep.embedded.js"></script>
                <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.emdep.embedded.css">
   </div>
   <!-- end embeded script here -->
</body>
```

And the result will be

![racontent_emdep](https://raw.githubusercontent.com/datanee/racontent/master/imgs/racontent_emdep.png)

Demo is here: [http://cdn.racontent.com/demo/emdep/emdep.vn/lam-me/5-cau-noi-khien-tre-ngung-nhong-nheo-ngay-lap-tuc-20160823082208224.1.htm](http://cdn.racontent.com/demo/emdep/emdep.vn/lam-me/5-cau-noi-khien-tre-ngung-nhong-nheo-ngay-lap-tuc-20160823082208224.1.htm)


### The ribbon version


This version will automatically embed the RaContent ribbon into our predefined position
```html
<head>

<!-- begin embeded script here -->
    <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.emdep.css">
    <script src="http://cdn.racontent.com/js/racontent.emdep.js"></script>
<!-- end embeded script here -->

</head>
```

This version will automatically embed the RaContent ribbon into your predefined position
```html
<body>
   <!-- begin embedded script here -->
   <div id="racontent_recs">
                <script src="http://cdn.racontent.com/js/div/racontent.emdep.js"></script>
                <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.emdep.css">
   </div>
   <!-- end embeded script here -->
</body>
```


And the result will be

![racontent_emdep_2](https://raw.githubusercontent.com/datanee/racontent/master/imgs/racontent_emdep_2.png)

Demo is here: [http://cdn.racontent.com/demo/emdep/emdep.vn/lam-me/5-cau-noi-khien-tre-ngung-nhong-nheo-ngay-lap-tuc-20160823082208224.2.htm](http://cdn.racontent.com/demo/emdep/emdep.vn/lam-me/5-cau-noi-khien-tre-ngung-nhong-nheo-ngay-lap-tuc-20160823082208224.2.htm)


# The generic widgets

For our customers who do not have enough time to design their own widget with our API, we provide two generic widgets

## The top widget

Check [detail](https://github.com/datanee/racontent/wiki/Generic-top-widget)

## The bottom widget

Check [detail](https://github.com/datanee/racontent/wiki/Generic-bottom-widget)

# Customize your widget

If you're using generic widget and want to modify it, check [this](https://github.com/datanee/racontent/wiki/Customize-generic-widget).