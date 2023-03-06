### Assignment 1

```cpp
// APPLICATION PROGRAM

// Set up the environment cubemap.
static void SetupEnvMap(void) {
    const int numImages = 6;
    const GLenum texUnit = GL_TEXTURE0;

    // Cubemap images' filenames.
    const char *cubemapFile[numImages] = {
        "images/cm2_right.png", "images/cm2_left.png",
        "images/cm2_top.png", "images/cm2_bottom.png",
        "images/cm2_back.png", "images/cm2_front.png"
    };

    GLuint target[numImages] = {
        GL_TEXTURE_CUBE_MAP_POSITIVE_X, GL_TEXTURE_CUBE_MAP_NEGATIVE_X,
        GL_TEXTURE_CUBE_MAP_POSITIVE_Y, GL_TEXTURE_CUBE_MAP_NEGATIVE_Y,
        GL_TEXTURE_CUBE_MAP_POSITIVE_Z, GL_TEXTURE_CUBE_MAP_NEGATIVE_Z
    };

    glActiveTexture(texUnit);
    GLuint tid;
    glGenTextures(1, &tid);
    glBindTexture(GL_TEXTURE_CUBE_MAP, tid);
    glTexParameteri(GL_TEXTURE_CUBE_MAP, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_EDGE);
    glTexParameteri(GL_TEXTURE_CUBE_MAP, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_EDGE);
    glTexParameteri(GL_TEXTURE_CUBE_MAP, GL_TEXTURE_WRAP_R, GL_CLAMP_TO_EDGE);
    glTexParameteri(GL_TEXTURE_CUBE_MAP, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_CUBE_MAP, GL_TEXTURE_MIN_FILTER, GL_LINEAR_MIPMAP_LINEAR);

    // Enable fliping of images vertically when read in.
    // This is to follow OpenGL's image coordinate system, i.e. bottom-leftmost is (0, 0).
    stbi_set_flip_vertically_on_load(true);

    // Read texture images from files.
    for (int t = 0; t < numImages; t++) {
        int imgWidth, imgHeight, numComponents;

        GLubyte *imgData = stbi_load(cubemapFile[t], &imgWidth, &imgHeight, &numComponents, 0);

        if (numComponents == 1) {
            glTexImage2D(target[t], 0, GL_R8, imgWidth, imgHeight, 0,
                GL_RED, GL_UNSIGNED_BYTE, imgData);
        }
        else if (numComponents == 3) {
            glTexImage2D(target[t], 0, GL_RGB8, imgWidth, imgHeight, 0,
                GL_RGB, GL_UNSIGNED_BYTE, imgData);
        }

        stbi_image_free(imgData);
    }

    glGenerateMipmap(GL_TEXTURE_CUBE_MAP);
}

// Set up all the texture maps to be used.
static void SetupTextureMaps(void) {

    const int numTexMaps = 3;

    const char *texMapFile[numTexMaps] = {
        "images/brick_diffuse_map.png",
        "images/brick_normal_map.png",
        "images/wood_diffuse_map.png"
    };

    const GLenum texUnit[numTexMaps] = { GL_TEXTURE1, GL_TEXTURE2, GL_TEXTURE3 };

    // Enable fliping of images vertically when read in.
    // This is to follow OpenGL's image coordinate system, i.e. bottom-leftmost is (0, 0).
    stbi_set_flip_vertically_on_load(true);

    // Read texture images from files.
    for (int t = 0; t < numTexMaps; t++) {

        int imgWidth, imgHeight, numComponents;

        GLubyte *imgData = stbi_load(texMapFile[t], &imgWidth, &imgHeight, &numComponents, 0);

        glActiveTexture(texUnit[t]);
        GLuint tid;
        glGenTextures(1, &tid);
        glBindTexture(GL_TEXTURE_2D, tid);
        glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_REPEAT);
        glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_REPEAT);
        glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
        glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR_MIPMAP_LINEAR);

        if (numComponents == 1) {
            glTexImage2D(GL_TEXTURE_2D, 0, GL_R8, imgWidth, imgHeight, 0,
                         GL_RED, GL_UNSIGNED_BYTE, imgData);
        }
        else if (numComponents == 3) {
            glTexImage2D(GL_TEXTURE_2D, 0, GL_RGB8, imgWidth, imgHeight, 0,
                GL_RGB, GL_UNSIGNED_BYTE, imgData);
        }

        stbi_image_free(imgData);

        glGenerateMipmap(GL_TEXTURE_2D);
    }
}


// The draw function.
static void MyDrawFunc(void)
{
    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);

    // Pass texture unit numbers of texture maps to shaders.
    shaderProg.setUniform("EnvMap", 0);
    shaderProg.setUniform("BrickDiffuseMap", 1);

    // Set up View and Projection matrices.

    // Perspective projection matrix.
    glm::mat4 projMat = glm::perspective(glm::radians(60.0f), (float)winWidth / winHeight, 0.1f, 100.0f);

    // View transformation matrix.
    glm::mat4 viewMat = glm::lookAt(glm::vec3(cam_eye[0], cam_eye[1], cam_eye[2]),
        glm::vec3(cam_lookat[0], cam_lookat[1], cam_lookat[2]),
        glm::vec3(cam_up[0], cam_up[1], cam_up[2]));

    // Get the additional camera rotation matrix introduced by trackball.
    GLfloat rot[4][4];
    build_rotmatrix(rot, cam_curr_quat);
    glm::mat4 camRotMat = glm::mat4(rot[0][0], rot[0][1], rot[0][2], rot[0][3],
        rot[1][0], rot[1][1], rot[1][2], rot[1][3],
        rot[2][0], rot[2][1], rot[2][2], rot[2][3],
        rot[3][0], rot[3][1], rot[3][2], rot[3][3]);

    // The final view transformation has the additional rotation from trackball.
    viewMat = viewMat * camRotMat;

    // Set up transformations and draw the skybox.
    
    {
        // Actual final camera position in World coordinates.
        glm::vec3 camWorldPos = glm::transpose(glm::mat3(camRotMat)) * glm::vec3(cam_eye[0], cam_eye[1], cam_eye[2]);

        // correct position. Note that the skybox cube is initially a 1x1x1 cube 
        // centered at the origin.

        glm::mat4 modelMat0 = glm::mat4(1.0f);

        // Scale the skybox
        modelMat0 = glm::scale(modelMat0, glm::vec3(skyboxSize, skyboxSize, skyboxSize));

        // Take upper 3x3 matrix (removes translation)
        glm::mat4 viewMatLessTranslation = glm::mat4(glm::mat3(viewMat));

        glm::mat4 modelViewMat0 = viewMatLessTranslation * modelMat0;
        glm::mat4 modelViewProjMat0 = projMat * modelViewMat0;
        glm::mat3 normalMat0 = glm::transpose(glm::inverse(glm::mat3(modelViewMat0)));

        shaderProg.setUniform("ViewMatrix", viewMat);
        shaderProg.setUniform("ModelViewMatrix", modelViewMat0);

        // Draw skybox.
        skyboxModel->render();
    }

    // Set up transformations and other uniform variables and draw the brick cube.
    {
        // Translate it to the left side.
        glm::mat4 modelMat1 = glm::translate(glm::mat4(1.0f), glm::vec3(-1.0f, 0.0f, 0.0f));

        // Fit to -1, 1
        modelMat1 = glm::scale(modelMat1, glm::vec3(1.5f, 1.5f, 1.5f));

        // Rotate 0 degrees about x-axis.
        modelMat1 = glm::rotate(modelMat1, glm::radians(0.0f), glm::vec3(1.0f, 0.0f, 0.0f));

        glm::mat4 modelViewMat1 = viewMat * modelMat1;
        glm::mat4 modelViewProjMat1 = projMat * modelViewMat1;
        glm::mat3 normalMat1 = glm::transpose(glm::inverse(glm::mat3(modelViewMat1)));

        shaderProg.setUniform("ViewMatrix", viewMat);
        shaderProg.setUniform("ModelViewMatrix", modelViewMat1);

        // Draw brick cube.
        obj3DModel1->render();
    }
}
```

```glsl
// VERTEX SHADER

// View and projection matrices, etc.
uniform mat4 ViewMatrix;          // View transformation matrix.
uniform mat4 ModelViewMatrix;     // ModelView matrix.
uniform mat4 ModelViewProjMatrix; // ModelView matrix * Projection matrix.
uniform mat3 NormalMatrix;        // For transforming object-space direction
                                  //   vector to eye space.

// To be output to rasterizer and fragment shader.
out vec3 ecPosition;   // Vertex position in eye space.
out vec3 ecNormal;     // Vertex normal in eye space.
out vec3 v2fTexCoord;  // Vertex's texture coordinates. It is 3D when it is
                       //   used as texture coordinates to a cubemap.

void main()
{
    switch (WhichObj) {
        case 0: { // skybox
            v2fTexCoord = normalize(vPosition.xyz);
            break;
        }
        case 1: { // wooden cube
            v2fTexCoord = vec3(vTexCoord, 0.0);
            ecNormal = normalize( NormalMatrix * vNormal );
            vec4 ecPosition4 = ModelViewMatrix * vPosition;
            ecPosition = vec3( ecPosition4 ) / ecPosition4.w;
            break;
        }
    }
    gl_Position = ModelViewProjMatrix * vPosition;
}
```

```glsl
// FRAGMENT SHADER

uniform mat3 NormalMatrix;        // For transforming object-space direction
                                  //   vector to eye space.

// Environment cubemap used for skybox and reflection mapping.
uniform samplerCube EnvMap;

// The brick normal map whose color is used as perturbed normal vector
// in the tangent space.
uniform sampler2D BrickNormalMap;

// MirrorTileDensity defines the number of hemispherical mirrors across each
// dimension when the corresponding texture coordinate ranges from 0.0 to 1.0.
const float MirrorTileDensity = 2.0;  // (0.0, inf)

// MirrorRadius is the radius of the hemispherical mirror in each tile.
// The radius is relative to the tile size, which is considered to be 1.0 x 1.0.
const float MirrorRadius = 0.4;  // (0.0, 0.5]

// DeltaNormal_Z_Scale is used to exaggerate the height of bump when doing
// normal mapping. The z component of the decoded perturbed normal vector
// read from the normal map is multiplied by DeltaNormal_Z_Adj.
const float DeltaNormal_Z_Scale = 1.0 / 5.0;

// Compute fragment color on skybox.
void drawSkybox()
{
    FragColor = texture(EnvMap, v2fTexCoord);
}

// Compute the Tangent vector T and the Binormal vector B, given the
// Normal vector N, a 3D position p, and 2D texture coordinates uv.
// Note that T, B, N and p are all in the same coordinate space.
void compute_tangent_vectors( vec3 N, vec3 p, vec2 uv, out vec3 T, out vec3 B )
{
    // get edge vectors of the pixel triangle
    vec3 dp1 = dFdx( p );
    vec3 dp2 = dFdy( p );
    vec2 duv1 = dFdx( uv );
    vec2 duv2 = dFdy( uv );

    // solve the linear system
    vec3 dp2perp = cross( dp2, N );
    vec3 dp1perp = cross( N, dp1 );
    T = normalize( dp2perp * duv1.x + dp1perp * duv2.x );  // Tangent vector
    B = normalize( dp2perp * duv1.y + dp1perp * duv2.y );  // Binormal vector
}

vec3 phong_lighting(vec3 lightVec, vec3 normalVec, vec3 viewVec, vec3 texColor, float shininess)
{
        vec3 reflectVec = reflect(-lightVec, normalVec);

        float N_dot_L = max(0.0, dot(normalVec, lightVec));
        float R_dot_V = max(0.0, dot(reflectVec, viewVec));

        vec3 ambient = LightAmbient.rgb * texColor;

        vec3 diffuse = LightDiffuse.rgb * texColor * N_dot_L;

        float spec = (R_dot_V == 0.0) ? 0.0 : pow(R_dot_V, shininess);
        vec3 specular = LightSpecular.rgb * BrickSpecularMaterial * spec;

        return ambient + diffuse + specular;
}

// Compute fragment color on brick cube.
void drawBrickCube()
{
    if (gl_FrontFacing) {
        vec3 viewVec = -normalize(ecPosition);
        vec3 necNormal = normalize(ecNormal);

        vec3 lightVec;
        if (LightPosition.w == 0.0 )
            lightVec = normalize(LightPosition.xyz);
        else
            lightVec = normalize(LightPosition.xyz - ecPosition);

        // * Construct eye-space Tangent and Binormal vectors.
        vec3 necTangent, necBinormal;
        vec2 texCoord = v2fTexCoord.st;

        compute_tangent_vectors(necNormal, ecPosition, texCoord, necTangent, necBinormal);
        
        // * Read and decode tangent-space perturbation vector from normal map.
        vec3 tanPerturbedNormal = texture(BrickNormalMap, texCoord).rgb;
        tanPerturbedNormal = normalize(tanPerturbedNormal * 2.0 - 1.0);
        tanPerturbedNormal.z = tanPerturbedNormal.z * DeltaNormal_Z_Scale;

        // * Transform perturbation vector to eye space.
        mat3 TBN = mat3(necTangent, necBinormal, necNormal);
        vec3 ecPerturbedNormal = normalize(TBN * tanPerturbedNormal);

        // * Use eye-space perturbation vector as normal vector in lighting
        //   computation using Phong Reflection Model.
        necNormal = ecPerturbedNormal;

        vec3 reflectVec = reflect(-lightVec, necNormal);

        float N_dot_L = max(0.0, dot(necNormal, lightVec));
        float R_dot_V = max(0.0, dot(reflectVec, viewVec));

        vec3 texColor = texture(BrickDiffuseMap, texCoord).rgb;

        // Phong
        vec3 color = phong_lighting(lightVec, necNormal, viewVec, texColor, BrickShininess);

        // * Write computed fragment color to FragColor.
        
        //FragColor = vec4(1.0, 0.0, 0.0, 1.0);  // Replace this with your code.
        FragColor = vec4(color, 1.0);  // Replace this with your code.
    }
    else discard;
}


// Compute fragment color on wooden cube.
void drawWoodenCube()
{
    if (gl_FrontFacing) {
        vec3 viewVec = -normalize(ecPosition);
        vec3 necNormal = normalize(ecNormal);

        vec3 lightVec;
        if (LightPosition.w == 0.0 )
            lightVec = normalize(LightPosition.xyz);
        else
            lightVec = normalize(LightPosition.xyz - ecPosition);

        vec2 texCoord = v2fTexCoord.st;
        vec3 color;

        // Each tile is 1x1 in its own coord system. So to simplify, we stretch the entire texture so that it can acommodate all the tiles.
        vec2 stretchedTexCoords = MirrorTileDensity * texCoord;

        // Shift frame of reference to center of circle
        vec2 circleRefFrameCoord = fract(stretchedTexCoords) - vec2(0.5);

        float lengthOfLine = sqrt(pow(circleRefFrameCoord.x, 2) + pow(circleRefFrameCoord.y, 2));

        // If line is longer than radius of circle, it means the point exists outside of the circle.
        if (lengthOfLine > MirrorRadius) {
            vec3 texColor = texture(WoodDiffuseMap, texCoord).rgb;
            color = phong_lighting(lightVec, necNormal, viewVec, texColor, WoodShininess);
        } else {
            //    -- Construct eye-space Tangent and Binormal vectors.
            vec3 necTangent, necBinormal;
            vec2 texCoord = v2fTexCoord.st;

            compute_tangent_vectors(necNormal, ecPosition, texCoord, necTangent, necBinormal);

            //    -- Construct tangent-space perturbation vector for a
            //       hemispherical bump.
            float height = sqrt(pow(MirrorRadius, 2) - pow(lengthOfLine, 2));
            vec3 tanPerturbedNormal = vec3(circleRefFrameCoord, height);

            //    -- Transform perturbation vector to eye space.
            mat3 TBN = mat3(necTangent, necBinormal, necNormal);
            vec3 ecPerturbedNormal = normalize(TBN * tanPerturbedNormal);
            
            //    -- Reflect the view vector about the eye-space perturbation vector.
            vec3 reflectVec = reflect(-viewVec, ecPerturbedNormal);
            
            //    -- Transform reflection vector to World Space.
            vec3 wcReflectVec = inverse(mat3(NormalMatrix)) * reflectVec;
            
            //    -- Use world-space reflection vector to access environment cubemap.
            color = texture(EnvMap, wcReflectVec).rgb;
            
        }
        FragColor = vec4(color, 1.0);  // Replace this with your code.
    }
    else discard;
}
```

<div style="page-break-after: always;"></div>

## Assignment 2

```cpp
// APPLICATION PROGRAM

// For FBO.
const int fboWidth = 640;
const int fboHeight = 480;
GLuint fboHandle;

// For Shadowmap.
const int shadowMapWidth = fboWidth;
const int shadowMapHeight = fboHeight;

glm::mat4 shadowMatrix;  // Transforms point in world coordinates to shadowmap coordinates.

// Set up texture maps from image files.
static void SetUpTextureMapsFromFiles(void)
{
    // REFER TO ASSIGNMENT 1
}


// Set up FBO and attach shadowmap to it.
static void SetUpShadowMapAndFBO(void)
{
    const GLfloat texBorder[] = { 1.0f, 0.0f, 0.0f, 0.0f }; // Fill in correct border values.
    
    // Shadowmap texture
    glActiveTexture(GL_TEXTURE0);// Bind shadow map to texture unit 0
    GLuint depthTex;
    glGenTextures(1, &depthTex);
    glBindTexture(GL_TEXTURE_2D, depthTex);
    glTexImage2D(GL_TEXTURE_2D, 0, GL_DEPTH_COMPONENT32F, shadowMapWidth, shadowMapHeight, 0, GL_DEPTH_COMPONENT, GL_FLOAT, NULL);

    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MAG_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_MIN_FILTER, GL_LINEAR);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_S, GL_CLAMP_TO_BORDER);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_WRAP_T, GL_CLAMP_TO_BORDER);
    glTexParameterfv(GL_TEXTURE_2D, GL_TEXTURE_BORDER_COLOR, texBorder);

    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_COMPARE_MODE, GL_COMPARE_REF_TO_TEXTURE);
    glTexParameteri(GL_TEXTURE_2D, GL_TEXTURE_COMPARE_FUNC, GL_LEQUAL);

    // Create and setup the FBO
    glGenFramebuffers(1, &fboHandle);
    glBindFramebuffer(GL_FRAMEBUFFER, fboHandle);
    glFramebufferTexture2D(GL_FRAMEBUFFER, GL_DEPTH_ATTACHMENT, GL_TEXTURE_2D, depthTex, 0);

    GLenum drawBuffers[] = { GL_NONE };
    glDrawBuffers(1, drawBuffers);

    glBindFramebuffer(GL_FRAMEBUFFER, 0);
}

// Compute the light source 3D position from its direction and distance
// from its "look-at" point
static void ComputeLightPosition(void)
{
    glm::mat4 xformMat = glm::mat4(1.0f);
    xformMat = glm::translate(xformMat, lightLookAt);
    xformMat = glm::rotate(xformMat, glm::radians(lightLongitude), glm::vec3(0.0f, 1.0f, 0.0f));
    xformMat = glm::rotate(xformMat, glm::radians(lightLatitude), glm::vec3(0.0f, 0.0f, 1.0f));
    lightPosition = xformMat * glm::vec4(lightDist, 0.0f, 0.0f, 1.0f);
}

// Draw the 3D objects.
static void RenderObjects( const glm::mat4 &viewMat, const glm::mat4 &projMat )
{
    {   // Draw the teapot.
        glm::mat4 modelMat = glm::mat4(1.0f);
        modelMat = glm::translate(modelMat, glm::vec3(-0.5f, 0.0f, 2.0f));
        modelMat = glm::scale(modelMat, glm::vec3(0.8f, 0.8f, 0.8f));
        modelMat = glm::rotate(modelMat, glm::radians(150.0f), glm::vec3(0.0f, 1.0f, 0.0f));
        modelMat = glm::rotate(modelMat, glm::radians(-90.0f), glm::vec3(1.0f, 0.0f, 0.0f));

        glm::mat4 modelViewMat = viewMat * modelMat;
        glm::mat4 modelViewProjMat = projMat * modelViewMat;
        glm::mat3 normalMat = glm::transpose(glm::inverse(glm::mat3(modelViewMat)));

        objModel[3]->render();
    }
}

// Draw the shadowmap.
static void RenderShadowMap(void)
{
    // Bind to shadowmap's FBO.
    glBindFramebuffer(GL_FRAMEBUFFER, fboHandle);
    glViewport(0, 0, fboWidth, fboHeight); // Viewport for the texture.
    glClear(GL_DEPTH_BUFFER_BIT);

    // Perspective projection matrix.
    glm::mat4 projMat = glm::perspective(glm::radians(lightVerticalFOV),
                                         (float)fboWidth / fboHeight, 2.0f, 30.0f);
    // View transformation matrix.
    glm::mat4 viewMat = glm::lookAt(lightPosition, lightLookAt, lightUpVector);

    shaderProg.setUniform("RenderShadowMapMode", true);

    // * Render the scene into the shadowmap.
    RenderObjects(viewMat, projMat);

    // * Compute shadowMatrix
    // B is like this cause opengl is column-major order.
    glm::mat4 B = glm::mat4(0.5, 0.0, 0.0, 0.0,
                            0.0, 0.5, 0.0, 0.0,
                            0.0, 0.0, 0.5, 0.0,
                            0.5, 0.5, 0.5, 1.0);

    shadowMatrix = B * projMat * viewMat;
    shaderProg.setUniform("ShadowMatrix", shadowMatrix);
}

static void MyDrawFunc(void)
{
    // Render shadowmap to FBO.
    RenderShadowMap();

    // Render to default framebuffer.

    // Unbind texture's FBO (back to default FB).
    glBindFramebuffer(GL_FRAMEBUFFER, 0);
    glViewport(0, 0, winWidth, winHeight); // Viewport for main window.

    glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);

    // Set up View and Projection matrices, and draw the scene with shadows.
    // REFER TO ASSIGNMENT 1
}
```

```glsl
// VERTEX SHADER
void main()
{
    if ( !RenderShadowMapMode ) {
        wcPosition = vec3( ModelMatrix * vPosition );
        ecPosition = vec3( ModelViewMatrix * vPosition );
        ecNormal = normalize( NormalMatrix * vNormal );
        texCoord = vTexCoord;
    }
    gl_Position = ModelViewProjMatrix * vPosition;
}
```

```glsl
// FRAGMENT SHADER
//   true  -- rendering the shadow map, or
//   false -- using the shadow map to render shadows.
uniform bool RenderShadowMapMode;

uniform mat4 ShadowMatrix;        // For transforming world-space point
                                  //   to shadow-map space.

uniform sampler2DShadow ShadowMap;  // Shadow map.
uniform sampler2D ProjectorImage;   // Image projected by projector.

// Draws the scene with projector's projection and shadows.
void DrawSceneWithProjection()
{
    // * Calculate the shadowmap coordinates of this fragment.
    vec4 ShadowCoord = ShadowMatrix * vec4(wcPosition, 1.0);
    ShadowCoord = vec4(ShadowCoord.xyz / ShadowCoord.w, 1.0); // Need to divide by w (perspective divide? not sure).
    ShadowCoord.z -= 0.001; // Offset to avoid shadow acne

    // * Read from ProjectorImage.
    vec3 texColor = texture(ProjectorImage, ShadowCoord.st).rgb;
    
    // * Use ShadowMap to determine how much the fragment is being
    //   shadowed (shadowFact). Must use PCF as shown in Lecture Topic 6.
    float shadowFact = 0.0;

    shadowFact += textureProjOffset(ShadowMap, ShadowCoord, ivec2(-1, -1));
    shadowFact += textureProjOffset(ShadowMap, ShadowCoord, ivec2(-1, 1));
    shadowFact += textureProjOffset(ShadowMap, ShadowCoord, ivec2(1, 1));
    shadowFact += textureProjOffset(ShadowMap, ShadowCoord, ivec2(1, -1));

    shadowFact *= 0.25;

    // * If a fragment is outside the FOV of the projector, it is
    //   considered in shadow.

    // Must do this, else we draw the texture onto parts that are outside the area of the projector.
    if (ShadowCoord.x < 0.0 || ShadowCoord.x > 1.0 || ShadowCoord.y < 0.0 || ShadowCoord.y > 1.0) {
        shadowFact = 0.0;
    }
   
    // * Compute lighting using projector's position as the light source
    //   position. Use Phong lighting model.

    float N_dot_L;
    float R_dot_V_pow_n;
    PhongLighting(N_dot_L, R_dot_V_pow_n);
   
    // * Use the color retrieved from ProjectorImage as both the
    //   diffuse coefficient and specular coefficient of the light source
    //   for lighting the fragment.
   
    vec3 diffuseColor = texColor * MatlDiffuse * N_dot_L;
    vec3 specularColor = texColor * MatlSpecular * R_dot_V_pow_n;

    // * The light's ambient coefficient is LightAmbient (uniform variable).
    vec3 ambientColor = LightAmbient * MatlAmbient;

    FragColor = vec4( ambientColor + shadowFact * (diffuseColor + specularColor), 1.0 );
}

// Draws the scene's depth to the shadowmap.
void DrawShadowMap()
{
    // Do nothing; fragment depth will be written automatically.
}

void main()
{
    if ( RenderShadowMapMode )
        DrawShadowMap();
    else
        DrawSceneWithProjection();

    // Use the following line to disable Early Z Testing, which may
    // mess up the shadowmap and/or depth comparison on some systems.
    gl_FragDepth = gl_FragCoord.z;
}
```
