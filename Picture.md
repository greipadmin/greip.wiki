# Introduction
![](https://github.com/greipadmin/greip/raw/master/wiki/Picture.png)

This widget simply shows a Picture. Supported picture formats: PNG, BMP, JPEG, GIF (including animated GIFs), ICO and TIFF.

# Constructors
* **Picture(_Composite parent, int style_)**
 * _**parent**_ a widget which will be the parent of the new Picture widget.
 * _**style**_ the style of widget to construct.

# Methods
* **loadImage(_String_)** loads an image from the file with the specified name.
* **loadImage(_InputStream_)** loads an image from the specified input stream.
* **setImage(_Image_)** sets the image.
* **scaleTo(Point)** scale the image to specified size. Default is _Point(SWT.DEFAULT, SWT.DEFAULT)_, that means the original image size. _Point(100, SWT.DEFAULT)_ means scale to width 100px and calculate the new height.

The size of the widget is the scaled size of the image. Is no image loaded, the size is Point(0, 0).

# Example
```Java
final Picture picture = new Picture(shell, SWT.BORDER);

final FileDialog dialog = new FileDialog(shell);
dialog.setFilterExtensions(new String[] { "*.bmp;*.gif;*.jpg;*.png" });
final String filename = dialog.open();

if (filename != null) {
	picture.loadImage(filename);
}
```