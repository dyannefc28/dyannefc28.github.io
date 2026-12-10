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

Let's try cropping. 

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

![alt text](/img/posts/camaro_cropped.jpg "Camaro")

Versus the original Camaro image:

![alt text](/img/posts/camaro.jpg " Original Camaro")
