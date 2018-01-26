A rectangular UI Object that represents a text edit box with the following states:
*  Basic: Text editing in the foreground.

Responsive: 
*  Text editing area width will scale to match the width of its parent container, with padding.
*  Text editing area height will scale with line count.
*  Text editing area horizontal position will be left-aligned according to its parent container.
*  Text editing area vertical position will be top-aligned according to its parent container, and down according to how many [text boxes](https://github.com/ContextualUserInterface/contextual-user-interface/wiki/Contextual-Text-Box) exist before it in the parent container.
*  Edit box will turn into [text box](https://github.com/ContextualUserInterface/contextual-user-interface/wiki/Contextual-Text-Box) if the user clicks anywhere outside the edit box or another edit box appears.
*  Pressing enter will turn edit box into [text box](https://github.com/ContextualUserInterface/contextual-user-interface/wiki/Contextual-Text-Box).