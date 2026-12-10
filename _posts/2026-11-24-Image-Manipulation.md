---
layout: post
title: Image Manipulation
image: "/posts/camaro.jpg"
tags: [Python, Numpy]
---

In this post I'm going to go over the Image Manipulation mini project I created within the Data Science Infinity course. 
This mini project focuses image manipulation using NumPy. 

---

```ruby
import numpy as np
from skimage import io
import matplotlib.pyplot as plt
```
Let's get this image to generate

```ruby
camaro = io.imread("camaro.jpg")
print(camaro)

camaro.shape

plt.imshow(camaro)
plt.show()

```

![alt text](/img/posts/camaro-show.png "Camaro-picture")

---
Now, let's crop this image
---
```ruby
cropped = camaro[0:500, :, :]
plt.imshow(cropped)
plt.show()

cropped = camaro[:, 400:1000, :]
plt.imshow(cropped)
plt.show()

cropped = camaro[350:1100, 200:1400, :]
plt.imshow(cropped)
plt.show()

io.imsave("camaro_cropped.jpg", cropped)
```


