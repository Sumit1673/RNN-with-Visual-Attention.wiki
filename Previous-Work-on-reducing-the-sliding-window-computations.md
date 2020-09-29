<h3>Previous studies intending to reducing the computation time for image classification or object detection or object localization.</h3>

> Paper: "[Search for objects driven by context](https://papers.nips.cc/paper/4717-searching-for-objects-driven-by-context.pdf)" tried:
* Find the location of the object by understanding its class. For example, to detect cloud, it is understood that cloud is always present at
the top of a given scene. So the method will apply window to the upper region of the image.
* To get to a definite location or area of the OI (object of Interest), prior window information is used. For example, if prior 
window finds the object as road, the next window will search for the object at a location above the prior window location.
* To achieve this the a statistical relation between the position and appearance of windows in the training images to their relative 
position wrt to the ground-truth is formed.
* How to reach to an optimal object location:
  1. First a training data for a certain class marking all the possible locations of that class is created as a set of groud truth images.
  2. When the algorithm is applied, the algorithm will extract the window information from all the location that is being observed 
     from the ground truth locations sequentially. The next location will depend upon the displacement vector relative to the ground truth 
     object.
  3. At last, a global estimate is made for the object location.
  4. The process involves comparing high-dimensional appearance descriptors between a test window y^t and hundreds of thousand training 
     windows. We greatly reduce the cost of these comparisons by embedding the descriptors in a lower-dimensional Hamming space.``
	
## **CONTEXT DRIVEN SEARCH:**
* A window at time t, W<sup>t</sup> = (x<sup>t</sup>, y<sup>t</sup>, s<sup>t</sup>), where, x, y is the location and s is the scale of the window.
* Each window consists of *J* features. 
### **Search Policy**

* The search policy π<sup>_S_</sup> determines the choice of the next observation window given the observation history at time step t.
* Next window, W<sup>t+1</sup> = π<sup>_S_</sup>(W<sup>1</sup> y<sup>1</sup>, ..., W<sup>t</sup> y<sup>t</sup>)
* <img src="https://render.githubusercontent.com/render/math?math=W^{t+1} = $\pi$^S(w^1, y^1, . . . , w^t, y^t ) = arg max (M^t(w|w^1, y^1, . . . , w^t, y^t;Θ))">, where $M^t$ is the conditional distribution

	
	
			
