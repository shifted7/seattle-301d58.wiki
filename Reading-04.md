# Reading 4: Responsive Web Design and Regular Expressions
## CSS Grid Garden
- container: `display: grid;`
- grid-column-start: vertical line of grid to start element
  - Negative numbers to come from left
  - Can use `span <#>` to determine width rather than starting point
- grid-column-end: vertical line of grid to end element
  - Can be less than start
  - Can use `span #` to determine width rather than endpoint
- grid-column: shorthand for grid-column-start and grid-column-end
  - value format `start / end`
- row commands similar to columns
- grid-area: further shorthand for grid-row and grid-column
  - value format `rowstart/colstart/rowend/colend`
- order: works like z-index/flexbox order
- grid-template-rows/columns: sets height/width of rows/columns
  - value format `1/n 1/n 1/n ...` as percentages
  - can use `repeat(n, 1/n)`
  - Don't need to use same units for all sizes
  - Can use new unit fr, 1fr is one share, 3fr is three shares
    - Can divy up space left over from other units
- grid-template: shorthand for grid-template-rows and grid-template-columns
  - value format `row1 row2 ... / col1 col2 ...`

Grid garden completed.

