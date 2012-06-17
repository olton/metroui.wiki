## Basic concepts

<div class="metro">
    <div class="metr-sections">
         <div class="metro-section">
             <div class="tile"></div>
             ... // more tiles
             <div class="tile"></div>
         </div>
         ... // more sections
    </div>
</div>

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
<div class="tile">...</div> - default 150x150 tile object
<div class="tile tile-double">...</div> - 150*2x150 tile object
<div class="tile tile-double-vertical">...</div> - 150x150*2 tile object
<div class="tile tile-double tile-double-vertical">...</div> - 150*2x150*2 tile object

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

<div class="tile">
    <div class="tile-icon-large">
        <img />
    </div>
</div>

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