** Table of contents **

* [Ideas and proposals](#ideas-and-proposals)
	* [Visual Python](#visual-python)
		* [Concept One: Automatic generation of GUIs](#concept-one-automatic-generation-of-guis)
		* [Concept Two: Two way communication between GUI elements and script text](#concept-two-two-way-communication-between-gui-elements-and-script-text)

**Note about the TOC:**
After any update of this page you can automatically generate the above TOC by installing the following [GreaseMonkey TOC script](moz-extension://3816cc33-7b20-4abe-b0c1-e5a2403894b4/src/content/install-dialog.html?%7B%22downloadUrl%22%3A%22http%3A//tomancaklab.github.io/gfm-add-toc.user.js%22%2C%22excludes%22%3A%5B%5D%2C%22grants%22%3A%5B%22none%22%5D%2C%22includes%22%3A%5B%22http%3A//github.com/*/wiki/*/_edit*%22%2C%22https%3A//github.com/*/wiki/*/_edit*%22%5D%2C%22matches%22%3A%5B%5D%2C%22name%22%3A%22Add%20a%20%5C%22TOC%5C%22%20button%20to%20GitHub%20wiki%20pages%22%2C%22namespace%22%3A%22tomancaklab%22%2C%22requireUrls%22%3A%5B%5D%2C%22resourceUrls%22%3A%7B%7D%2C%22runAt%22%3A%22end%22%7D).
Check midway down this [page](https://github.com/isaacs/github/issues/215) to see how to do this.

# Ideas and proposals

Add here proposals of projects / libraries that we could write together during pyclub.

## Visual Python
This project would allow a python coder to input code either through the standard text way or through graphical user interfaces generated automatically.

### Concept One: Automatic generation of GUIs
A user will be able to mark (through annotations and/or through selection in an IDE (Pycharm)) a piece of code and automatically generate a GUI element that targets that piece of code.
Example 1: A few lines of code could be selected and turned into a button. Whenever the button is pressed the lines are executed.
Example 2: A variable definition could be selected and turned into a slider or a text box. When the value of the slider or the text box is changed the variable's value will also change (maybe after the user presses an update button).

### Concept Two: Two way communication between GUI elements and script text
Any change in the text that connects to a GUI element will show up to the element. E.g. changing a variable's value in text will move the corresponding slider.
Any change to the GUI element will update the text of the connected script. E.g. a change in the slider's value will edit the script to show the new value of the corresponding variable.
