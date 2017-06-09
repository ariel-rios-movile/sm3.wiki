## Header by category

The custom header by category can be configured uploading an image to the media
library and change its title to the slug value of the category to use. 

Warning: The header will only be displayed if the category has posts in it,
because the implementation uses the content to get this data.

## Facebook comments

The plugin being used is [Facebook Comments][1]. The Facebook AppId used is
820154911484873. The comment section was pasted into templates directly, using
the following nippet:

```php
<?php echo do_shortcode('[fbcomments]'); ?>
```

It also can be pasted into post/page content using the following shortcode:

```
[fbcomments url="http://peadig.com/wordpress-plugins/facebook-comments/" width="375" count="off" num="3" countmsg="wonderful comments!"]
```

[1]: https://wordpress.org/plugins/facebook-comments-plugin/
