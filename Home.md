Welcome to the MindCamera wiki!

# User Guide

## Modify parameters
1. Change the directory `cd /MindCamera/flaskr2/`,
2. Edit `flask.py`. Find the function named `Control2`, change the parameters `'Ocp-Apim-Subscription-Key'` to the key you have registered on the [Bing Image Search API](https://azure.microsoft.com/en-us/services/cognitive-services/bing-image-search-api/).
Of course, you can also use the default key in the code. But it is the best to register one. 

## Starting program
1.  `cd ~/MindCamera/` and run the python file `python run.py`.
2.  Input the URL `http://{{your IP}}:{{your port}}/flaskr2/draft` in the browser. It maybe take a moment to load the necessary files for the first request. Please wait patiently.

## Brief description
After the browser's loaded, the page will show to you. In the page, you can choose the way to get the background image and object images. 
### background image:
*  query by text
*  upload the local image
### object image:
*  query by sketch 
*  query by text
*  upload the local image

## Method of operation
#### 1. Click the Radio Button to choose the background or object. 
#### 2. Background image:
* double-click on the canvas to fill in the search box 
* click the file button to upload a local one.  
#### 3. Object image:
* double-click on the canvas to fill in the search box 
* click the file button to upload a local one  
* click the Add button to add the area to sketch.   

These three ways are mutually exclusive. You can choose these three ways at the same time. After that, you can click the search button to start searching. **Note: You 'd better select the background image first and then select the object images. After all of the content has been set on the canvas, you can click the search button.**  

Besides, many drawing tools can be found in this page, like adjusting the thickness and color of the brush and so on.The Re-painting button is set to the restart . The clear button is set to clear the canvas. 

![](https://github.com/yuzhao12/Image/blob/master/1.png)

## Object cropping and background placement
After you have done the above, the Material Section area will show images returned by our system. You can click the image to choose one.   

![](https://github.com/yuzhao12/Image/blob/master/2.png)
* When you have chosen the background image,it will cover the canvas. **Note: Once the background image is chosen, the search function will be disabled.**   
* When you have chosen the object image, there will display a modal box.   

1. Then you can click the Display Object button to complete the image loading.  
2. Next you can outline the object in the image with a bounding box.  
![](https://github.com/yuzhao12/Image/blob/master/3.png) 
3. After that, a further modification of the function will be accessible to you. You can you the paint or the eraser to edit the segmentation result. **Note: When you use this function, you can just mark some but not all foreground pixels with the eraser, and the background with the paint.**  
![](https://github.com/yuzhao12/Image/blob/master/4.png) 
4. After the object image is manipulated, the crop section area will display the final results.

## Fusion
After all the crop results have been displayed and the background placement, you can perform the fusion operation.   
1. Click the image in the crop area to make it selected and adjust the size and location of it on the background image. Each image in the crop area can only be used once.  
![](https://github.com/yuzhao12/Image/blob/master/5.png)
2. When all the images are set on the background image, click the Combine button, the composition result will be displayed on the Combine Result Section.  
![](https://github.com/yuzhao12/Image/blob/master/6.png)
 
