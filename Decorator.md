# Decorators
Decorators are graphical components to visualize data or images. You can also use all decorators for your own widgets.
## IDecorator
IDecorator is the interface that is used by controls to paint decorators.
### Methods
* ```void doPaint(GC gc, int x, int y)```, paints the decorator to the specified GC.
* ```Point getSize()```, returns the size of the decorator

## AbstractDecorator
AbstractDecorator is the base implementation of the ```IDecorator``` interface. All decorator implementations are subclasses of this abstract class.
### Constructors
* ```AbstractDecorator(Control parent)```
  * ```parent``` the parent control to paint the decorator
### Methods
* ```void dispose()```, is called when the parent control is disposed
* ```Display getDisplay()```, returns the display of the parent control
* ```Control getParent()```, returns the parent control
* ```void redraw()```, force decorator paintig by redrawing the parent control

## ImageDecorator
Displays an images.

## PercentageDecorator
Displays an percentage value as animated graphic.

## CountDecorator
Displays an absolute value as animated graphic.