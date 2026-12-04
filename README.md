# meui-render

The renderer-neutral `graphics.Device` adapter and device factory for MeUI.

```go
import "github.com/sixnineone/meui-render"

dev := render.New(width, height)
```

`render.New` selects the linked backend through
`graphics.RegisterDeviceFactory`. It bridges core's `graphics` types (Paint,
Image, Path, fonts, blur, offscreen) to:

- **`meui-render-gl`** — OpenGL/GLES (`glrender`), used by `meui-gl`;
- **`meui-render-sdlgpu`** — SDL3 GPU (Vulkan, Metal, D3D12), used directly by
  GPU applications.

Core and widgets never import a renderer. `meui-gl` is the SDL3
window/input/platform adapter for the GL path; `meui-sdl` owns the window and
input itself.

MIT.
