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





