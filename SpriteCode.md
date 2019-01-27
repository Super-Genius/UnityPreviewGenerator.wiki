### SpriteCode Details

This class is setup to enable runtime sprite generation from 3D Model.  The class script is added to a GameObject and is the link between the runtime generator and the Sprite Renderer class

``` C#
public class SpriteRenderTexture : MonoBehaviour
{
    private SpriteRenderer _spriteRenderer;
    private PreviewGeneratorComponent _previewGeneratorComponent;
    private Texture2D _curTexture = null;
    private GameObject _curGameObject;
```
**_spriteRenderer** is the sprite component that is required and does the rendering of the sprite with RenderTexture attached.<br />

**_previewGenereratorComponent** is the preview generator component that takes a 3D model with optional background and Postprocessing to render a texture to be used for the sprite.<br />

**_curTexture** is the current rendered texture from the Preview Generator Component<br />

**_curGameObject** is the target object to render for the sprite <br />
