The Axis Companion line of cameras seems to follow the standard [VAPIX API library](https://www.axis.com/vapix-library/), however they have client limiting filters in place that disallow them from being used in standard Axis systems.


```conf
/etc/monolith/rtsp.conf
...

[RTSP Auth]
HeaderFilter = (?i)(^User-Agent: +(?-i)Axis Companion)|(?i)(^Axis-Orig-Sw: +(?-i)true$)
QueryFilter = (^|&)Axis-Orig-Sw=true(&|$)

...
```

```conf
/etc/apache2/conf.d/vhosts/all/00_acl.conf

#
# Forbids access to every web client that does not have
# Axis-Orig-Sw set to true OR User-Agent set to AXIS Camera Companion.*
#

...

RewriteCond %{HTTP:Axis-Orig-Sw} "true" [OR]
RewriteCond %{QUERY_STRING} "Axis-Orig-Sw=true" [OR]
RewriteCond %{HTTP_USER_AGENT} "^Axis Companion" [NC]

...
```

Therefore these restrictions can easily be overcame by simply using the header `User-Agent: Axis Companion` or by adding `Axis-Orig-Sw=true` to the query string.

The default creds are `root:pass`

For example, accessing the cameras RTSP stream:
```
rtsp://<ip>/axis-media/media.amp?videocodec=h265&Axis-Orig-Sw=true
```

***

At this time the easiest way to modify the camera's config is directly through the API, since the cameras do not seem to have a local admin panel.

***

Firmware can be downloaded directly from:
https://www.axis.com/ftp/pub/axis/software/MPQT/

***

Tested cameras:

* [Dome mini LE](https://www.axis.com/products/axis-companion-dome-mini-le/support)
* [Bullet mini LE](https://www.axis.com/products/axis-companion-bullet-mini-le/support)
* [Eye Mini L](https://www.axis.com/products/axis-companion-eye-mini-l/support)

