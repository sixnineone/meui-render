# meui-render

The renderer-backed `graphics.Device` adapter for MeUI.

```go
import "github.com/sixnineone/meui-render"

dev := render.New(width, height)
```

It bridges core's renderer-neutral `graphics` seam to `mobilegles`: Paint, Image,
Path, fonts, blur and offscreen rendering. `init` installs `render.New` through
`graphics.RegisterDeviceFactory`, so core code and widgets never import the
renderer.

`meui-gl` is the SDL window/platform adapter and depends on this package.
`mobilegles` remains the low-level GL/GLES renderer and window pump.

MIT.
