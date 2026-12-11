---
layout: post
title: Image Manipulation
image: "/posts/camaro.jpg"
tags: [Python, NumPy, Image Manipulation]
---

In this post I'm going to go over a mini project including Image Manipulation using NumPy.

---

```ruby
import numpy as np
from skimage import io
import matplotlib.pyplot as plt
```

Let's get this image generated.

```ruby
camaro = io.imread("camaro.jpg")
print(camaro)

camaro.shape

plt.imshow(camaro)
plt.show()
```

![alt text](/img/posts/camaro.jpg " Original Camaro")

Now, let's crop this image. 

As we've learned, images are represented in 3D arrays with the dimensions (height, width, color_channels).

The line below uses array slicing to extract the section - 0:500 - which represents the height / Y-axis. This selects the pixel rows starting from 0 down to row 500. 
The standalone colon selects all the columns from left to right. Thus, we keep the full original width.
Similar with the another colon that represents the color_channels. This means that all the color channels (Red, Green, and Blue) are kept intact. 

```ruby
cropped = camaro[0:500, :, :]
plt.imshow(cropped)
plt.show()
```
![alt text](/img/posts/camaro_height_cropped.jpg "Camaro Height")

Now, let's try cropping the width: 

```ruby
cropped = camaro[:, 400:1000, :]
plt.imshow(cropped)
plt.show()

io.imsave("camaro_width_cropped.jpg", cropped
```
![alt text](/img/posts/camaro_width_cropped.jpg "Camaro Width")

The next line of code crops both the height and width

```ruby
cropped = camaro[350:1100, 200:1400, :]
plt.imshow(cropped)
plt.show()

io.imsave("camaro_cropped.jpg", cropped)
```
![alt text](/img/posts/camaro_cropped.jpg "Camaro")

Now, let's try to flip this image vertically

```ruby
vertical_flip = camaro[::-1,:,:]
plt.imshow(vertical_flip)
plt.show()

io.imsave("camaro_vertical_flip.jpg", vertical_flip)
```

![alt text](/img/posts/camaro_vertical_flip.jpg "Camaro Vertical")

Flipping this image horizontally will basically revert to the original image.
Now, we can also make changes to the color channels. 

Let's try red first: 

```ruby
red = np.zeros(camaro.shape, dtype = "uint8")
red[:,:, 0] = camaro [:,:,0]
plt.imshow(red)
plt.show()

io.imsave("camaro_red.jpg", red)
```
![alt text](/img/posts/camaro_red.jpg "Camaro Red")

Now, let's change it to green

```ruby
green = np.zeros(camaro.shape, dtype = "uint8")
green[:,:, 1] = camaro [:,:,1]
plt.imshow(green)
plt.show()

io.imsave("camaro_green.jpg", green)
```
![alt text](/img/posts/camaro_green.jpg "Camaro Green")

And blue:

```ruby
blue = np.zeros(camaro.shape, dtype = "uint8")
blue[:,:, 2] = camaro [:,:,2]
plt.imshow(blue)
plt.show()

io.imsave("camaro_blue.jpg", blue)
```
![alt text](/img/posts/camaro_blue.jpg "Camaro Blue")

And finally, we can also do a stacked version of red, green, and blue

```ruby
camaro_rainbow = np.vstack((red,green,blue))
plt.imshow(camaro_rainbow)
plt.show()

io.imsave("camaro_camaro_rainbow.jpg", camaro_rainbow)
```
![alt text](/img/posts/camaro_camaro_rainbow.jpg "Camaro Rainbow")

This was a fun exercise using NumPy for image manipulation. 
