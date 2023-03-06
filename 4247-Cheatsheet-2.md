### Notes
Chapter 2: Geometric Xform & Viewing

`gluLookAt()`
- 3 axis: u, v, n $\rightarrow$ x,y,z
- n = normalize(eye - at) [*at is the coord of the obj ur look at]
- u = normalize(up) x n
- v = n x u

View Transformation
- $M_{view} = RT$
- Translation moves camera back to world origin
- Rotation rotates the camera to the world axis
- Multiply anything with $M_{view} \rightarrow$ camera frame
- Deriving View Transformation Matrix
![image](https://user-images.githubusercontent.com/43085796/223020635-094ebb40-1fc0-489b-b0dd-f66cf6c0c885.png)

Transformation of Normal Vectors
- Normal transformation: $M_n = (M_t^{-1})^T$
  - where $M_t$ is the upper-left 3x3 submatrix of M
- What is $M_n$ if $M_t$ is just a rotation? [TODO]

Orthographic Projection Matrix
- Translate view volume to origin
- Scale the view volume to canonical view volume (NDC?)
![image](https://user-images.githubusercontent.com/43085796/223020679-ce133576-cc25-4a90-a168-78e920c61751.png)
![image](https://user-images.githubusercontent.com/43085796/223020693-d0b6961e-7cc5-453b-9967-a66309abc910.png)

Perspective Projection Matrix
![image](https://user-images.githubusercontent.com/43085796/223020722-d279914f-38fc-4bf1-995a-99bec4dcf651.png)

Chapter 3: OpenGL Shading Language (GLSL)
- [TODO: L3, entirety]
- COLUMN MAJOR ORDER
- Vector component accessors (x,y,z,w), (r,g,b,a), (s,t,p,q)

Chapter 4: Texture Mapping & Applications
- [TODO: L4 Self-Study Section]
- Mapping: $(x_w, y_w, z_w) \leftrightarrow (s, t)$
- Mipmap: Average the original image successively by half the resolution (take avg of values)
- Displacement Mapping: During rendering, add "real" geometric features on surfaces using height map
- Bilboarding
- CubeMap:
  - Ensure images are oriented normally
  - Then rotate front, back, right, left by 180deg
  - Ensure img origin at bottom-left

Chapter 5: Discussions
- [TODO: L5, entirety]

Chapter 6: Frame Buffer Objects & Shadows

Multi-Pass Rendering
- Render 3D scene multiple times, combine the rendered images
- E.g. Reflection Mapping

Using Framebuffer Data as Texture Image
![image](https://user-images.githubusercontent.com/43085796/223020794-14f9c1c2-adbd-4880-a1cb-89976b9e6baf.png)

Drawbacks and Limitations
- Copy data from framebuffer to texture obj incur extra time
- Texture width and height cannot be greater than window size
- Data format (texture internal format) limited by default framebuffer's data format
  - Usually each color buffer has 8-bit fixed-point rep for each of RGBA
- Cannot output to multiple color buffers in one single pass
- Outputs from fragment shaders are clamped to [0.0, 1.0]

OpenGL FBO
- Creation of non-displayable framebuffers
- Redirect rendering output to FBO
- Each FBO contains a collection of rendering destinations
  - Called attachment points
  - Can only use framebuffer-attachable images:
    - Texture Images - Render to texture
    - Renderbuffer Images - Offscreen rendering
  - Many color attachment points allow multiple render targets (MRT)

![image](https://user-images.githubusercontent.com/43085796/223020912-58274b6c-f683-4a4f-86af-c7f34481e792.png)
![image](https://user-images.githubusercontent.com/43085796/223020930-0335a171-e9b5-46c3-a1f3-69a262b918ba.png)
![image](https://user-images.githubusercontent.com/43085796/223020943-80f5dd07-8241-40db-9949-1521d8613ec0.png)
![image](https://user-images.githubusercontent.com/43085796/223020958-ae6a9e85-6794-49bb-824a-cdb763b91afa.png)
![image](https://user-images.githubusercontent.com/43085796/223020972-b96c6719-0cc2-4234-b726-8e6ef45752e3.png)

Real Time Shadows
- Shadow Volume
- Shadow Mapping

Shadow Volume
- Occluder casts a shadow volume
- Surface inside the shadow volume is shadowed
![image](https://user-images.githubusercontent.com/43085796/223020868-daaa815a-8d14-4340-9037-c2359fbef622.png)
- Implementation:
  - Stencil Buffer:
    - Use stencil buffer to count number of entries & exits into shadow volumes at each pixel
    - Stencil buffer has same resolution as color buffer
    - Each stencil "pixel" is an integer counter
    - Stencil buffer can act as a mask for color buffer
  - Multi-pass rendering
    - Just draw multiple times lor
    - Each pass will generate some parts of the shadows [TODO: Clarify]
- Algorithm:
  - "Depth Pass" Method
    1. Find silhouette edges
    2. Extend silhouette edges from light source to form shadow volume polygons
    3. Render scene as if in complete shadow
    4. Disable writes to depth and color buffers
    5. Draw all front faces of shadow volume, increment stencil buffer by 1 on depth pass
    6. Draw all back faces of shadow volume and decrement stencol buffer by 1 on depth pass
    7. Render the scene again as if completely lit, using stencil buffer to mask shadowed areas
       1. Draw only on pixels whose stencil value is 0
  - "Depth Fail" Method
    - "Depth Pass" method fails if the viewpoint is in a shadow volume or some shadow volume polygons are clipped by the near plane
    - "Depth Fail" Method (a.k.a Carmacks' Reverse) solves this problem
    1. Find silhouette edges
    2. Extend silhouette edges from light source to form shadow volume polygons
    3. Render scene as if completely in shadow
    4. Disable writes to depth and color buffers
    5. Draw all back faces of shadow volume, increment stencil buffer by 1 on depth fail
    6. Draw all front faces of shadow volume and decrement stencil buffer by 1 on depth fail
    7. Render scene again as if completely lit, using stencil buffer to mask shadowed areas
       1. Draw only on pixels whose stencil value is 0

Shadow Mapping
1. Render scene using light source as viewpoint
2. Save depth buffer (a.k.a shadow map)
3. Clear framebuffer
4. Render scene from camera's viewpoint
   1. For each fragment, transform it to light space and compare light space z value with corresponding z value in shadow map
      1. If light space z is larger, fragment is in shadow
      2. Else fully lit
- [TODO: Impl]

Shadow Map Coordinates
- All in view of the light source must be transformed to shadow coords [s, t, p] (in range [0, 1])
- $P_M$ in model coords $\rightarrow p_L = B \cdot P_L \cdot V_L \cdot M \cdot p_M$
  - $M$ is modelling matrix
  - $V_L$ is light's view transform matrix
  - $P_L$ is light's projection matrix
  - $B = $ REFER TO ASSN 2 NOTES
- PCF - REFER TO ASSN 2 NOTES

Chapter 7: Image Processing