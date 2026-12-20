# CIC-NA 3D logos / 三维标志

[简体中文](#使用方法) · [SVG & DXF](../README.md) · [License chooser / 选择许可证](https://programmedsoul.github.io/CIC-NA/)

Use the **full wordmark** wherever it fits. Use the **A icon** on small parts when the full name appears nearby, such as on the enclosure or packaging.

The filename gives the **height** of the lettering. The table lists the **width** of each model. All models are **1 mm thick**. Open a file and select **Download raw file** to save it.

| Height / 高度 | CIC-NA width / 完整标志宽度 | A icon width / 图标宽度 |
| --- | --- | --- |
| 5 mm | 24.72 mm · [STL](CIC-NA-5mm.stl) · [STEP](CIC-NA-5mm.step) | 5.39 mm · [STL](CIC-NA-icon-5mm.stl) · [STEP](CIC-NA-icon-5mm.step) |
| 12.5 mm | 61.80 mm · [STL](CIC-NA-12.5mm.stl) · [STEP](CIC-NA-12.5mm.step) | 13.48 mm · [STL](CIC-NA-icon-12.5mm.stl) · [STEP](CIC-NA-icon-12.5mm.step) |
| 20 mm | 98.89 mm · [STL](CIC-NA-20mm.stl) · [STEP](CIC-NA-20mm.step) | 21.56 mm · [STL](CIC-NA-icon-20mm.stl) · [STEP](CIC-NA-icon-20mm.step) |

## Add an STL in your slicer

1. Load your model and select it in the object list. For a **raised** logo, use **Add part → Load**. For an **engraved** logo, use **Add negative volume → Load** or the equivalent in your slicer.
2. Import the STL in millimeters. Keep the six pieces of the wordmark together so the spacing stays intact. If printed on their own, the letters and hyphen will be separate pieces.
3. Position the logo on a flat face, readable from outside. For **0.4 mm of relief** on a top face, sink **0.6 mm** of the original 1 mm part into the surface. For a **0.4 mm recess**, sink the negative volume **0.4 mm**. Check the remaining wall thickness.
4. Slice and inspect the layers. Check that the hyphen prints, the opening in the A stays clear and every raised letter touches the model. If details disappear at 5 mm, try the next size up.

## Use STEP in CAD

Import the STEP file and move all bodies together. Align the back of the logo with the target face and offset it into the part as above. Use **Union / Join** for raised lettering or **Difference / Cut** for engraving. For a flush two-color inlay, cut the recess and keep a copy of the intersecting volume as a separate body for the second color.

## When sharing

The logo identifies the license family. Include your [exact license identifier and terms](../../README.md#pick-a-license) in the listing, README or packaging. These logo files are covered by [CIC-NA-1.0](../../LICENSE). If your design uses a different variant, label the logo and your design separately.

## 使用方法

优先使用完整的 **CIC-NA** 标志。小零件空间有限时，可使用 **A 图标**，并在外壳或包装等位置标明全名。文件名中的尺寸是字高，表中列出的是宽度。所有模型厚度均为 **1 mm**。点击表中的文件链接，再选择 **Download raw file** 即可下载。

### 在切片软件中添加 STL

1. 载入自己的模型，在对象列表中选中它。做**凸字**时选择“添加部件 → 加载”，做**凹字**时选择“添加负体积 → 加载”。不同软件的菜单名称可能略有差异。
2. 按毫米导入 STL。完整标志由六个独立部分组成，请整体移动，保持字距。单独打印时，字母和连字符会分成六件。
3. 选择平面放置标志，从零件外侧确认文字方向。以顶面为例，原厚 **1 mm** 的标志下沉 **0.6 mm** 可得到 **0.4 mm** 的凸字。将负体积下沉 **0.4 mm** 可得到 **0.4 mm** 的凹字。注意剩余壁厚。
4. 切片后逐层预览，检查连字符是否保留、A 中间的孔是否清晰，以及每个凸字是否与零件相连。若 5 mm 版本丢失细节，可换大一号。

### 在 CAD 中使用 STEP

导入 STEP 后，将所有实体一起移动。把标志背面与目标平面对齐，按上述方法下沉。凸字用**布尔并集**，凹字用**布尔差集**。制作齐平的双色嵌字时，先保留一份标志与零件的相交部分，再切出凹槽，将保留的实体分配给第二种颜色。

### 发布作品

标志只代表许可系列。请在发布页面、说明文件或包装上写明[具体许可编号](../../README.zh-CN.md#选择许可证)，并附上条款全文或链接。标志文件采用 [CIC-NA-1.0](../../LICENSE)。如果自己的设计采用其他版本，请分别注明两者的许可。
