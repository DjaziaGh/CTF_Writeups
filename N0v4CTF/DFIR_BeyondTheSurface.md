# DFIR CTF Writeup 
![alt text](images/image-1.png)
## 1. Challenge Overview

The challenge provided a GIF file named `chall.gif`. The objective was to investigate the file, identify hidden information, and recover the message concealed within it.

The investigation focused on metadata analysis, extraction of embedded content, JavaScript deobfuscation, and reconstruction of a hidden image.
![alt text](images/image-2.png)
## 2. Initial File Analysis

I started by examining the GIF metadata using ExifTool:

```bash
exiftool chall.gif
```
![alt text](images/image-3.png)
The output revealed several interesting properties:

- File format: GIF89a
- Image dimensions: 500 × 281
- Frame count: 33
- Animation: Infinite
- Comment: Contains an embedded HTML/JavaScript script.

The most suspicious finding was the `Comment` field:

```html
<script>eval(atob("..."))</script>
```

This indicated that the GIF contained an encoded JavaScript payload inside its metadata.

The use of `atob()` suggested Base64 encoding, while `eval()` indicated that the decoded content was intended to be executed as JavaScript.

This was a strong indication that the metadata contained the actual challenge logic.

## 3. Extracting the Embedded Payload

I extracted the GIF comment using ExifTool:

```bash
exiftool -Comment -b chall.gif > comment.txt
```

The resulting file contained the embedded HTML and JavaScript.

Rather than executing the script, I extracted and decoded the Base64 payload using Python.

```python
import re
import base64

data = open("comment.txt").read()

match = re.search(r'atob\("([\s\S]*?)"\)', data)

if match:
    decoded = base64.b64decode(match.group(1)).decode()
    open("decoded.js", "w").write(decoded)
    print(decoded)
else:
    print("Base64 payload not found")
```

This generated `decoded.js`, which contained the original JavaScript code.

## 4. JavaScript Analysis

After decoding the payload, I examined the JavaScript.

The script performed several operations:

1. Created an HTML canvas.
2. Defined a matrix named `m`.
3. Configured the canvas dimensions.
4. Iterated through the matrix values.
5. Converted each integer into a 5-bit binary representation.
6. Drew cyan pixels on a dark background according to the binary values.

The most important part was the matrix:

```javascript
const m = [
    [17, 25, 21, 19, 17],
    [17, 17, 17, 10, 4],
    [30, 17, 30, 20, 18],
    ...
];
```

Each row contained integer values representing binary pixel patterns.

For example:

- 17 = 10001
- 25 = 11001
- 21 = 10101

The JavaScript used bitwise operations to determine which pixels should be drawn:

```javascript
if ((row >> (4 - col)) & 1)
```

This checks individual bits from left to right.

When a bit is set to `1`, the corresponding pixel is drawn.

Therefore, the matrix was not ordinary data: it encoded a visual message.

## 5. Reconstructing the Hidden Image

To recover the hidden message, I recreated the canvas drawing logic in Python.

First, I installed Pillow, the Python imaging library.


I then used the following Python script:

```python
import re
import ast
from PIL import Image, ImageDraw

js = open("decoded.js").read()

matrix_text = re.search(
    r'const m\s*=\s*(\[.*?\]);',
    js,
    re.S
).group(1)

matrix = ast.literal_eval(matrix_text)

s = 16

img = Image.new(
    "RGB",
    (len(matrix) * 6 * s, 7 * s),
    "#111827"
)

draw = ImageDraw.Draw(img)

for i, glyph in enumerate(matrix):
    for r, row in enumerate(glyph):
        for col in range(5):
            if (row >> (4 - col)) & 1:
                x = (i * 6 + col + 1) * s
                y = (r + 1) * s

                draw.rectangle(
                    (x, y, x + s - 1, y + s - 1),
                    fill="#00f0ff"
                )

img.save("signal.png")
```

The script reproduces the original JavaScript rendering process:

- Each matrix entry represents a 5-bit pattern.
- Each bit determines whether a pixel is visible.
- The pixels are drawn in cyan.
- A dark background reproduces the original canvas appearance.

Finally, I generated and opened the reconstructed image:

```bash
python3 solve.py
xdg-open signal.png
```
![alt text](images/image-4.png)
The resulting image revealed the hidden visual message.

## 6. Conclusion

The challenge demonstrated how information can be concealed inside seemingly ordinary image metadata.

The investigation followed this sequence:

1. **Metadata analysis:** Used ExifTool to inspect the GIF.
2. **Suspicious artifact identification:** Discovered embedded JavaScript in the Comment field.
3. **Payload extraction:** Extracted the metadata without modifying the original GIF.
4. **Deobfuscation:** Decoded the Base64 payload to recover the JavaScript.
5. **Code analysis:** Identified the matrix and understood its bitwise pixel-rendering logic.
6. **Data reconstruction:** Reimplemented the rendering process in Python to recover the hidden image.

### Tools Used

| Tool | Purpose |
|---|---|
| ExifTool | GIF metadata examination and extraction |
| Python 3 | Base64 decoding and data processing |
| Regular Expressions | Extracting the embedded JavaScript |
| Pillow | Reconstructing the hidden image |
| Kali Linux | Investigation environment |

### Key Takeaways

- Image metadata can contain executable code and hidden data.
- Base64 encoding is not encryption; it can be reversed easily.
- Suspicious scripts should be analyzed statically rather than executed.
- Bitwise operations can encode visual information in integer matrices.
- Reimplementing a script's rendering logic can reveal information hidden in a custom image representation.

**Flag:** `NVR{G1F_1S_N0T_HTML}`