# Getting started
1.

Create a new blank HTML document.

    <html>
        <head>
        </head>
        <body>
        </body>
    </html>
2.

Include the IsoMetric.

    <html>
        <head>
            <script src="isometric.js"></script>
        </head>
        <body>
        </body>
    </html>

3. 

Now, your are ready for using IsoMetric in your project. Lets see, how we can start a little project.

    <html>
        <head>
            <script src="isometric.js"></script>
        </head>
        <body>
            <script>
                window.onload = function(){
                    var app = new IsoMetric({  // <-- this creates  new instance of IsoMetric
                        width: 640,            // <-- this sets the dimension of the new canvas, which will
                        height: 480,           //     created by IsoMetric
                        fullscreen: true       // <-- Lets say the canvas has the dimension of the window
                    });    
                };
            </script>
        </body>
    </html>


