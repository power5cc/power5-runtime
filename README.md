# power5.js

The runtime for [p5.js](https://p5js.org) sketches made in [power5.cc](https://power5.cc). It loads a project's sound patches, interfaces and scenes, so the sketch runs on any web server.

## Add it to a page

Load it after p5.js and the other libraries, and before your sketch:

```html
<script src="https://cdn.jsdelivr.net/npm/p5@2.3.4/lib/p5.js"></script>
<script src="https://cdn.jsdelivr.net/npm/p5.sound@0.4.2/dist/p5.sound.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/matter-js@0.20.0/build/matter.min.js"></script>
<script src="https://cdn.jsdelivr.net/gh/dstein-art/gameObjects@0.2.3/gameobjects.min.js"></script>
<script src="https://cdn.jsdelivr.net/gh/power5cc/power5-runtime@0.1.0/power5.min.js"></script>
<script src="sketch.js"></script>
```

- Patches with sound need p5.sound.
- Scenes need Matter.js and [GameObjects](https://gameobjects.org).
- Interfaces that use ProControls controls need [ProControls](https://github.com/dstein-art/proControls4p5js).

Keep the version number in the address, so a later release can't change how your sketch runs.

## Use it in a sketch

```js
let synth, controls;

function setup() {
  createCanvas(640, 360);
  synth = loadPatch('synth');              // patches/synth.patch.json
  controls = loadInterface('controls');    // interfaces/controls.interface.json
  loadScene('level1');                     // scenes/level1.scene.json
}
```

The files are read from those folders, so the page has to come from a web server. To try it on your own computer, run `python3 -m http.server` in the project's folder and open the address it prints.

### Patches

`loadPatch(name)` starts the nodes in a patch file. Nodes, controls and triggers are there by name:

```js
synth.pitch = 300;                    // set a control
synth.play();                         // fire a trigger
synth.osc1;                           // a node
synth.on('beat', (value, node) => {}); // each time the node called beat fires
```

Also: `set()`, `get()`, `values`, `off()`, `once()` and `destroy()`. The names `pitch`, `play`, `osc1` and `beat` are examples: use the ones in your patch.

### Interfaces

`loadInterface(name)` puts the interface's inputs over the canvas. Controls are there by name. Also: `get()`, `set()`, `values`, `on()`, `off()`, `once()`, `onChange()`, `onRelease()`, `show()`, `hide()`, `remove()` and `destroy()`.

### Files from another server

`loadPatch()` and `loadScene()` also take a full `https://` address. They then return a Promise, and the other server has to allow CORS:

```js
async function setup() {
  createCanvas(640, 360);
  synth = await loadPatch('https://example.org/synth.patch.json');
}
```

### Files already in the page

`Power5.files({ 'patches/synth.patch.json': text })` hands over a file's text, so it isn't read from its folder. The `power5-files.js` in an exported project does this.

## Factory sounds and pictures

Projects can use shared files from [power5-wavetables](https://github.com/power5cc/power5-wavetables) and [power5-sprites](https://github.com/power5cc/power5-sprites). Their names start with `factory:`.

```js
loadImage(Power5.asset('factory:sprites/basic-sprites/Things/Star.png'));
```

`Power5.factory()` gives a Promise of the list of all of them. To use your own copies, set the addresses before power5.js loads:

```html
<script>
  window.power5AssetBases = { wavetables: 'https://example.org/wavetables/', sprites: 'https://example.org/sprites/' };
</script>
```

## Add your own components

A script can add patch nodes, game objects and interface controls by listing their classes:

```js
(window.power5Libraries = window.power5Libraries || []).push({
  id: 'granulator', name: 'Granulator', version: '1.2.0',
  nodes: { Granular },        // patch nodes
  gameObjects: { Platform },  // classes that extend GameObject
  controls: { BigKnob },      // classes that extend ProControl
});
```

## License

MIT. See [LICENSE](LICENSE).
