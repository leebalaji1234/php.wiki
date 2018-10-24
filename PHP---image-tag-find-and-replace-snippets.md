### Find Script
`<?php
// Source: http://goo.gl/qyLFbg
$html = '<img border="0" src="/images/image.jpg" alt="Image" width="100" height="100" />';
preg_match( '@src="([^"]+)"@' , $html, $match );
print_r($match);
$src = array_pop($match);
// will return /images/image.jpg
echo $src;


$html = '
    <img border="0" src="/images/image1.jpg" alt="Image" width="100" height="100" />
    <img border="0" src="/images/image2.jpg" alt="Image" width="100" height="100" />
    <img border="0" src="/images/image3.jpg" alt="Image" width="100" height="100" />
    ';
preg_match_all( '@src="([^"]+)"@' , $html, $match );

$src = array_pop($match);
print_r($src);`

### Replace Script
`$str = 'src="http://www.bob.com/co/02/wp-content/uploads/2014/07/david_hasselhoff_at_the_dome_5.jpg"'; 

$str = preg_replace("/(src=\")(.*)(\/wp-content)/", "$1http://example.com$3", $str);
echo $str;exit;`
 `$str = 'src="http://www.bob.com/co/02/wp-content/uploads/2014/07/david_hasselhoff_at_the_dome_5.jpg"'; `

`preg_replace("/(src=\")(.*)(\/wp-content)/", "$1http://example.com$3", $str);`