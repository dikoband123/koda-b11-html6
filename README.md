# Creating a Responsive Navbar

By using `@media` in CSS, we can make navigation more responsive, allowing the navbar to change its position when the screen size is adjusted.

```css
@media(width < 768px) {
  div {
    position: fixed;
    top: 0;
    height: 100%;
    padding-top: 10px;
    padding-left: 14px;
    padding-right: 10px;
  }

  button {
    display: block;
    text-align: center;
    margin-bottom: 80px;
  }

  .with-border {
    margin-top: 30px;
  }
}
```

With the code above, we can see that the position changes when the screen size is below 768 pixels.

## Result

This is the result of the changes:

![medium](horizontal.png)

![width < medium](vertical.png)

I will show the final result in the following video, in the event that the screen is resized. Click the image below to display the video:

[![Tonton Video](horizontal.png)](result.mp4)
