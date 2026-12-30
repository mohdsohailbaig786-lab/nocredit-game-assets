# nocredit-game-assets

Yeh repo game dev ke liye free assets ka collection hai. Is mein sirf woh material hai jis ka license **CC0 1.0 (public domain)** hai.

**Matlab:** in assets ko game, video ya kisi bhi project mein use karne ke liye credit dena zaroori nahi. Commercial use bhi allowed hai.

Har asset ki poori list, source aur asset page link [ASSETS.md](ASSETS.md) mein hai. License ki note [LICENSE.md](LICENSE.md) mein hai.

## Kitna material hai

- Total assets: **429**
- Texture sets: **305** (Poly Haven 103, ambientCG 202). Har set mein color, normal aur roughness map hai, 1K JPG.
- HDRI (environment / sky): **46** files, 1K .hdr (Poly Haven)
- 3D models (glTF, 1K textures): **78** (Poly Haven)
- Total files: 1414, total size lagbhag 1.05 GB

## Folders

- `textures/polyhaven/` - Poly Haven ke texture sets (color.jpg, normal_gl.jpg, roughness.jpg). 1K JPG.
- `textures/ambientcg/` - ambientCG ke texture sets (color.jpg, normal_gl.jpg, roughness.jpg). 1K JPG.
- `hdri/polyhaven/` - HDRI environment files (.hdr), 1K resolution. Lighting aur sky ke liye.
- `models/polyhaven/` - small 3D models (glTF, 1K textures). Har model ke folder mein .gltf, .bin aur `textures` folder hai.
- `ASSETS.md` - sab assets ki list (source, page link, license, date).
- `LICENSE.md` - license note aur sources.

## Game mein kaise use karein

- **Textures:** `color.jpg` ko base color / albedo map mein lagayein, `normal_gl.jpg` ko normal map mein, aur `roughness.jpg` ko roughness map mein. Normal maps OpenGL style hain (Unity, Godot, three.js ke liye theek hai). Unreal mein DirectX style normal chahiye hota hai, woh is repo mein nahi hai.
- **HDRI (.hdr):** three.js mein RGBELoader se load karein. Godot, Unity ya Blender mein bhi environment/sky texture ke tor par load ho sakti hai.
- **3D models (glTF):** three.js mein GLTFLoader, Godot mein direct import, Unity mein glTF import plugin se import karein. `.gltf` file ke saath `.bin` aur `textures` folder ko same jagah rakhein, warna textures load nahi honge.
- Asset project mein rakhne se pehle ASSETS.md mein uska source dekh lein.

## Repo ko kaise lein

- Git se: `git clone https://github.com/mohdsohailbaig786-lab/nocredit-game-assets` (poora repo lagbhag 1 GB hai, isliye clone mein time lagega).
- Browser se: green **Code** button > **Download ZIP**. Phone par desktop site kholkar bhi yeh button mil jayega. ZIP bada hai, isliye slow connection par time lagega.

## Note

- Is repo mein koi CC BY, NC, ND, SA ya GPL wala asset nahi hai.
- Pixabay ke assets is repo mein nahi hain, kyunki unka license standalone redistribution ki ijazat nahi deta.
- Kenney aur OpenGameArt ke assets is repo mein nahi hain (abhi tak unka license ek ek page par verify nahi hua).
- Credit ki zaroorat nahi hai, lekin agar aap chahein to sources ka zikr kar sakte hain.
