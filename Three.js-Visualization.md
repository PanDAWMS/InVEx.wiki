### /core/static/js/VAP/main.js

The main class of visualization is Scene. 
Constrictor() contains all main settings for the scene:
* lights
* camera position
* grid
* axis
* quality parameters
* renderer
* control panel

### /core/static/js/VAP/datavisualization.js
Child class of the Scene. 
Represents scene settings and data sample parameters for current visualization. 
This class includes data sample (real and normalized), data sample statistics (real and normalized).

