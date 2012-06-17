## Basic concepts

&lt;div class=&quot;metro&quot;&gt;
    &lt;div class=&quot;metr-sections&quot;&gt;
         &lt;div class=&quot;metro-section&quot;&gt;
             &lt;div class=&quot;tile&quot;&gt;&lt;/div&gt;
             ... // more tiles
             &lt;div class=&quot;tile&quot;&gt;&lt;/div&gt;
         &lt;/div&gt;
         ... // more sections
    &lt;/div&gt;
&lt;/div&gt;

## Tiles sizes

To specify the size of the tiles, the following classes:

.tile (default: 150px)
.tile-double (.tile * 2 on horizontal)
.tile-double-vertical (.tile * 2 on vertical)
.tile-triple (.tile * 3 on horizontal)
.tile-triple-vertical (.tile * 3 on vertical)
.tile-quadro (.tile * 4 on horizontal)
.tile-quadro-vertical (.tile * 4 on vertical)

dimensions of width and height can be combined

## Examples
&lt;div class=&quot;tile&quot;&gt;...&lt;/div&gt; - default 150x150 tile object
&lt;div class=&quot;tile tile-double&quot;&gt;...&lt;/div&gt; - 150*2x150 tile object
&lt;div class=&quot;tile tile-double-vertical&quot;&gt;...&lt;/div&gt; - 150x150*2 tile object
&lt;div class=&quot;tile tile-double tile-double-vertical&quot;&gt;...&lt;/div&gt; - 150*2x150*2 tile object

** predefined background colors **
.bg-color-blue
.bg-color-blueDark
.bg-color-green
.bg-color-greenDark
.bg-color-red
.bg-color-yellow
.bg-color-orange
.bg-color-pink
.bg-color-purple
.bg-color-darken

***

## Internal helpers

**.tile-icon-large **

define internal centered image with size 96x96 px

** example **

&lt;div class=&quot;tile&quot;&gt;
    &lt;div class=&quot;tile-icon-large&quot;&gt;
        &lt;img /&gt;
    &lt;/div&gt;
&lt;/div&gt;

**.tile-icon-cover**
**.tile-icon**
**.tile-label**
**.tile-caption**
**.tile-header**
**.tile-counter**
**.tile-text**
**.tile-image**

## Multi content tile

**.tile-content-main**
**.tile-content-sub**

**.tile-icon-cover**