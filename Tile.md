# Introduction
![](https://github.com/greipadmin/greip/raw/master/wiki/Tile.png)

# Constructor
* ```Tile(Composite parent, int style)```
 * ```parent``` the parent Composite
 * ```style``` reserved for future use, only SWT.NONE allowed

# Methods
* **Decorator methods**
 * ```IDecorator getDecorator()```
 * ```void setDecorator(final IDecorator decorator)```
 * ```int getDecoratorAlignment()```
 * ```void setDecoratorAlignment(final int alignment)```
 * ```Cursor getDecoratorCursor()```
 * ```void setDecoratorCursor(final Cursor cursor)```
 * ```int getDecoratorSpacing()```
 * ```void setDecoratorSpacing(final int decoratorSpacing)```
* **Text section methods**
 * ```void addSection(final String text, final int alignment)```
 * ```void addSection(final String text, final int alignment, final Font font, final Color foreground, final boolean wrap)```
 * ```void removeSection(final int index)```
 * ```void removeAllSections()```
 * ```int getAlignment(final int index)```
 * ```void setAlignment(final int index, final int alignment)```
 * ```Font getFont(final int index)```
 * ```void setFont(final int index, final Font font)```
 * ```Color getForeground(final int index)```
 * ```void setForeground(final int index, final Color foreground)```
 * ```boolean isWrap(final int index)```
 * ```void setWrap(final int index, final boolean wrap)```
 * ```String getText(final int index)```
 * ```void setText(final int index, final String text)```
 * ```int getTextSpacing()```
 * ```void setTextSpacing(final int textSpacing)```
 * ```void addSelectionListener(final SelectionListener listener)```
 * ```void removeSelectionListener(final SelectionListener listener)```
* **Other methods**
 * ```Color getBorderColor()```
 * ```void setBorderColor(final Color borderColor)```
 * ```int getBorderWidth()```
 * ```void setBorderWidth(final int borderWith)```
 * ```int getEdgesRadius()```
 * ```void setEdgeRadius(final int edgeRadius)```
 * ```boolean isHighlight()```
 * ```void setHighlight(final boolean highlight)```
 * ```Point getMargins()```
 * ```void setMargins(final int marginWidth, final int marginHeight)```
