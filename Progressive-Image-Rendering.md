The progressive image rendering works something like this:
  
![Progressive Image Loading](https://www.atyantik.com/wp-content/uploads/2017/10/Progressive-image.gif)

The working demo of the progressive image rendering can be found
[here](https://react-pwa.now.sh/progressive-image-rendering)

It can be implemented using the following code
```javascript

import Image from "[filepath]?sizes=100w+200w+400w+800w&placeholder";
import Picture from "../../../core/components/picture/picture";
  
//include this wherever you want a progressive image rendering
<Picture
  pictureClassName="d-inline-block w-100 my-4"
  image={Image}
  alt="Image"
  imgClassName="w-100"
/>
```