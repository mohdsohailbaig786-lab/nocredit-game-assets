# nocredit-game-assets

Yeh repo game dev ke liye free assets ka collection hai jin mein sirf woh material hai jis ka license **CC0 1.0 (public domain)** hai.

**Matlab:** in assets ko game, video ya kisi bhi project mein use karne ke liye credit dena zaroori nahi. Commercial use bhi allowed hai.

Har asset ki poori list, source aur asset page link [ASSETS.md](ASSETS.md) mein hai. License ki note [LICENSE.md](LICENSE.md) mein hai.

## Folders

- `textures/polyhaven/` - Poly Haven ke 18 texture sets (color, normal_gl, roughness). 1K JPG.
- `textures/ambientcg/` - ambientCG ke 12 texture sets (color, normal_gl, roughness). 1K JPG.
- `hdri/polyhaven/` - 6 HDRI environment files (.hdr), 1K resolution. Lighting aur sky ke liye.
- `models/polyhaven/` - 8 small 3D models (glTF format, 1K textures). Har model ke folder mein .gltf, .bin aur textures folder hai.
- `ASSETS.md` - sab assets ki list.
- `LICENSE.md` - license note aur sources.

## Game mein kaise use karein

- **Textures:** `color.jpg` ko base color / albedo map mein lagayein, `normal_gl.jpg` ko normal map mein, aur `roughness.jpg` ko roughness map mein. Ye OpenGL style normal map hai (Unity, Godot, three.js ke liye theek hai). Unreal mein DirectX style normal chahiye, woh is repo mein nahi hai.
- **HDRI (.hdr):** three.js mein RGBELoader se load karein. Godot, Unity ya Blender mein bhi environment/sky texture ke tor par load ho sakti hai.
- **3D models (glTF):** three.js mein GLTFLoader, Godot mein direct import, Unity mein UnityGLTF plugin se import karein. `.gltf` file ke saath `.bin` aur `textures` folder ko same jagah rakhein, warna models ke textures load nahi honge.
- Har asset ko project mein rakhne se pehle ek nazar ASSETS.md par daal lein, taake pata rahe kon sa asset kahan se aaya.

## Note

- Is repo mein koi CC BY, NC, ND, SA ya GPL wala asset nahi hai.
- Pixabay ke assets is repo mein nahi hain, kyunki unka license standalone redistribution ki ijazat nahi deta.
- Credit ki zaroorat nahi hai, lekin agar aap chahein to sources ka zikr kar sakte hain.
