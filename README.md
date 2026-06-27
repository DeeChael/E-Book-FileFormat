# E-Book File Format (.ebk)

The `.ebk` format is designed to define a strict and developer-friendly e-book format.

Version: `1.0`.

## Definition

### .ebk File Structure

`.ebk` is generally a zip file, but its internal structure is fixed:

```
{filename}.ebk
	├ contents // Book content
	|	├ chapter01.json // Content, assumed to be chapter 1; its language defaults to the language set by original_language in ebk.json
	|	├ chapter01.zh_cn.json // Content, assumed to be chapter 1; this is the chapter 1 content in Simplified Chinese (China)
	|	└ ...
	├ fonts // All referenced font files should be placed in this folder
	|	├ font01.ttf
	|	└ font02.otf
	├ images // All referenced images should be placed in this folder
	|	├ covers // The parser will parse cover images from this directory; format must be PNG
	|	|	├ cover.jp_jp.png // Cover image for Japanese (Japan)
	|	|	├ cover.zh_cn.png // Cover image for Simplified Chinese (China)
	|	|	└ ...
	|	├ backcovers // Optional directory for back cover images; format must be PNG
	|	|	├ backcover.jp_jp.png // Back cover image for Japanese (Japan)
	|	|	├ backcover.zh_cn.png // Back cover image for Simplified Chinese (China)
	|	|	└ ...
	|	├ spines // Optional directory for spine images; format must be PNG
	|	|	├ spine.jp_jp.png // Spine image for Japanese (Japan)
	|	|	├ spine.zh_cn.png // Spine image for Simplified Chinese (China)
	|	|	└ ...
	|	├ image01.png // PNG format image; all parsers must support
	|	├ image02.jpg // JPEG format image; all parsers must support
	|	├ image03.heic // HEIC format image; may not be supported by all parsers
	|	├ image04.qoi // QOI format image; all parsers must support
	|	└ ...
	├ metadata // Book metadata folder
	|	├ metadata.en_us.json // Metadata file for English (United States)
	|	├ metadata.zh_cn.json // Metadata file for Simplified Chinese (China)
	|	└ ...
	├ styles // Style definitions
	|	├ style01.json // ebk's native style files are in JSON format
	|	└ ...
	├ toc // Table of contents definitions
	|	├ toc.jp_jp.json // TOC definition file for Japanese (Japan)
	|	├ toc.zh_cn.json // TOC definition file for Simplified Chinese (China)
	|	└ ...
	├ ebk.json // Main data file for the .ebk format; its content is also fixed
	└ mimetype // Essentially a text file containing the mimetype of the file: application/e-book+zip
```

It should be noted that all filenames with language properties can optionally omit the language suffix for the default language. For example, `toc.json` defaults to the TOC definition file for the original language set in `ebk.json`.

### ebk.json

An `ebk.json` file must be placed in the root directory of the `.ebk` file, defining the necessary data for the reader:

```json
{
    // Required, .ebk definition version; 1.0 is 1; should not be modified manually
    "ebkv": 1, 
    // Optional, publication date, format: yyyy-MM-dd
    "publish_date": "2000-01-01", 
    // Optional, ISBN number of the book
    "isbn": "", 
    // Required, original language of the book; metadata falls back to the original language, and the metadata file for the original language must be defined
    "original_language": "jp_jp", 
    // Optional, other supported languages besides the default
    "supported_languages": [ 
        "zh_cn",
        "en_us"
    ],
    // Optional, suggested reading mode: left-to-right (l2r), right-to-left (r2l), scrolling (scrolling)
    // The reader will only treat this as a reference, not mandatory
    "suggested_reading_mode": "",
    // Optional, suggested page ratio
    // The reader will only treat this as a reference, not mandatory
    "suggested_ratio": {
        "width": 9,
        "height": 16
    },
    // Required, reading order; only filenames without extensions; the reader will render files in this order; files listed here don't necessarily have to appear in the TOC
    "navigations": [ 
        "chapter01",
        "chapter02"
    ]
}
```

### Chapter Content Definition

All chapter content should be placed in the `contents/` directory of the `.ebk` file.

There are two types of chapter content: novel and comic.

Novels have two subtypes: adaptive and specified.

#### Comic Type

This chapter type defaults to one image per page.

```json
{
    // Current chapter type is comic
    "type": "comic",
    // For comic type, directly reference the image filenames in pages; all images must be in the .ebk file's images/ directory
    "pages": [
        "image01.png",
        "image02.jpg",
        // In special cases, a JsonObject can be used for additional functionality
        {
            "type": "image",
            "content": "image03.heic",
            // Optional, splash spread; if true, this page and the next page are treated as a two-page spread
            // When swiping left/right, the page will hover rather than auto-scroll to the next suitable page
            // If the next page's image also has the splash parameter, it will be ignored
            "splash": true
        },
        "image04.qoi"
    ]
}
```

#### Novel Type (Adaptive)

The adaptive subtype of novel type only defines content and styles; the actual rendering is handled by the reader.

```json
{
    "type": "novel",
    "subtype": "adaptive",
    // Optional, global style settings for the current chapter
    "styles": [
        // A string directly references the corresponding file in the styles/ directory
        "style01.json", 
        // Multiple files will override styles sequentially (non-overlapping styles will be preserved)
        "style02.json",
        // Using JSON allows inline style definitions
        {
            "background-color": "#66ccff"
        }
    ],
    // Optional, text direction: horizontal or vertical; defaults to horizontal
    "direction": "horizontal",
    // Optional, chapter title, displayed at the beginning; if omitted, no title is shown
    // - String: uses default style
    // - JsonObject: can use images or custom styled strings
    // - JsonArray: mixed text
    "title": {
        "type": "text",
        "content": "Chapter 1 Chapter Title"
    },
    // Required, content
    "content": [
        // A string can be used directly and will use the default style
        "Content within a string is treated as a single paragraph.",
        "This is the second paragraph",
        // Use JsonObject to add images / custom styled strings / special symbols
        {
            "type": "text",
            "content": "Third paragraph",
            // Optional, furigana annotation above the text
            // Text inside does not support furigana/tips
            // - String: applies the style of the annotated text
            // - JsonObject: can use custom styled strings or special symbols
            // - JsonArray: mixed text
            "furigana": {
                "type": "text",
                "content": "annotation",
                // Optional, style
                "styles": [...]
            },
            // Text tooltip; a clickable symbol appears at the end of the text; clicking shows a popup with the tip
            // Text inside does not support furigana/tips
            // - String: applies the style of the annotated text
            // - JsonObject: can use custom styled strings or special symbols
            // - JsonArray: mixed text
            "tips": "Note:",
            // Optional
            "styles": [
                // Also supports directly referencing style files
                "style03.json",
                // Also supports custom styles
                {
                    "text-color": "rgb(255, 232, 129)"
                }
            ]
        },
        // Image
        {
            "type": "image",
            // All images must be in the .ebk file's images/ directory
            "content": "image02.jpg"
        },
        // Render an image at emoji/text size
        {
            "type": "icon",
            "content": "image04.qoi"
        },
        // Use JsonArray to mix styles within a single paragraph; all content types except image can be included; no automatic line breaks
        [
            "This is a ",
            {
                "type": "text",
                "content": "this part turns red",
                "styles": [
                    {
                        "text-color": "#66ccff"
                    }
                ]
            },
            " then ",
            {
                "type": "text",
                "content": "this part has small text",
                "furigana": "small text is me"
            },
            " and ",
            // Render an image at emoji/text size
            {
                "type": "icon",
                "content": "image04.qoi"
            }
            " also ",
            {
                "type": "text",
                "content": "this text has a tooltip",
                "tips": "I am the tooltip!"
            },
        	"and that's it!"
        ]
    ]
}
```

#### Novel Type (Specified)

The specified subtype of novel type is used to create pages that more closely resemble physical books, where the content on each page is the same across all devices.

```json
{
    "type": "novel",
    "subtype": "specified",
    // Required, sets the page aspect ratio
    "ratio": {
        // Example: 16:9 aspect ratio
        "height": 16,
        "width": 9
    },
    // Required, page margins
    // Can also be defined as "margin": "5%" to set all four margins to 5%
    "margin": {
        // All margin values must be defined as percentages
        "top": "5%",
        "bottom": "5%",
        "left": "5%",
        "right": "5%"
    },
    // For the specified subtype, pagination is pre-defined; page count is consistent across all devices
    "pages": [
        {
            // For the specified subtype, styles are not supported
            "contents": [
                {
                    // Required, content type
                    "type": "text",
                    "content": "xxx",
                    // Optional, text direction: horizontal or vertical; defaults to horizontal
                    "direction": "horizontal",
                    // Required, width and height; the reader will stretch the text to fill this area
                    "width": "90%",
                    "height": "10%",
                    // Required, position; uses the top-left corner of the text box as the anchor point
                    "x": "5%",
                    "y": "5%",
                    // The following are all optional
                    // Color
                    "color": "",
                    // Font
                    "font": ""
                },
                {
                    "type": "image",
                    "content": "image01.png",
                    // Required, width and height; the reader will stretch the image to fill this area
                    "width": "90%",
                    "height": "10%",
                    // Required, position; uses the top-left corner as the anchor point
                    "x": "5%",
                    "y": "15%",
                }
            ]
        },
        // In the specified subtype, an image can also be used as a full page (automatically stretched to fit)
        {
            "type": "image",
            "content": "image03.heic",
            // Images in the specified subtype also support splash spreads; ignored if the next page is not an image
            "splash": true
        },
        {
            "type": "image",
            "content": "image04.qoi"
        }
    ]
}
```

### Metadata File

```json
{
    // Required, book title
    "title": "",
    // Optional, authors
    "authors": [
        "Author 1",
        "Author 2"
    ],
    // Optional, illustrators
    "illustrators": [
        "Illustrator 1",
        "Illustrator 2"
    ],
    // Optional, translators
    "translators": [
        "Translator 1",
        "Translator 2"
    ],
    // Optional, publisher / imprint
    "publisher": "XX Publishing",
    // Optional, series information
    "series": {
        // Required, series name
        "name": "",
        // Required, series order number; a float (to accommodate cases like Volume 8.5)
        "order": 1.0
    },
    // Optional, description
    "description": [
        "First paragraph",
        "Second paragraph"
    ],
    // Optional, tags
    "tags": ["Light Novel", "Romance"]
}
```

### Style File

#### Data Types

##### Color Type

Two formats are supported: RGB and hexadecimal, both entered as strings.

```json
{
	// RGB color example
	"background-color": "rgb(255, 255, 255)",
    // Hexadecimal color example
    "text-color": "#66ccff"
}
```

#### File Reference

```json
{	
    // Sets the page background color; only takes effect when used in global style settings
    // Value type: "Color Type"
    "background-color": "",
    // Sets the page background image; automatically stretched to fit the page size
    "background-image": "image01.png",
    // Sets the text color
    // Value type: "Color Type"
    "text-color": "",
    // Text alignment:
    // - left: align left (default); for vertical text, corresponds to align top
    // - right: align right; for vertical text, corresponds to align bottom
    // - center: center alignment
    "text-align": "",
    // Text font scaling; since font size is determined by the reader, text scaling is used to adjust font size; float multiplier
    "text-scale": 1.0,
    // Font weight; supported values: "thin", "extra_light", "light", "regular", "medium", "semi_bold", "bold", "extra_bold", "black"
    "font-weight": "",
    // Text decoration; a JsonArray supporting: "underlined", "strikethrough", "italic"
    "font-decoration": [],
    // Sets the text font; the font must be in the fonts/ directory
    "font": "font01.ttf",
    // Disables collision; cannot be used on global styles
    // When set, subsequent controls will ignore this control, creating an overlapping effect
    "noclip": false,
    // Sets control margin; cannot be used on global styles
    "margin": {
        // All are floats; multiplier values multiplied by the default character width
        "top": 1.0,
        "bottom": 1.0,
        "left": 1.0,
        "right": 1.0
    },
    // Only applies to images; modifies the image aspect ratio
    "image-ratio": {
        "width": 16,
        "height": 9
    },
    // Only applies to images; determines how to handle the image when using image-ratio
    // - stretch: stretches the image (default)
    // - clip-center: crops around the edges until the center reaches the required ratio; chooses the crop that removes the least
    // - clip-start: for overly wide images, crops the top until the bottom reaches the required ratio; for overly tall images, crops the left until the right reaches the required ratio
    // - clip-end: for overly wide images, crops the bottom until the bottom reaches the required ratio; for overly tall images, crops the right until the left reaches the required ratio
    "image-fit": "stretch"
}
```

### Table of Contents File

The TOC file provides navigation entries for the reader.

```json
{
    // Required, TOC title
    "title": "",
    // Chapters
    "chapters": [
        {
            // Chapter name
            "title": "",
            // Corresponding chapter file
            "chapter": "chapter01"
        },
        ...
    ]
}
```

### Filename Requirements

All filenames may only contain the following character types: digits, uppercase and lowercase letters, underscores (_), and hyphens (-).

## FAQ

### What if some files in navigations in ebk.json exist only for the original language, while others exist only for a specific language?

This question can be answered in two parts:

1. If the original language has `chapter06.json` but does not have `chapter06.zh_cn.json`, the parser will automatically skip this file for users using Simplified Chinese (China) and look for the next available file;

2. If the Simplified Chinese (China) version was voluntarily translated by a fan translation group who want to include credits, a one-page credits page can be added. Use a language suffix in navigations to specify content visible only to a specific language, for example:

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

   This `credits.zh_cn` will only be visible to users using Simplified Chinese (China).
