![](https://cdn.thenewstack.io/media/2026/12/38eb40bc-screenshot-2026-12-09-at-10.53.18-1024x573.png)

**Building 3D for the browser means working inside tight limits.** On our latest project, four of them came up again and again.

The first is download size. Every texture adds to it.

The second: draw calls. Each material can add another one.

Third? GPU memory. Textures take up video memory, and the way they load can stall rendering. A PNG texture, for example, blocks the render thread while it loads.

> A technique that runs fine on a desktop can cost too much on mobile.

And fourth is the cost of each frame on a phone. A technique that runs fine on a desktop can cost too much on mobile.

These limits trade against each other. Shadows are a good example: Baking them saves rendering work but means either huge or blurry textures. Cascaded shadow maps avoid the textures but slow down mobile.

> WebGPU gave us new tools to work with, including compute shaders and high dynamic range (HDR), but it didn’t remove the limits.

WebGPU gave us new tools to work with, including compute shaders and high dynamic range (HDR), but it didn’t remove the limits. We still had to fit the whole game into a small download that runs well on a phone.

## A skatepark around a live globe

Every year during Black Friday Cyber Monday (BFCM), Shopify runs a live globe featuring real-time merchant sales from around the world. For 2026, we put our globe inside a skatepark and [built a multiplayer skateboarding game](https://shopify.engineering/bfcm-skate-game) around it.

The globe tracked Shopify merchants selling [$18.1 billion](https://www.shopify.com/news/bfcm-data-2026) to more than 94 million shoppers over the weekend, up 24% from last year. Its dashboard showed sales, orders, and items per minute, along with unique shoppers and a count of merchants having their best sales day. On Black Friday, 95% of orders appeared on the globe within 2.2 seconds of the sale. Over the weekend, more than 25,500 merchants made their first sale and more than 127,600 had their best sales day ever.

The globe is great. But the skate game was the real labor of love this year. The game runs in the browser at 4K and 120 frames per second. It’s under 20 MB and supports mobile. It took three months to build, and we made every 3D asset by hand.

The base is three.js with React Three Fiber (r3f) v10 alpha, so the whole thing is a React app. It runs on the new WebGPU renderer. Rapier handles physics, with a capsule as the collider.

[](https://cdn.thenewstack.io/media/2026/12/65a3f248-d98611e47dba4615b4adb6017643c4b0.mp4)

## Keeping draw calls low

To keep draw calls low, we use a single uber shader with procedural patterns: checkerboards, wood, concrete, etc. It supports layers of grain and splotches for detail. We author these materials in Blender with a custom plugin. Many surfaces have no UVs and use triplanar mapping.

Brennan Letkeman handmade more than 300 versions of the level. The final one is under 500,000 triangles and is mostly one giant merged mesh, with no levels of detail (LODs).

Marlon Epes modeled and animated the characters. To keep draw calls down, we merge each skater’s head, top, bottom, and shoes into a single skinned mesh on the fly, which takes about 0.15 milliseconds. The billboards around the park that show Shopify’s Black Friday data all share one shader and use no render textures.

## Keeping the download small

There are hardly any textures in the game, which keeps the download small. The few we have use KTX2 compression to prevent hitches on load and to lower VRAM usage. Where loading a PNG texture blocks the render thread, KTX2 does not.

[](https://cdn.thenewstack.io/media/2026/12/6501c2d4-4fe2f0c1f31e469985e8bd1276d0505a.mp4)

## Shadows on a phone budget

Every asset gets a simplified toon shader. For a hand-drawn look, an outline pass adds thickness and a subtle, uneven wobble. The ink fades out in the distance so faraway details don’t turn into noise, and SMAA smooths jagged edges.

[](https://cdn.thenewstack.io/media/2026/12/3bddf693-e6ce22afd48440849146a7ca3c5c68b5.mp4)

Hard shadows sell the toon look. But baking meant huge or blurry textures, and cascaded shadow maps were too costly for mobile.

So we built Virtual Shadow Mapping. The world is split into a huge virtual grid of tiny tiles. WebGPU compute shaders inspect what the camera sees, render only the newly visible tiles on demand, and cache them on the GPU. It preserves a high level of detail and costs 0.1 milliseconds on desktop and 1 millisecond on mobile.

## Getting the feel right

We worked closely with skate physics pro KevKev to get the feel right, and we wanted the controls as intuitive as possible: WASD to move, Space to jump. For the best flow, the game predicts your trajectory so you land on the optimal spot, and it plays tricks automatically.

Characters use inverse kinematics to add more life to their animations. Leaning left and right and crouching are layered onto the base animations procedurally, which makes a big difference to how the game feels.

[](https://cdn.thenewstack.io/media/2026/12/d8a4ac6a-9c5b6e4f02364c95a51e5a0fc18b915e.mp4)

Vertex shaders simulate wind moving through clothes and leaves, and they make ropes sway when you grind them. That work is Diego Macario Bello’s.

HDR, one benefit of WebGPU, gave us a brighter sun, more glow, and arcs that stand out on the dashboard. A post-processing effect carries players back to the dashboard, and Andy Thelander did the design work. The custom soundtrack comes from J3N2000.

## Real phones, with agents in the loop

My favorite part of the project was how we optimized it. We kept multiple phones hooked up and benchmarking at all times. Agents ran on a loop to find shaders we could trim or combine while keeping memory low.

![](https://cdn.thenewstack.io/media/2026/12/52cef073-bfcm-2026-phone-benchmarking-1-1024x1024.webp)

## Multiplayer over WebTransport

Player positions go to a relay server over the new WebTransport API. Sending UDP packets seemed better for a fast-paced skate game.

We added country flags at the last minute, and players have joined from more than 170 countries! Private rooms let friends skate together. Tricks earn points, and players work through eight quests and eight challenges, like collecting the letters B-F-C-M or delivering a package.

## Techniques you can reuse

If you’re building 3D for the browser, here’s what we did:

* Keep draw calls low. We used one uber shader for surfaces, one merged mesh for most of the level, one skinned mesh per character, and one shared shader for every billboard.
* Use few textures, and compress the ones you keep. KTX2 prevents hitches on load and lowers VRAM usage.
* Try WebGPU compute shaders for shadows. Virtual Shadow Mapping costs 0.1 milliseconds on desktop and 1 millisecond on mobile.
* Benchmark on real devices the whole time, with agents constantly looking for things to optimize.

## See you in the park 🛹

Try the skatepark at [bfcm.shop/skate](https://bfcm.shop/skate). Open it on your phone and skate a few laps. My [full build thread on X](https://x.com/pushmatrix/status/2128134410180448618) has videos of each technique. For the dashboard details and more videos, read [our behind-the-scenes post](https://shopify.engineering/bfcm-skate-game) on the Shopify Engineering blog. If you want to work on problems like this, [Shopify is hiring](https://www.shopify.com/careers).

The post [How Shopify fit a multiplayer 3D game into a 20 MB browser download](https://thenewstack.io/shopify-webgpu-skateboarding-game/) appeared first on [The New Stack](https://thenewstack.io).