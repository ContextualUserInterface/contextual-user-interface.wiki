A rectangular UI Object consisting of 9 rectangular containers with the following states:
***
![](https://github.com/ContextualUserInterface/contextual-user-interface/blob/master/images/wire-frames/contextual-frame/b.png)
### Balanced 
* The 9 rectangular containers consist of three rows that are each one-third of the object height and three columns that are each one-third of the object width.
***
![](https://github.com/ContextualUserInterface/contextual-user-interface/blob/master/images/wire-frames/contextual-frame/c.png)
### Outline
* Height of the top and bottom rows is set to 16 pixels. 
* Width of the left and right columns is set to 16 pixels. 
* Container E (the center container) consumes the remaining available space.
***
![](https://github.com/ContextualUserInterface/contextual-user-interface/blob/master/images/wire-frames/contextual-frame/n.png)
### North
* Height of the top row is set to one third of the object height. 
* Width of containers A, B, and C are set to one third of the object width. 
* Height of the bottom row is set to 16 pixels. 
* Width of containers D, F, G, and I is set to 16 pixels. 
* Containers E and H consume the remaining available width.
* Container E consumes the remaining available height.
***
![](https://github.com/ContextualUserInterface/contextual-user-interface/blob/master/images/wire-frames/contextual-frame/s.png)
### South
* Height of the bottom row is set to one third of the object height. 
* Width of containers G, H, and I are set to one third of the object width. 
* Height of the top row is set to 16 pixels. 
* Width of containers A, C, D, and F is set to 16 pixels. 
* Containers B and E consume the remaining available width.
* Container E consumes the remaining available height.
***
![](https://github.com/ContextualUserInterface/contextual-user-interface/blob/master/images/wire-frames/contextual-frame/e.png)
### East
* Width of the right column is set to one third of the object width. 
* Height of containers C, F, and I are set to one third of the object height. 
* Width of the left column is set to 16 pixels. 
* Height of containers A, B, G, and H is set to 16 pixels. 
* Height of containers D and E consume the remaining available height.
* Width of containers B, E, and H consume the remaining available width.
***
![](https://github.com/ContextualUserInterface/contextual-user-interface/blob/master/images/wire-frames/contextual-frame/w.png)
### West
* Width of the left column is set to one third of the object width. 
* Height of containers A, D, and G are set to one third of the object height. 
* Width of the right column is set to 16 pixels. 
* Height of containers B, C, H, and I is set to 16 pixels. 
* Height of containers E and F consume the remaining available height.
* Width of containers B, E, and H consume the remaining available width.
***
Responsive: 
* Will scale according to the shape of the parent container.

Functions:
* ChangeState(state) - changes the object state
* SetBackColor(color) - sets the background color
* SetBorderColor(color) - sets the border color
* SetBorderVisibility(bool) - shows the outer border if true, hides it if false