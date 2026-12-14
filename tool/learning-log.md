# Tool Learning Log

## Tool: **ml5.js** and **Firebase**

## Project: **Turn working out (calisthenics) into a videogame**

---

### 10/19/2026:
* https://docs.ml5js.org/#/
    * **CDN Script Tag** : `https://unpkg.com/ml5@1/dist/ml5.min.js`
        * `https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.6.0/p5.min.js` (p5.js needed for ml5.js)
        * `https://cdn.jsdelivr.net/npm/p5.sound@0.4.1/dist/p5.sound.min.js` (p5.sound)
    * `let video;`: for the camera / webcam
        * Full setup:
        ```js
        let video; // for the camera / webcam
        video = createCapture(VIDEO); // to access webcam
        video.size(640, 480); // controls size shown on screen later
        video.hide(); // prevent it from being put on screen too early
        ```
### 11/02/2026
* https://docs.ml5js.org/#/
    * `async` (tag): makes a function asynchronous
        * `await` (tag): wait for thing to fully load before running
    * `handPose.detectStart(video, gotHands);` (example): `.detectstart` works on the variable once the input runs and puts it through the function
        * First parameter is the input, usually the video/camera
        * Second parameter is the function that the input runs through
    * `hands` (array): includes 21 different points in the hand
        * [0] wrist
        * Thumb: `[1] thumb_cmc` `[2] thumb_mcp` `[3] thumb_ip` `[4] thumb_tip`
        * Index Finger: `[5] index_finger_mcp` `[6] index_finger_pip` `[7] index_finger_dip` `[8] index_finger_tip`
        * Middle Finger: `[9] middle_finger_mcp` `[10] middle_finger_pip` `[11] middle_finger_dip` `[12] middle_finger_tip`
        * Ring Finger: `[13] ring_finger_mcp` `[14] ring_finger_pip` `[15] ring_finger_dip` `[16] ring_finger_tip`
        * Pinky: `[17] pinky_mcp` `[18] pinky_pip` `[19] pinky_dip` `[20] pinky_tip`
    * `image`: creates an image on screen (usually used to show the camera)
    * `createCanvas` (p5.js): use to control the size of the screen displayed (without htis default is `(100, 100)` which does not fit properly)
    * Getting position of something on screen (in this example the `index_finger_tip` on a `hand`):
    ```js
    // Check if there is at least one hand detected
    if (hands.length > 0) {
    
    // Get the index finger tip and thumb of the first hand (index: 0 in the array)
    let fingerX = hands[0].index_finger_tip.x;

    let fingerY = hands[0].index_finger_tip.y;
    ```
### 11/23/2026

* **Important Camera Note:** Make sure when changing the size of the camrea you change both `video.size()` and `createCanvas()` to the same value or there will be weird stretching on the camera
* https://docs.ml5js.org/#/welcome/next-steps
    * [Image Classifier (classify videos)](https://docs.ml5js.org/#/reference/image-classifier)
        * `imageClassifier("MobileNet")` allows for a database to be used to try and figure out what is being show in an image
            * **Setup:** 
                ```js
                let img; // stores the image

                classifier = await ml5.imageClassifier("MobileNet");     
                // Also use "await" to load the image before the "draw()"" function begins.
                img = await loadImage("images/bird.png");

                //...

                createCanvas(900, 600); // width, height
                ```
                * You can only load the image if you have the file for it
            * **Getting Results:**
                ```js
                // Callback function for when classification has finished
                function gotResult(results) {
                    console.log(results); // The results are in an array ordered by confidence

                    // display on canvas
                    fill(255);
                    stroke(0);
                    textSize(18);

                    // get what it belives the image is and how confident in it
                    label = "Label: " + results[0].label;
                    confidence = "Confidence: " + nf(results[0].confidence, 0, 2);
                }
                ```
            * `classifier.classify(img, gotResult);`: Used to display the results; put in `setup` function
        * **Video Classifying**:
            * **Get Results;**
                ```js
                // classifys the video
                function classifyVideo() {
                    classifier.classify(video, gotResult);
                }
                ```

### 11/30/2026

* **Important Note:** for camera display be careful of ratio, either do 4:3 or 16/9 (900, 600)
* [ml5.js BodyPose](https://docs.ml5js.org/#/reference/bodypose)
    * Used to estimate poses for single or multiple people in the frame in images or live/recorded videos
    * Two different models
        * **MoveNet:** 17 keypoints, optimized for speed
            * default model
        * **BlazePose:** 33 keypoints, optimized for precision
            * Extra points mostly on face & hands (unnessecary)
    * `poses = [];`: array to store the detected poses as an array
        * `connections = [];`: holds the connections.
    * Callback function for when bodyPose outputs data:
        ```js
        function gotPoses(results) {
            poses = results; // Save the output to the poses variable
        }
        ```
    * Drawing keypoints on pose:
        ```js
        for (let i = 0; i < poses.length; i++) {
            let pose = poses[i];
            // Iterate through all the keypoints of the current pose
            for (let j = 0; j < pose.keypoints.length; j++) {
            let keypoint = pose.keypoints[j];
                //  draw a circle only if the keypoint's confidence is greater than 0.1
                if (keypoint.confidence > 0.1) { 
                    fill(0, 255, 0);
                    noStroke();
                    circle(keypoint.x, keypoint.y, 10);
                }
            }
        }
        ```
        * Draw lines connecting keypoints (put before keypoints in code so it is drawn below):
            ```js
            for (let i = 0; i < poses.length; i++) {
                let pose = poses[i];
                // Iterate through the "connections" array to draw lines between keypoints.
                for (let j = 0; j < connections.length; j++) {
                    let pointAIndex = connections[j][0];
                    let pointBIndex = connections[j][1];
                    let pointA = pose.keypoints[pointAIndex];
                    let pointB = pose.keypoints[pointBIndex];
                    // Only draw a line if both points have a 'confidence' greater than '0.1'.
                    if (pointA.confidence > 0.1 && pointB.confidence > 0.1) {
                        stroke(255, 0, 0);
                        strokeWeight(2);
                        line(pointA.x, pointA.y, pointB.x, pointB.y);
                    }
                }
            }
            ```
    * `ml5.bodyPose()`: method used to load bodyPose model and store it in a variable
        * model options and callback are optional inputs
        * ex: `let bodypose = ml5.bodyPose(model, options, callback);`

### 12/7/2026
* **When testing if it doesn't work reload the page a few times** (some things don't always load properly)
* `function preload()`: runs before setup function in `p5.js`, allows you to make sure things load before setup runs
    * **Always use this when specific things need to load** (prevents bugs)
    * Do NOT use with `await` in the `setup` function or it doesn't always work
    * example:
    ```js
    // p5.js automatically waits for preload() to finish before running setup()
    function preload() {
    handPose = ml5.handPose();
    }
    ```
* [ml5.js BodyPose](https://docs.ml5js.org/#/reference/bodypose)
    * `bodyPose = ml5.bodyPose("BlazePose");`: swaps to `BlazePose` model.
    * Getting BodyPose Results:
        * `poses` cointains all detected people
            * `poses[0]` is detected first person, `poses[1]` is second person, etc
            * `poses.length` gets the number of people detected
        * ex:
            ```js
            function gotPoses(results) {
                poses = results;
                console.log(poses);
            }
            ```
    * MoveNet Keypoints:
        * `[0] nose`
        * `[1] left_eye`
        * `[2] right_eye`
        * `[3] left_ear`
        * `[4] right_ear`
        * `[5] left_shoulder`
        * `[6] right_shoulder`
        * `[7] left_elbow`
        * `[8] right_elbow`
        * `[9] left_wrist`
        * `[10] right_wrist`
        * `[11] left_hip`
        * `[12] right_hip`
        * `[13] left_knee`
        * `[14] right_knee`
        * `[15] left_ankle`
        * `[16] right_ankle`









<!-- ### X/X/XX:
* Text -->


<!-- 

* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->