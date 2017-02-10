# Introduction
The Separator widget is composed of a line and optionally an text and an image.
![](https://github.com/greipadmin/greip/raw/master/wiki/Separator.png)

# Constructors
* **Separator(_Composite parent, int style_)** or
* **Separator(_Composite parent, int style_, _LineStyle lineStyle_)**
 * _**parent**_, the parent Composite
 * _**style**_, the style flags SWT.VERTICAL or SWT.HORIZONTAL. The default is SWT.HORIZONTAL.
 * _**lineStyle**_, the style of the line. Default is _LineStyle.ShadowIn_.

# Methods
* **setText(_String_)** set the text to show.
* **setImage(_Image_)** set the optional image.
* **setOrientation(_int_)** defines the orientation of the widget (SWT.HORIZONTAL or SWT.VERTICAL).

### Colors and font
 * **setBackground(_Color_)** sets the background color.
 * **setForeground(_Color_)** sets the text color.
 * **setLineColor(_Color_)** sets the line color. This color is used for all line styles excluding _ShadowIn_ and _ShadowOut_. Default is the defined foreground color.
 * **setFont(_Font_)** sets the text font.

### Margins and spacing
 * **setIndent(_int_)** defines the distance between the left border and the image in pixels.
 * **setSpacing(_int_)** defines the space beween image and text in pixels.
 * **setMarginWidth(_int_)** and **setMarginHeight(_int_)** sets the widgets margins.

### Line style
 * **setLineStyle(_LineStyle_)** defines the style of the line.
 * **setLineCap(_int_)**, **setLineWidth(_int_)** and **setLineDashs(_int[]_)** sets the SWT line properties in equivalence to the GC methods. 