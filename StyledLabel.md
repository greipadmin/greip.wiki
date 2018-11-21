# Introduction
![](https://github.com/greipadmin/greip/raw/master/wiki/StyledLabel.png)

The StyledLabel widget represents a user interface object that displays a formatted text and/or an image.

# Constructor
* ```StyledLabel(Composite parent, int style)```
 * ```parent``` the parent Composite
 * ```style``` the style flags. You can use all style flags defined by SWT Label widget.

# Methods
All methods are identical to SWT Label widget.

# Text formatting
The text can contains some pseudo-HTML tags for formatting:

* ```<br/>``` for adding a line break
* ```<i>...</i>``` to render text in italic
* ```<u>...</u>``` to render text in underline
* ```<b>...</b>``` to render text in bold
* ```<s>...</s>``` to render strikeout text
* ```<sub>...</sub>``` to render subscript text
* ```<sup>...</sup>``` to render superscript text
* ```<style fg="{color}" bg="{color}" size="{size}">...</style>``` to define text foreground and background color as HTML color code (e.g. ```#FFAABB```) and font size in pixels. All attributes are optional.
* ```<link id="{id}" url="{url}">...</link>``` to define a link. The attributes id and url are accessible from selection listeners.

# Example
```java
public static void main(final String[] args) {
	final Display display = new Display();
	final Shell shell = new Shell(display);

	shell.setLayout(new GridLayout());
	shell.setText("Greip - StyledLabel Demo");

	final StyledLabel label = new StyledLabel(shell, SWT.CENTER | SWT.SHADOW_ETCHED_IN | SWT.BORDER);
	label.setLayoutData(new GridData(280, SWT.DEFAULT));
	label.setText("Hello <b>world</b>!\n<link id=\"1\">more...</link>");
	label.setImage(display.getSystemImage(SWT.ICON_INFORMATION));

	label.addListener(SWT.Selection, e -> {
		final MessageBox msgBox = new MessageBox(shell);
		final Link link = (Link) e.data;

		msgBox.setMessage("Link id: \"" + link.getId() + "\"");
		msgBox.open();
	});

	shell.pack();
	shell.open();

	while (!shell.isDisposed()) {
		if (!display.readAndDispatch()) {
			display.sleep();
		}
	}
	display.dispose();
}
```