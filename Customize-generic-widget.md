# Customize your widget

This version will automatically embed the RaContent ribbon into our predefined position
```html
<head>

<!-- begin embeded script here -->
    <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.generic.css">
    <script src="http://cdn.racontent.com/js/racontent.generic.js"></script>
<!-- end embeded script here -->

</head>
```

This version will automatically embed the RaContent ribbon into your predefined position
```html
<body>
   <!-- begin embedded script here -->
   <div id="racontent_recs">
                <script src="http://cdn.racontent.com/js/div/racontent.generic.js"></script>
                <link rel="stylesheet" type="text/css" href="http://cdn.racontent.com/css/racontent.generic.css">
   </div>
   <!-- end embeded script here -->
</body>
```

For generic widgets (top, bottom). We support the same css for them.

If you are using it, you can modify the css to show as you want.

The generic widget will have the following format (in html code), one can always change the css to suite your need or the style of your website. 
```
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