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

If we repeat our these 2 divs here, then we see the space is still equally distributed in the following sequence - 

lorem80 (70 %) -> lorem40 (30%) -> lorem80 (70%)  -> lorem 40 (30%)

Hence, we can adjust the spacings accordingly with the percentage values. 

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/973e9f59-eb7e-48e3-9676-a579a8c2f9ee)

We can also divide the layout in 3 cols - grid-template-columns: 40% 30% 30%;

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/031ffbd0-6b44-4cab-9a52-77a41827ee1a)

The 4th col. here will be occupying 40% of the space. 

- Recommended to use fraction {fr} units instead of % / px any other unit.
- eg. Wrapper 2 - 9 divs -> lorem10

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/17a891c5-5771-4897-8891-764b908505e2)

- Now, change one of the divs to lorem40 & observe the content coming out from the box, only because the height was fixed = 100px.
![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/35c3afd5-0d63-4a26-b034-182e3ff75e9d)


- To solve this, we'll use - grid-auto-rows: minmax(100px,auto); 
- Height will be adjusted for all the grid items in the row where in we had an item which is having larger content than other neighboring elements.
![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/cb4dee91-56fd-492d-9318-5cc3340c8b19)



-  grid gap = row gap + col gap 
- Set auto height of 100 px => means default height of the grid elements = 100px no matter what. grid-auto-rows: 100px;

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/225f04c1-4fac-43dc-a46c-ea4a6c28be49)

- just like flex, align / justify items or self-content is possible here too. 
- Default = stretch.

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/888ad68b-2464-410b-8db3-9535ae89e5aa)

- Make item start from item 1 and span 3 cols.

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/6ee5a35b-375a-48e8-98b3-4167834c8c14)

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/c780b3c9-4427-4858-8aee-5c118f74047e)

- Now do the same for rows - grid-row:1/3

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/6db4b050-9842-44f3-8132-7f43fe9e8f7c)

Now, this is what we call as a 2D layout, achieving this thru flex is quite complicated. 

- grid-column doesn't have to be a span always. if we give a single digit, then it means it's going to be there at that particular col. 

.box2{
        grid-column: 3;
        grid-row: 1/3;
}

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/48437bc5-d3ab-475c-8f09-12bfdc93a6cf)

- .box3{
        // align-self: stretch;
        grid-column: 2/4;
    }
![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/8d115d07-7eb2-4c9e-acc4-a315f3996cb7)

Grids can perform Overlapping as well, unlike flex!

.box3 {
    grid-column: 2/4;
    grid-row: 1/3;
}

Box 3 will now overlap box 2, since we're starting it from row 1 and spanning till 3rd row. 

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/890b7d10-62a0-454c-9cb4-25a7b18642f9)

Box 4 overlapping box 1 - 

.box4{
        grid-column: 1;
        grid-row: 2/4;
    }

![image](https://github.com/niharika293/Css-grid-Layouts/assets/40358458/0e95f50b-6723-47ee-a28a-fc083de383c4)

- Hence, We can use grids and save our times in margins/ paddings etc!








