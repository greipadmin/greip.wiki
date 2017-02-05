# Introduction
![](https://github.com/greipadmin/greip/raw/master/wiki/Picture.png)

This widget simply shows a Picture. Supported picture formats: PNG, BMP, JPEG, GIF (including animated GIFs), ICO and TIFF.

# Constructors
* **Picture(_Composite parent_)** or **Picture(_Composite parent, Point imageSize_)**
 * _**parent**_ the parent Composite
 * _**imageSize**_ the scaled size of the image. Use SWT.DEFAULT for the original image height/width.

# Methods
* **loadImage(_String_)** or **loadImage(_InputStream_)** loads images from file.
* **setImage(_Image_)** sets the image.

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