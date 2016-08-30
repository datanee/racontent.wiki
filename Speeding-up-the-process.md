To speeding up the whole process of adding recommendation system to your website.
Right after [providing us website's content](https://github.com/datanee/racontent/blob/master/README.md#2-provide-us-your-websites-content). You can put our tracking scripts (it doesn't show recommendation, just for tracking users). It helps us build recommendation engine much faster.

## Tracking scripts

Location of the tracking script
```
http://cdn.racontent.com/js/racontent.log.js
```
To add the tracking script to your site, simply add the following line into the header of your html page
```html
<script src="http://cdn.racontent.com/js/racontent.log.js"></script>
```
For example
```html
<!DOCTYPE html>
<html>
	<head>
		<title>Your website title</title>
		
	<!-- begin insert our tracking script here -->
		<script src="http://cdn.racontent.com/js/racontent.log.js"></script>
	<!-- end insert tracking script -->

	</head>

	<body>
		<h1>Your website body content</h1>
	</body>
</html>
```

Later, this script will be replaced by [recommendation script we provide you](https://github.com/datanee/racontent/blob/master/README.md#3-insert-our-script-to-your-website) after deploying recommendation engine.

At the beginning, let's put it in your website, where you want to show recommendation to users. (it's ok to put it in full site, too)
