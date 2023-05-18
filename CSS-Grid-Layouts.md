Diff. b/w Flexbox & CSS Grids -

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/80f026e3-f34a-4738-a9e0-f04b7b1d071f)

Flexbox => 1D Layout ; better for small scale layouts , mostly used within the container, focus => content. 
 - focuses on either rows or cols at a time.
 - If we need to render a 2D layout using flex, then that'd be complex with lots of code. 

Grids => 2D layout of cols & rows ; large scale layouts , mostly used to design layouts , focus => layouts & structuring. 
  - grids can handle both rows & cols at a time.
  - Code is less & hence less complex + flexible!

Examples -

1. Basic Layout having only major content & a sidebar.

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/7f86e145-ec99-4387-acb9-b10150651c1f)

here, Both the divs are created using - lorem80 & lorem40 dummy text.

Css -

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/06648845-c513-4c2c-b826-169a12d024eb)

Grid-template-cols => allocate the space b/w 2 grid items. <br> 
Grid-column-gap  => To give a gap b/w 2 cols. <br> 
Grid-gap => grid-column-gap + grid-row-gap. <br>

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/c6ceae4b-95ce-4c46-a0ac-f3adff5ad3ff)



