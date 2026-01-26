# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:**

**Flex Container:** 
The **Parent** element that contains how each `flex-item` is displayed, controlling **Properties** like how they are **arranged**, **aligned**, and **sized** along a main and cross axis. 

**Flex Item:**
 The **child** elements of a `flex container`. The way their **layout** is controlled by the parent element. Individual flex items can also change their own properties and determine how they **visually** look within the container. 


## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:**

The **Main Axis** is the **direction** that flex items flow, which is set by `flex-direction`, while the **Cross Axis** will always be **perpendicular** to the main axis.

`Justify-content` creates how the **spacing** is on the main axis, while `Align-items`	makes the **alignment** of flex items along the cross-axis.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:**

You would use **Flexbox** when you need to `align items` dynamically based on the number or size of elements.

You would use **CSS Grid** when designing **fixed-structure** layouts. A grid is best suited for when you want elements align **horizontally** and **vertically** in a consistent and robust structure.


## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

**Your Answer:**

The **fr unit**(fractional unit) distributes a **fraction of the available space** in the grid container to each grid item without overflowing.
`grid-template-columns: 1fr 2fr 1fr` would create three columns. The first column gets **(1/4)** of the space, the second gets **(2/4)** of the space, and the third gets **(1/4)** of the space.

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:**


**Media queries** allow us to change the design of a webpage based on **individual users** devices. For example, you can add more columns with pictures if the **resolution** is bigger.

```css
@media (min-width: 768px) {
  .picture {
    grid-template-columns: repeat(2, 1fr);
  }

@media (min-width: 992px) {
  .picture {
    grid-template-columns: repeat(3, 1fr);
  }

```

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:**

**Mobile-First Design** is a strategy to start making their webpage design for **mobile devices** first, then using **media queries** to modify that design for **progressively** larger screens. By making a mobile version first, it’ll make both webpages **less bloated** than if you were start big and then scale every element down.
