# Entry 2
##### 12/14/2026

### Introduction

So far with `ml5.js` I have learned how to use `imageClassifier` and `classifier.classify()` to classify and identify actions and objects in the video. I also learned how to track multiple people and their whole bodies instead of just their hands using `ml5.js`'s `MoveNet` and `BlazePose`. 

### Practicing ml5.js

At the start of this time practicing `ml5.js` I learned how to use `imageClassifier("MobileNet")`, which used a database to try and guess what was being shown in an image. While using the [image classifier](https://docs.ml5js.org/#/reference/image-classifier) it often predicted wrong when there were multiple things in the image or things in the background. Once I had the image classified if I wanted to print it on the screen I would need an additional function:

```js
function gotResult(results) {
    console.log(results); // The results are in an array ordered by confidence

    // display on canvas
    fill(255);
    stroke(0);
    textSize(18);

    // get what it believes the image is and how confident in it
    label = "Label: " + results[0].label;
    confidence = "Confidence: " + nf(results[0].confidence, 0, 2);
}
```

After that I learned how to [track someone's whole body](https://docs.ml5js.org/#/reference/bodypose) instead of just their hand. There were two different databases that I tried using for this, `MoveNet` and `BlazePose`.

* `MoveNet` was the simpler one and ran faster / was less resource intensive
    * It could also automatically track multiple people
* `BlazePose` was more complex with it tracking more points
    * On some devices it would start to bug out more often and not track properly

Over the course of practicing `ml5.js` I ended up having multiple issues with it loading properly. One of these issues was with everything loading properly. Often the program would start running before the database was ready, causing everything to break. To fix this I had to make a `preload()` function that would make sure everything necessary was loaded before it started the setup.

Another issue I would have would be the camera stretching on some screens. This issue was caused by some cameras on devices having different aspect ratios. I have not found a solution to this other than changing the aspect ratio, but I know to solve this issue I would need to set the display's `width` and `height` equal to the specific camera's actual ratio.

### Engineering Design Process

I have currently been working on the **second** part of the engineering design process, _researching the problem_. I have been learning how to use `ml5.js` and figuring out how to best use it for my _freedom project_.

### Skills

One of the skills that I have learned is **debugging**. While trying to use `ml5.js` I have encountered many bugs which were caused by issues with specific devices and the solutions to these issues were not in the tutorials that I used, so I had to research and learn the solutions on my own. Knowing how to debug on your own is extremely important as when learning by yourself the solutions will not always be clear and will often require you to actually think about solutions.

Another skill that I learned was **how to experiment**. While I was able to find tutorials to learn how to use `ml5.js`, many of the tutorials were slightly outdated or did not account for issues that I had encountered. Because of this I often had to experiment with the different things that I learned to find the nuances and specific uses or solutions to things. Knowing how to experiment is important as it gives you a better understanding of what you learn. 






<!-- Text -->

[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)