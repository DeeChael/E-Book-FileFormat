# E-Book 文件格式 (.ebk)

`.ebk` 格式旨在定义一个严格且易于使用代码开发的电子书格式。

版本号：`1.0`。

## 定义

### .ebk 文件结构

`.ebk` 一般可以是做一个 zip 文件，但是里面的结构是固定的：

```
{filename}.ebk
	├ contents // 书籍的正文内容
	|	├ chapter01.json // 正文内容，假设为第一章，其语言会默认被当成 ebk.json 里设置的 original_language 对应的语言
	|	├ chapter01.zh_cn.json // 正文内容，假设为第一章，此为对应语言为“简体中文（中国大陆）”的第一章正文内容
	|	└ ...
	├ fonts // 所有引用的字体文件都应该放在这个文件夹中
	|	├ font01.ttf
	|	└ font02.otf
	├ images // 所有引用的图像都应该放在这个文件夹中
	|	├ covers // 解析器会从此目录内解析封面图片，格式必须为 PNG
	|	|	├ cover.jp_jp.png // 对应语言为“日语（日本）”的封面图片
	|	|	├ cover.zh_cn.png // 对应语言为“简体中文（中国大陆）”的封面图片
	|	|	└ ...
	|	├ backcovers // 可选目录，为书籍的背面图片，格式必须为 PNG
	|	|	├ backcover.jp_jp.png // 对应语言为“日语（日本）”的背面图片
	|	|	├ backcover.zh_cn.png // 对应语言为“简体中文（中国大陆）”的背面图片
	|	|	└ ...
	|	├ spines // 可选目录，为书籍的书脊图片，格式必须为 PNG
	|	|	├ spine.jp_jp.png // 对应语言为“日语（日本）”的书脊图片
	|	|	├ spine.zh_cn.png // 对应语言为“简体中文（中国大陆）”的书脊图片
	|	|	└ ...
	|	├ image01.png // PNG 格式图片，所有解析器必须支持
	|	├ image02.jpg // JPEG 格式图片，所有解析器必须支持
	|	├ image03.heic // HEIC 格式图片，不一定被所有的解析器支持
	|	├ image04.qoi // QOI 格式图片，所有解析器必须支持
	|	└ ...
	├ metadata // 书籍的元数据文件夹
	|	├ metadata.en_us.json // 对应语言为“英语（美国）”的元数据文件
	|	├ metadata.zh_cn.json // 对应语言为“简体中文（中国大陆）”的元数据文件
	|	└ ...
	├ styles // 风格定义
	|	├ style01.json // ebk 的原生风格文件为 json 格式
	|	└ ...
	├ toc // 目录定义
	|	├ toc.jp_jp.json // 对应语言为“日语（日本）”的目录定义文件
	|	├ toc.zh_cn.json // 对应语言为“简体中文（中国大陆）”的目录定义文件
	|	└ ...
	├ ebk.json // .ebk 格式文件的主要数据文件，里面的内容也为固定的
	└ mimetype // 本质是一个文本文件，里面是当前文件的 mimetype，为 application/e-book+zip
```

需要提醒的是，所有的有语言性质的文件名中都可以选填默认语言，比如 `toc.json` 会被默认为 `ebk.json` 里设置的原语言所对应的目录定义文件。

### ebk.json

在 `.ebk` 文件的根目录中需要放置一个 `ebk.json` 并在里面定义必要的数据来供阅读器使用：

```json
{
    // 必填，.ebk definition version 1.0 为 1，不应该手动修改这个值
    "ebkv": 1, 
    // 选填，发行日期，格式为 yyyy-MM-dd
    "publish_date": "2000-01-01", 
    // 选填，书籍的 ISBN 号
    "isbn": "", 
    // 必填，书籍原语言，元数据回退时会回退到原语言，且原语言的元数据文件必须被定义
    "original_language": "jp_jp", 
    // 选填，除了默认语言之外的其他支持语言
    "supported_languages": [ 
        "zh_cn",
        "en_us"
    ],
    // 选填，建议的阅读模式：从左向右阅读（l2r）、从右向左阅读（r2l）、条漫（scrolling）
    // 阅读器仅会当作参考，不一定强制使用此模式
    "suggested_reading_mode": "",
    // 选填，推荐的页面比例
    // 阅读器仅会当作参考，不一定强制使用此比例
    "suggested_ratio": {
        "width": 9,
        "height": 16
    },
    // 必填，阅读顺序，只填文件名，不填拓展名，阅读器会根据此顺序进行文件的渲染；此处的文件不一定要在目录中出现
    "navigations": [ 
        "chapter01",
        "chapter02"
    ]
}
```

### 章节内容定义

所有的章节内容都应该放在 `.ebk` 文件的 `contents/` 目录中。

章节内容有两种类型：小说（novel）、漫画（comic）。

小说又有两种子类型：自适应（adaptive）、固定（specified）。

#### 漫画类型

此类型的章节会默认一页一图。

```json
{
    // 当前章节类型为漫画
    "type": "comic",
    // 对于漫画类型，直接在 pages 里写引用的图片名称即可，所有图片都必须在 .ebk 文件的 images/ 目录中
    "pages": [
        "image01.png",
        "image02.jpg",
        // 部分特殊情况需要使用 JsonObject 进行更多操作
        {
            "type": "image",
            "content": "image03.heic",
            // 选填，跨页，如果这个为 true，当页与下一页会被当作跨页的两页
            // 左右滑动页面的时候可以做到悬停而不是松手后自动滑动到合适的页面
            // 如果下一页的图片也设置了 splash 参数，下一页的 splash 参数会被忽略
            "splash": true
        },
        "image04.qoi"
    ]
}
```

#### 小说类型（自适应）

自适应子类型的小说类型只定义了内容和样式，具体渲染由阅读器自行处理。

```json
{
    "type": "novel",
    "subtype": "adaptive",
    // 选填，当前章节的全局风格设置
    "styles": [
        // 直接填字符串是直接引用 styles/ 目录里对应名称的文件
        "style01.json", 
        // 填多个文件会按顺序先后覆盖样式（不重叠的样式会相互保留）
        "style02.json",
        // 使用 JSON 可以直接填风格的央视内容
        {
            "background-color": "#66ccff"
        }
    ],
    // 选填，文字方向，支持横向（horizontal）和书香（vertical），默认为横向
    "direction": "horizontal",
    // 选填，章节标题，会在最前面显示；不填就没有标题
    // - 字符串：就使用默认样式
    // - JsonObject： 可以使用图片/自定义风格字符串
    // - JsonArray：混合文本
    "title": {
        "type": "text",
        "content": "第一章 章节标题"
    },
    // 必填，内容
    "content": [
        // 可以直接使用字符串，将会使用默认的样式
        "一个字符串里的内容都会当作同一个自然段的内容。",
        "这里是第二个自然段",
        // 使用 JsonObject 用于添加图片/自定义风格字符串/特殊符号
        {
            "type": "text",
            "content": "第三自然段",
            // 选填，文本上面的小字注释
            // 里面的文本不支持 furigana/tips
            // - 字符串：会应用当前所标注的文本的风格
            // - JsonObject： 可以使用自定义风格字符串/特殊符号
            // - JsonArray：混合文本
            "furigana": {
                "type": "text",
                "content": "注释",
                // 选填，风格样式
                "styles": [...]
            },
            // 文本注释，会在当前文本最末尾处出现一个可以点击的小符号，点击后会出现一个弹窗显示小贴士
            // 里面的文本不支持 furigana/tips
            // - 字符串：会应用当前所标注的文本的风格
            // - JsonObject： 可以使用自定义风格字符串/特殊符号
            // - JsonArray：混合文本
            "tips": "注释：",
            // 可选的
            "styles": [
                // 也支持直接引用风格文件
                "style03.json",
                // 也支持自定义样式
                {
                    "text-color": "rgb(255, 232, 129)"
                }
            ]
        },
        // 图片
        {
            "type": "image",
            // 所有图片都必须在 .ebk 文件的 images/ 目录中
            "content": "image02.jpg"
        },
        // 使用类似 Emoji、文本一样的大小渲染图片
        {
            "type": "icon",
            "content": "image04.qoi"
        },
        // 使用 JsonArray 用于在一个自然段内混合添加样式，里面可以添加除了 image 以外的所有类型的内容，里面的所有内容都不会自动换行
        [
            "这是一个",
            {
                "type": "text",
                "content": "这一部分变红",
                "styles": [
                    {
                        "text-color": "#66ccff"
                    }
                ]
            },
            "然后",
            {
                "type": "text",
                "content": "这一部分有小字",
                "furigana": "小字是我"
            },
            "还有",
            // 使用类似 Emoji、文本一样的大小渲染图片
            {
                "type": "icon",
                "content": "image04.qoi"
            }
            "除此之外",
            {
                "type": "text",
                "content": "这个文本有小贴士",
                "tips": "我就是小贴士！"
            },
        	"然后就没了！"
        ]
    ]
}
```

#### 小说类型（固定）

固定子类型的小说类型用于实现更接近真实书籍的页面，在任何设备上同一页内容都是相同的。

```json
{
    "type": "novel",
    "subtype": "specified",
    // 必填，设置页面的长宽比例
    "ratio": {
        // 例：16 比 9 的长宽比
        "height": 16,
        "width": 9
    },
    // 必填，页面的空白边距
    // 也可以直接定义为 "margin": "5%"，会将四边的边距都设置为 5%
    "margin": {
        // 所有的边距值都需要使用百分比定义
        "top": "5%",
        "bottom": "5%",
        "left": "5%",
        "right": "5%"
    },
    // 对于固定子类型的小说类型，分页是提前定义好的，在任意设备上观看，页数永远一致
    "pages": [
        {
            // 对于固定子类型的小说类型，不支持风格
            "contents": [
                {
                    // 必填，内容类型
                    "type": "text",
                    "content": "xxx",
                    // 选填，文字方向，支持横向（horizontal）和书香（vertical），默认为横向
                    "direction": "horizontal",
                    // 必填，宽、高，阅读器会把文本拉伸填满这个区域
                    "width": "90%",
                    "height": "10%",
                    // 必填，位置，以文本框的左上角作为基点
                    "x": "5%",
                    "y": "5%",
                    // 以下均为可选内容,
                    // 颜色
                    "color": "",
                    // 字体
                    "font": ""
                },
                {
                    "type": "image",
                    "content": "image01.png",
                    // 必填，宽、高，阅读器会把文本拉伸填满这个区域
                    "width": "90%",
                    "height": "10%",
                    // 必填，位置，以文本框的左上角作为基点
                    "x": "5%",
                    "y": "15%",
                }
            ]
        },
        // 固定子类型的小说类型里也能直接把图片当作一页（会自动根据页面大小拉伸）
        {
            "type": "image",
            "content": "image03.heic",
            // 固定子类型的小说类型里图片也支持跨页，但如果下一页不是图片类型会被忽略
            "splash": true
        },
        {
            "type": "image",
            "content": "image04.qoi"
        }
    ]
}
```

### 元数据文件

```json
{
    // 必填，书名
    "title": "",
    // 选填，作者
    "authors": [
        "作者1",
        "作者2"
    ],
    // 选填，插画师
    "illustrators": [
        "插图师1",
        "插图师2"
    ],
    // 选填，译者
    "translators": [
        "译者1",
        "译者2"
    ],
    // 选填，出版社/文库
    "publisher": "XX 出版社",
    // 选填，小说属于系列
    "series": {
        // 必填，系列的名称
        "name": "",
        // 必填，编号，浮点数（适用于有的书有第 8.5 卷这样的情况）
        "order" 1.0
    },
    // 选填，简介
    "description": [
        "第一自然段",
        "第二自然段"
    ],
    // 选填，标签
    "tags": ["轻小说", "恋爱"]
}
```

### 风格文件

#### 数据类型

##### 颜色类型

支持两种：RGB 和十六进制，都以字符串形式填入。

```json
{
	// RGB 颜色使用展示
	"background-color": "rgb(255, 255, 255)",
    // 十六进制颜色使用展示
    "text-color": "#66ccff"
}
```

#### 文件参考

```json
{	
    // 设置页面的背景颜色，仅在全局风格设置的时候生效
    // 值为“颜色类型”
    "background-color": "",
    // 设置页面的背景图片，会自动拉伸到页面大小
    "background-image": "image01.png",
    // 设置文本的颜色
    // 值为“颜色类型”
    "text-color": "",
    // 文本的对齐：
    // - left：向左对齐（默认），对于设置为竖向显示的章节，对应为向上对齐
    // - right：向右对齐，对于设置为竖向显示的章节，对应为向下对齐
    // - center：居中对齐
    "text-align": "",
    // 文本字体的缩放，因为文本的字体大小由阅读器决定，对于需要调整字体大小的情况，只能通过设置文字的缩放来做到了，浮点数，为倍数
    "text-scale": 1.0,
    // 字重，支持："thin", "extra_light", "light", "regular", "medium", "semi_bold", "bold", "extra_bold", "black"
    "font-weight": "",
    // 文本装饰，一个 JsonArray，里面支持："underlined", "strikethrough", "italic"
    "font-decoration": [],
    // 设置文本的字体，字体必须在 fonts/ 目录下
    "font": "font01.ttf",
    // 设置无碰撞，无法作用于全局风格
    // 设置了此项后，当前的控件之后的控件会忽略当前控件，产生重叠的效果
    "noclip": false,
    // 设置控件的边距，无法作用于全局风格
    "margin": {
        // 全为浮点数，是一个倍率值，乘默认的字符宽度
        "top": 1.0,
        "bottom": 1.0,
        "left": 1.0,
        "right": 1.0
    },
    // 仅作用于图片，可以修改图片的长宽比
    "image-ratio": {
        "width": 16,
        "height": 9
    },
    // 仅作用于图片，决定使用 image-ratio 后如何处理图片
    // - stretch：拉升图片（不修改的情况下此为默认值）
    // - clip-center：切去四周，直到中间部位达到要求的比例，会选择切除最少的切法
    // - clip-start：对于宽度超长的图片，切去上部，直到下部达到要求的比例；对于高度超长的图片，切去左部，直到右部达到要求的比例；
    // - clip-end：对于宽度超长的图片，切去底部，直到下部达到要求的比例；对于高度超长的图片，切去右部，直到左部达到要求的比例；
    "image-fit": "stretch"
}
```

### 目录文件

目录文件用于提供阅读器使用的跳转的目录。

```json
{
    // 必填，目录名称
    "title": "",
    // 章节
    "chapters": [
        {
            // 章节名称
            "title": "",
            // 对应的章节
            "chapter": "chapter01"
        },
        ...
    ]
}
```

### 文件名要求

所有的文件，都要求仅允许存在以下字符类型：数字、大小写字母、下划线（_）、连字符（-）。

## 常见问题

### ebk.json 中 navigations 里有的文件是原语言才有的，有的文件是对应语言才有的怎么办？

这个问题可以拆成两部分回答：

1. 假设原语言有 `chapter06.json` 但是没有 `chapter06.zh_cn.json`，使用“简体中文（中国大陆）”的用户，解析器会自动跳过这个文件去找下一个存在的文件；

2. 假设“简体中文（中国大陆）”语言的版本是民间汉化组用爱发电自发翻译制作的，需要标注制作人员，需要一个单页显示，可以在 navigations 里添加语言后缀指定只有当前语言显示的内容，比如：

   ``` json
   {
       ...
       "navigations": [
           "chapter01",
           "chapter02",
           "chapter03",
           "credits.zh_cn"
       ]
   }
   ```

   这个 credits.zh_cn 是只有使用“简体中文（中国大陆）”语言的用户才会看到的。