# 图片来源 · Credits

站内全部照片来自 [Pexels](https://www.pexels.com/)，按其 [Pexels License](https://www.pexels.com/license/) 使用：可免费用于商业与非商业项目，无需署名（此处仍逐张记录，便于替换与核对）。

文件都在 `assets/` 下，已裁剪为 4:3、压缩到 900×675（牛体照为 1600 px 宽）。

| 用途 | 文件 | 原图 | 标题 | 摄影者 |
|---|---|---|---|---|
| 牛体（首页图版） | `assets/cow.jpg` | [19172255](https://www.pexels.com/photo/19172255/) | Cow on a Meadow | Alexandra Irimia |
| 卤牛头肉 | `assets/dishes/face.jpg` | [29390889](https://www.pexels.com/photo/29390889/) | Delicious Roasted Meat Slices on Ceramic Plate | 未记录 |
| 蒙古馅饼 | `assets/dishes/pie.jpg` | [28902899](https://www.pexels.com/photo/28902899/) | Crispy Empanadas with Dipping Sauces on Plate | pedro furtado |
| 铜锅涮肉 | `assets/dishes/hotpot.jpg` | [37735951](https://www.pexels.com/photo/37735951/) | Chopsticks Lifting Slice of Beef from Hot Pot | 未记录 |
| 草原煎牛排 | `assets/dishes/steak.jpg` | [6542794](https://www.pexels.com/photo/6542794/) | Tasty roasted steak cut on plate | 未记录 |
| 炭烤牛肋排 | `assets/dishes/ribs.jpg` | [31927206](https://www.pexels.com/photo/31927206/) | Juicy grilled beef ribs on a barbecue | Michael Mwase |
| 土豆炖牛肉 | `assets/dishes/stew.jpg` | [30635686](https://www.pexels.com/photo/30635686/) | Savory Brazilian Beef Stew with Potatoes | IARA MELO |
| 风干牛肉干 | `assets/dishes/borts.jpg` | [16571598](https://www.pexels.com/photo/16571598/) | Spoon of Spice next to Raw Meat on a Cutting Board | Зорина Зуб |
| 酱牛肉 | `assets/dishes/braise.jpg` | [20943983](https://www.pexels.com/photo/20943983/) | Close up of a Meal | Change C.C |
| 牛尾汤 | `assets/dishes/tailstew.jpg` | [37048884](https://www.pexels.com/photo/37048884/) | Indonesian Oxtail Soup with Vegetables | 未记录 |
| 蒙古奶茶 | `assets/dishes/milk.jpg` | [5946614](https://www.pexels.com/photo/5946614/) | Cup of milk tea on table | 未记录 |
| 奶豆腐 | `assets/dishes/curd.jpg` | [34636900](https://www.pexels.com/photo/34636900/) | Fresh Mediterranean Salad in White Bowl | 未记录 |
| 奶皮子 | `assets/dishes/naipi.jpg` | [34056579](https://www.pexels.com/photo/34056579/) | Overflowing Milk in Golden Pot on Stove | ViAn Photography |
| 蒙古酸奶 | `assets/dishes/tarag.jpg` | [10809259](https://www.pexels.com/photo/10809259/) | White Ceramic Bowl filled with Yogurt | 未记录 |
| 乌日莫 | `assets/dishes/wurimo.jpg` | [37336699](https://www.pexels.com/photo/37336699/) | Turkish Clotted Cream with Honey and Pistachio | 未记录 |
| 黄油 | `assets/dishes/shartos.jpg` | [7966386](https://www.pexels.com/photo/7966386/) | Butter on a Wooden Plate | Felicity Tai |
| 牛杂汤 | `assets/dishes/tripe.jpg` | [32977251](https://www.pexels.com/photo/32977251/) | Delicious Bowl of Spicy Noodle Soup with Herbs | 未记录 |
| 牛骨汤 | `assets/dishes/bonesoup.jpg` | [1247675](https://www.pexels.com/photo/1247675/) | Soap On White Ceramic Bowl | 未记录 |
| 酱焖牛蹄筋 | `assets/dishes/tendon.jpg` | [37784136](https://www.pexels.com/photo/37784136/) | Savory Braised Beef in Stainless Steel Bowl | 未记录 |

## 说明

- **牛体照**：草地上站着的黑白花牛，侧前 3/4 视角；页面上覆盖了 10 个编号热区（贴合牛身轮廓的分区路径 + 编号标记），坐标写在 `index.html` 的 `CUTS[].p` 与 `CUTS[].mk` 里，单位是 SVG viewBox 的 1000×620。
- **成菜照**：多为同类做法的示意照片，不是草原实拍。原图标题显示其中几张来自别的菜系（例如 30635686 是巴西炖牛肉、37048884 是印尼牛尾汤、34636900 是地中海沙拉、37336699 是土耳其 kaymak 凝脂奶油、34056579 是炉上溢锅的鲜奶、10809259 是土耳其酸奶）。要换成实拍，把同名文件覆盖为 4:3 的 JPG 即可，代码不用动。
- **工序插画**：仍是站内手写的 SVG（`index.html` 里的 `scene*`/`fx*` 一带），不属于本条授权范围。
