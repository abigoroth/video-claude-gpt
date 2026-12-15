# Restore original fisherman storyboard PNGs

The original nine PNG illustrations have been encoded locally as UTF-8 XML with Base64 payloads. This note does not mean the XML payloads have been committed: as of this commit, the XML files have not been transferred to GitHub.

When the XML files are available in this directory, decode them; do not simply rename the extension. Each XML root is `<image filename="original.png" encoding="base64" sha256="...">BASE64</image>`. The SHA-256 is for the original PNG bytes.

From the repository root, run:

```python
from pathlib import Path
import base64
import hashlib
import xml.etree.ElementTree as ET

folder = Path("assets/nelayan")
files = sorted(folder.glob("*.xml"))
if len(files) != 9:
    raise SystemExit(f"Expected 9 XML assets, found {len(files)}. Do not fabricate missing assets.")
for source in files:
    root = ET.parse(source).getroot()
    name = root.attrib["filename"]
    if root.tag != "image" or root.attrib["encoding"] != "base64" or name != source.stem + ".png":
        raise ValueError(f"Unexpected XML schema or filename: {source}")
    payload = base64.b64decode("".join((root.text or "").split()), validate=True)
    if not payload.startswith(b"\x89PNG\r\n\x1a\n"):
        raise ValueError(f"Not a PNG: {source}")
    if hashlib.sha256(payload).hexdigest() != root.attrib["sha256"]:
        raise ValueError(f"Checksum mismatch: {source}")
    target = folder / name
    if target.exists() and target.read_bytes() != payload:
        raise FileExistsError(target)
    target.write_bytes(payload)
    print("Restored", target)
```

The restored filenames match the paths in [the narration script](../../scripts/bahaya-seorang-nelayan.md). Keep the XML until all nine PNGs are verified; do not claim the original images are available until their payloads actually exist. The prompts in the repository are not a replacement for the original images.
