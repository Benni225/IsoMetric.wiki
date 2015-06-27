# Many work in the background
27.06.2015

It became very silent since a couple of days. But, what should I say? There is many work in the background. Some parts of IsoMetric are completely rewritten, because I included some new features. At first there is a new resource management. In the future all resources are handled by a single class. That means sound- and image-files. I finished this class today. 

The next point is, that every image, every drawn tile and so on become a single object. So you get the power to handle every single tile (object), that is drawn. The engine automatically only handles objects, which are visible on the screen, so you get the best performance. You will get the possibility to write your own drawing code in addition to the drawing library. The new types of objects are:
* Object
* TileObject
* TileMap (which includes TileObjects controlled automatically by a map or manually by yourself)
* Sprite
* AnimatedSprite
* Billboard

Here is a short example that shows the new resource management:

    var app = new IsoMetric({
        width: 640,
        height: 480,
        fullscreen: true
    });
    var ressources = app.ressources;
    var layer = app.layers;
    ressources.add("sprite", "../images/sprite.png", IsoRessource.IMAGE);

    ressources.load().then(function () {
        layer.add("firstLayer", 1);
        layer.get("firstLayer").addObject("sprite", ressources.get("sprite"))
    });

I want to publish the new version of IsoMetric as fast as possible. But, please be patient. 