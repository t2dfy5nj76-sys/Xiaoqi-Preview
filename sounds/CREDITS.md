# 小栖学习空间 · 录音署名和许可

以下署名随 `sounds/` 离线包及含声音的演示一起提供。每行链接指向 Freesound 原作品，末尾列出本次取用的音频版本。录音许可与房间代码、模型各自独立。

## [CC BY 4.0 国际署名许可](https://creativecommons.org/licenses/by/4.0/)

允许复制、改编和商用。再分发请保留作者、作品来源、许可链接与改动说明，不暗示作者认可本项目，不附加限制他人行使许可的条款或技术措施。

| 音轨 | 原作品 | 作者 | 取用版本 |
| --- | --- | --- | --- |
| 窗雨 rain | [Rain on Windows, Interior, A](https://freesound.org/people/InspectorJ/sounds/346642/) | InspectorJ ([www.jshaw.co.uk](https://www.jshaw.co.uk/)) | A · rain-on-window.mp3 |
| 键盘 keys | [Mechanical Keyboard Typing](https://freesound.org/people/GeorgeHopkins/sounds/537244/) | GeorgeHopkins | A · typing.mp3 |
| 翻书 page | [Very Old Book Page Turns;cracking](https://freesound.org/people/Australopithecusman/sounds/388947/) | Australopithecusman | A · books.mp3 |
| 海浪 sea | [North Sea](https://freesound.org/people/Soarer/sounds/13793/) | Soarer | A · waves.mp3 |

## [CC0 1.0 通用公共领域贡献](https://creativecommons.org/publicdomain/zero/1.0/)

允许复制、改编和商用，无署名要求。这里保留录音和编辑者信息，便于追溯。

| 音轨 | 原作品 | 作者 | 取用版本 |
| --- | --- | --- | --- |
| 远雷 thunder | [Heavy Thunder Strike](https://freesound.org/people/BlueDelta/sounds/446753/) | BlueDelta | A · thunderstorm.mp3 |
| 壁炉 fire | [Fireplace](https://freesound.org/people/inchadney/sounds/132534/) | inchadney | A · fire.mp3 |
| 咖啡馆 cafe | [Coffee shop ambience](https://freesound.org/people/waweee/sounds/370973/) | waweee | A · coffee-shop.mp3 |
| 夜虫 crickets | [Ambience Night Field Cricket 01](https://freesound.org/people/sengjinn/sounds/175020/) | sengjinn | A · crickets-at-night.mp3 |
| 鸟鸣 birds | [Birds](https://freesound.org/people/kvgarlic/sounds/156826/) | kvgarlic，Porrumentzio 编辑 | B · birds.ogg |
| 微风 wind | [Wind](https://freesound.org/people/felix.blume/sounds/217506/) | felix.blume，Porrumentzio 编辑 | B · wind.ogg |
| 河流 river | [Stream](https://freesound.org/people/gluckose/sounds/333987/) | gluckose | B · stream.ogg |
| 树叶 leaves | [Leaves](https://freesound.org/people/Stek59/sounds/457318/) | Stek59，Mateus Felipe 编辑 | C · leaves.ogg |
| 城市 city | [City Brussels Street Morning](https://freesound.org/people/keng-wai-chane-chick-te/sounds/448378/) | keng-wai-chane-chick-te | D · 448378__keng-wai-chane-chick-te__city-brussels-street-morning.mp3 |

## 版本与改动

- A [ambient-sounds-web-components 录音清单](https://github.com/rivea0/ambient-sounds-web-components/blob/80ef8513644b1fffe1367ea9cd764ac2064f6d0f/README.md) 的 `src/assets/同名目录/`。
- B [Blanket 录音清单](https://github.com/rafaelmardojai/blanket/blob/89a0c289efc2fb3a6c0f302166011fb90798211e/SOUNDS_LICENSING.md) 的 `data/resources/sounds/`。
- C [Noisekun 录音清单](https://github.com/mateusfg7/Noisekun/blob/7e2403ad3d90944d5ba92edd51c0e5d35c838f0b/README.md) 的 `.github/assets/sounds/`。
- D [Noixer 录音清单](https://github.com/abetusk/noixer/blob/24919a4b33e3604516482832d983e2b1770ef402/README.md) 的 `assets/`。

本项目用 [pack-sounds.cjs](../tools/pack-sounds.cjs) 截取片段、滤波、转单声道、调整响度、软限幅并编码为 Opus，存入同名 JS。播放时对连续音交叉淡化，对偶发音切片、变速并调整包络，按设置处理空间声像、淡出和混音。试听及演示为应用输出的节选。

写字、钟摆、风扇、空调、白噪音、粉红噪音、棕色噪音和助眠呼吸声由 [soundscape.js](../src/soundscape.js) 本地合成。