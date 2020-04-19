```javascript
engine = BABYLON.Engine(canvas_html)

scene = BABYLON.Scene(engine)

camera = BABYLON.ArcRotateCamera(scene)
camera.attachControl(canvas_html)

pointLight = BABYLON.Pointlight(scene)

sphere = BABYLON.MeshBuilder.CreateSphere(scene)

engine.runRenderLoop(
    function() {
        scene.render();
    }
)

window.addEventListener(
    "resize",
    function() {
        engine.resize();
    }
);
```