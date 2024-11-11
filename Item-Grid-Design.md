# Item Grids

When developing the UI of AHUER.COM, we need a grid layout to show a list of item card elements.

## Requirements

Basically, I want the grid layout has the following characristics:

- **Size of grid columns** fit the **size of children contents**.
- **Determine number of columns automatically** based on the available space.

Additionally:

- Has gap between item cards.
- Grid itself is aligned at center.
- Gap size does not change while screen resize. As if **all items are closely aligned at center**.

---

Overall, the requirements looks like this:

[![ItemCard Grid Layout Example](https://github.com/user-attachments/assets/5f14ac2f-1f6b-43a7-be60-b26160c657b3)](https://excalidraw.com/#json=kBLa0DpobhKQ0cFZDMwV2,tpfSDsdZyLTM9wSLkxgoeA)

## Implementation Attempt

At the first place I tried to use CSS Grid to implement the layout, using `grid-template-column` and coresponding `repeat(auto-fill, max-content)`. However, this seems impossible (check out links in Refs)

Another way to do this is using `flex-box` instead of `grid`. However, using flexbox with `flex-wrap` will cause the **elements of last line to be centered, not aligned with the "column"**.

Finally, I decided to use **fixed width with grid auto-fill**.

```css
.item-grid {
  width: "100%",
  alignItems: "start",
  justifyItems: "center",
  display: "grid",
  gap: "1rem",
  justifyContent: "center",
  gridTemplateColumns: "repeat(auto-fit, 15rem)",
};
```

One drawbacks is that ths width is fixed. So we should make sure the size of `ItemCard` is always correspond to the grid size.

# Refs

- [StackOverflow - CSS Grid `repeat` with `auto-fit`](https://stackoverflow.com/questions/52764726/css-grid-auto-fit-with-max-content) This passage claims that it's impossible to use `auto-fill` with instrinct size like `min-content`, `max-content` etc.
