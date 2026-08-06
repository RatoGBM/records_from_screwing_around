---
title: Offer Download
author: ratogbm
---

# Offering Downloading

Sometimes you want to let the user download/export some text or image.

Lists of `type` for [Blobs](https://developer.mozilla.org/en-US/docs/Web/API/Blob): [MDN Docs](https://developer.mozilla.org/en-US/docs/Web/HTTP/MIME_types/Common_types) and [iana media types](https://www.iana.org/assignments/media-types/media-types.xhtml)

For any plaintext data formats, use `;charset=utf-8`.

```js
function download(text){
    const blob = new Blob([text], {type: 'image/svg+xml;charset=utf-8'});
    const svgUrl = URL.createObjectURL(blob);
    let downloadlink = document.createElement("a");
    downloadlink.href = svgUrl
    downloadlink.download = seed+".svg"
    document.body.appendChild(downloadlink);
    downloadlink.click();
    document.body.removeChild(downloadlink);
}
```

## File Input

```html
<div id="drop-area">Click to select or Drop
    <input id="file-input" type="file" accept=".ics">
</div>
```

```js
let file_input = document.getElementById("file-input");
let drop_area = document.getElementById("drop-area");
```
```js
drop_area.addEventListener('drop',dropHandler);
drop_area.addEventListener('dragover',preventDefaultDropBehavior);
drop_area.addEventListener('dragenter',preventDefaultDropBehavior);
drop_area.addEventListener('dragleave',preventDefaultDropBehavior);
drop_area.addEventListener('dragend',preventDefaultDropBehavior);
function preventDefaultDropBehavior(event) {
  event.preventDefault();
};
function dropHandler(event) {
  event.preventDefault();
  fileHandler(event.dataTransfer.files[0]);
}
file_input.addEventListener("change", (e) => {
    const file = e.target.files[0];
    fileHandler(file);
});
function fileHandler(file) {
    if (file) {
        // for plaintext
        const reader = new FileReader();
        reader.readAsText(file);
        reader.onload = (e) => {
          let text = e.target.result;
          yourFunction(text);
        };
    }
}
```
