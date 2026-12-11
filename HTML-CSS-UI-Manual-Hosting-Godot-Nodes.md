In this tutorial you will put two ordinary Godot nodes inside an HTML page: a `SubViewportContainer` showing a turning 3D model, and a `TextureRect` with a minimap.

You will learn:

- what `<godot-slot>` is, and how a `Control` is matched to it;
- how to make a 3D preview that does not show the game's own world;
- how the page lays out and moves the Control for you;
- what to watch out for when you add the Controls.

![A turning 3D torus in a character panel, and a minimap with a legend](images/html-ui/slots.png)

HTML is good at boxes, text and flow, and bad at a 3D model, a map or a video. `<godot-slot>` is the escape hatch: a box in the page that hosts a normal Godot `Control`. The page decides where the box is and how big, and the Control fills it.

## 1. The page

`slots/slots.html` has two slots. The page leaves them empty:

```html
<!DOCTYPE html>
<html>
<head>
	<meta charset="utf-8">
	<link rel="stylesheet" href="slots.css">
</head>
<body>
	<main class="screen">
		<section class="panel">
			<h2>Character</h2>
			<!-- A normal Godot Control will be placed here. It is named "preview" in the scene. -->
			<godot-slot name="preview" class="preview"></godot-slot>
			<p class="caption">A SubViewport, turning</p>
		</section>

		<aside class="panel side">
			<h2>Map</h2>
			<godot-slot name="minimap" class="minimap"></godot-slot>
			<ul class="legend">
				<li><span class="dot you"></span>You</li>
				<li><span class="dot goal"></span>Goal</li>
			</ul>
		</aside>
	</main>
</body>
</html>
```

`slots/slots.css`:

```css
html, body { height: 100%; margin: 0; font-family: sans-serif; color: #eaf0ff; background: linear-gradient(160deg, #0d1226, #1d2750); }
.screen { display: flex; gap: 1rem; padding: 1.5rem; }

.panel { padding: 1rem; background: #1a2036; border: 2px solid #36426e; border-radius: 0.75rem; }
.panel h2 { margin: 0 0 0.75rem; font-size: 1rem; }
.caption { margin: 0.5rem 0 0; font-size: 0.8rem; color: #8d9ac4; text-align: center; }

/* A slot is an ordinary box. Give it a size, and the Control fills it. */
godot-slot { display: block; }
.preview { width: 16rem; height: 18rem; border-radius: 0.5rem; background: #0b1024; }
.minimap { width: 9rem; height: 9rem; border: 3px solid #36426e; border-radius: 0.5rem; }

.side { align-self: flex-start; }
.legend { list-style: none; margin: 0.75rem 0 0; padding: 0; font-size: 0.85rem; color: #b8c3e6; }
.legend li { display: flex; align-items: center; gap: 0.5rem; margin-top: 0.25rem; }
.dot { width: 0.7rem; height: 0.7rem; border-radius: 50%; }
.dot.you { background: #ffb02e; }
.dot.goal { background: #22c55e; }
```

A slot is an ordinary box. Give it a size (`.preview` is 16 rem by 18 rem), a margin, a place in a flex row, or `display: none` to hide it. Backgrounds and borders on the slot itself draw below the Control, which makes the border on `.minimap` a good frame.

`godot-slot { display: block; }` is a good habit: a tag the page does not know is inline by default, and an inline box does not take a width and height.

## 2. The Controls

Add the Control as a **child of the `HtmlView`** and give it the same name as the slot: `<godot-slot name="preview">` hosts the node called `preview`. The view sizes it to the slot's content box and moves it with the page, scrolling and all.

You can add the children in the editor, in the scene tree under the `HtmlView`. This sample makes them in code, so everything is in one file. `slots/slots.gd`:

```gdscript
extends HtmlView

var _model: MeshInstance3D


func _ready() -> void:
	_add_preview()
	_add_minimap()


func _process(delta: float) -> void:
	_model.rotate_y(delta * 0.8)


# A 3D preview: a SubViewportContainer named like the slot, with its own little world inside.
func _add_preview() -> void:
	var container := SubViewportContainer.new()
	container.name = "preview"  # must match <godot-slot name="preview">
	container.stretch = true     # the SubViewport follows the slot's size
	container.z_index = 1         # keep it above the page's backgrounds (see the warning in the manual)

	var viewport := SubViewport.new()
	viewport.own_world_3d = true  # a world of its own, so the game's 3D scene never shows up here
	container.add_child(viewport)

	var camera := Camera3D.new()
	camera.position = Vector3(0, 0.4, 3.2)
	camera.rotation_degrees.x = -6
	var environment := Environment.new()
	environment.background_mode = Environment.BG_COLOR
	environment.background_color = Color("0b1024")
	environment.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
	environment.ambient_light_color = Color("8d9ac4")
	camera.environment = environment
	viewport.add_child(camera)

	var light := DirectionalLight3D.new()
	light.rotation_degrees = Vector3(-40, 35, 0)
	viewport.add_child(light)

	_model = MeshInstance3D.new()
	var mesh := TorusMesh.new()
	mesh.inner_radius = 0.45
	mesh.outer_radius = 0.95
	_model.mesh = mesh
	_model.rotation_degrees.x = 60
	var material := StandardMaterial3D.new()
	material.albedo_color = Color("ffb02e")
	material.metallic = 0.7
	material.roughness = 0.3
	_model.material_override = material
	viewport.add_child(_model)

	add_child(container)


# A minimap: any texture in a TextureRect named like the slot.
func _add_minimap() -> void:
	var image := Image.create(64, 64, false, Image.FORMAT_RGB8)
	image.fill(Color("14301f"))
	image.fill_rect(Rect2i(8, 40, 40, 6), Color("3b4b66"))   # a river
	image.fill_rect(Rect2i(30, 6, 6, 50), Color("3b4b66"))   # a road
	image.fill_rect(Rect2i(12, 12, 14, 12), Color("2a3560"))  # a lake
	image.fill_rect(Rect2i(26, 44, 5, 5), Color("ffb02e"))   # you
	image.fill_rect(Rect2i(48, 10, 5, 5), Color("22c55e"))   # the goal

	var map := TextureRect.new()
	map.name = "minimap"
	map.z_index = 1
	map.texture = ImageTexture.create_from_image(image)
	map.expand_mode = TextureRect.EXPAND_IGNORE_SIZE
	map.stretch_mode = TextureRect.STRETCH_SCALE
	map.texture_filter = CanvasItem.TEXTURE_FILTER_NEAREST
	add_child(map)
```

### The 3D preview

`SubViewportContainer` with `stretch = true` makes its `SubViewport` follow the size of the container, which the page has set. The important line is `own_world_3d = true`: the viewport gets a world of its own, so the preview shows the camera, the light and the torus you put in it, and never the game level behind the screen. In a real game the torus is your character model, and you would turn it with a drag.

### The minimap

A `TextureRect` is all a minimap needs. The sample draws a 64 by 64 image in code with `Image.fill_rect()` and uses `STRETCH_SCALE` with nearest filtering for crisp pixels. In your game it is the texture a `SubViewport` camera renders from above, or an imported image.

## Things to know

- A hidden slot hides its Control, and a slot with `display: none` takes no space.
- A child Control of the view that no slot names is hidden, and the output panel warns about it once. The view lays out the page, so a stray child would draw at (0, 0) over it.
- The Control draws above the page. Use `border-radius` and `overflow` on the slot for the frame only: they do not clip a Control.
- The box is the slot's **content** box. Padding and a border on the slot are outside the Control.
- Use it for what HTML is bad at: a `SubViewportContainer` with a 3D preview, a `TextureRect` minimap, a `GraphEdit`, a video player, a custom `_draw()` control.

> **Warning:** Add the Controls in `_ready()`, or as scene children, not later. The view positions its Controls when it lays the page out, and a Control that is added after the first layout keeps a size of zero until the next change that causes a layout (for example a class that changes a size). If you add one at run time, follow it with a change that makes the page lay out again.

> **Warning:** In this build the **first** child Control of an `HtmlView` draws under the page's backgrounds, where later children draw above them, so with a background behind it a lone preview would stay invisible. The sample sets `z_index = 1` on both Controls, which keeps them above the page. Leave it out and the first one disappears behind `.panel`.

## What you learned

- `<godot-slot name="x">` plus a child Control named `x` puts a Godot node in the page.
- The page sets the box; the Control fills it.
- `own_world_3d` keeps a 3D preview out of the game's world.

## See also

- [Scripting](HTML-CSS-UI-Scripting#godot-slot)
- [CSS Support](HTML-CSS-UI-CSS-Support#godot-slot)
- [Jam Cheatsheet](HTML-CSS-UI-Jam-Cheatsheet), snippet 6
- Class reference: [HtmlView](HTML-CSS-UI-Class-HtmlView)
- [Manual index](HTML-CSS-UI-Manual)
