# Introduction

The Separator widget is composed of a line and optionally an text and an image.

# Constructors
* **Separator(_Composite parent, int style_)** or
* **Separator(_Composite parent, int style_, LineStyle lineStyle)**
 * _**parent**_, the parent Composite
 * _**style**_, the style flags SWT.VERTICAL or SWT.HORIZONTAL. The default is SWT.HORIZONTAL.
 * _**lineStyle**_, the style of the line. Default is _LineStyle.ShadowIn_.

# Methods
* **setImage(_Image_)**
* **setText(_String_)**
* Colors and font
 * **setBackground(_Color_)** sets the background color.
 * **setForeground(_Color_)** sets the text color.
 * **setLineColor(_Color_)** sets the line color. This color is used for all line styles excluding _ShowIn_ and _ShadowOut_. Default is the defined foreground color.
 * **setFont(_Font_)** sets the text font.
* Margins and spacing
 * **setIndent(_int_)** defines the distance between the left border and the image in pixels.
 * **setSpacing(_int_)** defines the space beween image and text in pixels.
 * **setMarginWidth(_int_)** and **setMarginHeight(_int_)** sets the widgets margins.

