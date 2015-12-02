#Animation Utils
A useful selection of jquery functions to be used in the $("document").ready. Useful for onclick or onhover animate.css usage, including making elements of your page vanish after the animation.

### Example Usage:  
> $(document).ready(function() {  
>    animationHover("Element", "rubberBand");  
>    exitAnimate("Element", "zoomOutLeft");  
>    animationClick("Element", "Flash");`  
> });

### Function Descriptions:  
> **animationClick(Element, Animate.css animation)**  
> This runs the animation on click!  
> For the argument 'Element 'use the elements class prefixed with a .(dot)!  
> For the argument animation use an animate.css animation!  
> 
> **animationHover(Element*, Animate.css animation)**  
> This runs the animation on mouse hover!  
> For the argument 'Element 'use the elements class prefixed with a .(dot)!  
> For the argument animation use an animate.css animation!  