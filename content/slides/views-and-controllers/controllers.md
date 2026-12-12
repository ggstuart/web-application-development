---
title: Controllers
type: slide
classes: [gap, burger]
params:
    layout:
        cols: 1fr 2fr
---

A controller is the code that handles one kind of request.

> It decides what should happen, and which view to show.
>
> It doesn't build HTML itself; that's the view's job.

```js
export function homeController() {
    return render(homeView);
}
```

Our request handler is left with one job: choosing the controller.

<!--
Speaker notes:
The exact render call in the exercise evolves; keep the idea: controller decides, view draws. Our request handler becomes a dispatcher.
-->
