# Images, Video, Audio and File Uploads in the React Modern Rich Text Editor

How to insert images, videos and audio (URL, browse, drop, paste, code), configure `imageSettings`,
`videoSettings` and `audioSettings`, choose Blob vs Base64, upload to a server (endpoints, request format,
how the final `src` is built), edit media with the quick toolbars and `commands()`, and handle every file event
(`fileSelected`, `beforeFileUpload`, `fileUploading`, `fileUploadSuccess`, `fileUploadFailed`, `fileRemoving`,
`beforeFileDrop`) and the media resize events.

## Table of Contents
- [Extensions and items at a glance](#extensions-and-items-at-a-glance)
- [Images](#images)
  - [Insert an image](#insert-an-image)
  - [imageSettings reference](#imagesettings-reference)
  - [Blob vs Base64 (no upload URL)](#blob-vs-base64-no-upload-url)
  - [Image quick toolbar](#image-quick-toolbar)
  - [commands().image() reference](#commandsimage-reference)
  - [Image resize and resize events](#image-resize-and-resize-events)
- [Video](#video)
- [Audio](#audio)
- [Uploading to a server](#uploading-to-a-server)
  - [Two upload paths](#two-upload-paths)
  - [Request format and expected response](#request-format-and-expected-response)
  - [How the final src is built](#how-the-final-src-is-built)
  - [removeUrl](#removeurl)
- [File events](#file-events)
- [Common use cases](#common-use-cases)
- [Pitfalls and troubleshooting](#pitfalls-and-troubleshooting)

## Extensions and items at a glance

| | Image | Video | Audio |
| --- | --- | --- | --- |
| Extension | `imageExtension` | `videoExtension` | `audioExtension` |
| In `standardExtension` | yes | yes | yes |
| In `basicExtension` | no | no | no |
| Toolbar item | `'Image'` | `'Video'` | `'Audio'` |
| Settings prop | `imageSettings` (`ImageSettingsModel`) | `videoSettings` (`VideoSettingsModel`) | `audioSettings` (`AudioSettingsModel`) |
| Quick toolbar key | `quickToolbarSettings.image` | `quickToolbarSettings.video` | `quickToolbarSettings.audio` |
| Slash item | `'Image'` (default list) | none | none |
| Shortcut action / default | `image` / `ctrl+shift+i` | `video` / `ctrl+alt+v` | `audio` / `ctrl+shift+a` |
| Builder | `commands().image()` | `commands().video()` | `commands().audio()` |
| Paste / drop file into content | yes | no (dialog only) | no (dialog only) |
| Resize handles | yes (`resize`) | yes (`resize`) | no |

None of `'Image'`, `'Video'`, `'Audio'` is in the default toolbar: always add them to `toolbarSettings.items`.
`ctrl` maps to Cmd on macOS. Override shortcuts with `keyBindings={{ image: 'ctrl+alt+i' }}`
(type `RichTextEditorUIModel['keyBindings']`).

Theme CSS:

```css
@import '../node_modules/@syncfusion/ej2-tailwind3-theme/styles/richtexteditor-ui/index.css';
```

## Images

### Insert an image

Ways to insert:
1. **Image** toolbar button, Ctrl+Shift+I, or slash menu **Image**: opens the Insert Image dialog. The user can
   **Browse**, **drop a file on the dialog's drop area**, or type a **web address**. A typed address wins over a
   picked file.
2. **Drag image files into the editing area** or **paste images** from the clipboard (handled by the upload
   pipeline; see [Two upload paths](#two-upload-paths)).
3. **Code**: `commands().image().insertImage({...}).apply()`.

```tsx
import * as React from 'react';
import { useRef } from 'react';
import {
    RichTextEditorUIComponent, basicExtension, imageExtension, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, imageExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Image'] };

function App() {
    const editorRef = useRef<RichTextEditorUIComponent>(null);

    const insertLogo = () => {
        editorRef.current?.commands().image()
            .insertImage({ src: 'https://example.com/logo.png', alt: 'Company logo', width: 200, display: 'block' })
            .apply();
    };

    return (
        <>
            <button onClick={insertLogo}>Insert logo</button>
            <RichTextEditorUIComponent ref={editorRef} extensions={extensions} toolbarSettings={toolbarSettings} />
        </>
    );
}

export default App;
```

`insertImage` payload (`ImageInsertCommand`):

| Field | Type | Description |
| --- | --- | --- |
| `src` | `string` | Required. Image address. |
| `alt` | `string` | Alternative text. |
| `title` | `string` | Title attribute. |
| `width` | `number` | Width in CSS pixels. |
| `height` | `number` | Height in CSS pixels. |
| `display` | `'inline' \| 'block'` | Display mode. Note the command uses `'block'`, the setting uses `'break'`. |
| `attributes` | `Record<string, string>` | Extra attributes stored on the node. |

### imageSettings reference

Source: `src/richtexteditor-ui/model/image-settings.ts`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `allowedTypes` | `string[]` | `['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp']` | Extensions accepted when selecting, dropping, pasting or uploading. |
| `maxFileSize` | `number` | `30000000` | Maximum file size in bytes (about 30 MB). |
| `uploadUrl` | `string \| null` | `null` | POST endpoint for image files. When `null`, `saveFormat` decides the local source. |
| `removeUrl` | `string \| null` | `null` | Endpoint the dialog's uploader calls to remove an uploaded file. See [removeUrl](#removeurl). |
| `imageUrl` | `string \| null` | `null` | Public base URL. Final `src` = `imageUrl + fileName` (for example `/uploads/images/` + `sample.png`). |
| `saveFormat` | `ImageSaveFormat` = `'Blob' \| 'Base64'` | `'Blob'` | Local source format when there is no `uploadUrl`. |
| `display` | `ImageDisplayMode` = `'inline' \| 'break'` | `'inline'` | Default display of new images. `'break'` puts the image on its own line. |
| `dimension` | `ImageDimensionOptions` | `{ width: 'auto', height: 'auto', minWidth: 0, maxWidth: null, minHeight: 0, maxHeight: null }` | Default size and limits. |
| `resize` | `boolean` | `true` | Shows resize handles on a selected image. |

`ImageDimensionOptions` (all optional): `width`, `height`, `minWidth`, `minHeight`: `string | number`;
`maxWidth`, `maxHeight`: `string | number | null`. Numbers are pixels.

What the source actually uses from `dimension` (v36.1.1):
- `width` / `height`: applied to images inserted from the dialog only when they resolve to pixels
  (a number or `'300px'`); `'auto'` and `%` values insert without a size.
- `minWidth` / `minHeight`: lower bound for the resize handles.
- `maxWidth` / `maxHeight`: accepted but **not enforced** (the headless resize supports a minimum only).
  Constrain with CSS (`.e-richtexteditor-ui img { max-width: 100%; }` style rules) if needed.

`dimension` is a plain object: to change it at runtime pass a new object, do not mutate one field.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, imageExtension, ImageSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, imageExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Image'] };
const imageSettings: ImageSettingsModel = {
    allowedTypes: ['.png', '.jpg', '.jpeg'],
    maxFileSize: 5000000,
    saveFormat: 'Base64',
    display: 'break',
    dimension: { width: 600, height: 'auto', minWidth: 50, minHeight: 50 }
};

function App() {
    return (
        <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings}
            imageSettings={imageSettings} />
    );
}

export default App;
```

### Blob vs Base64 (no upload URL)

When `uploadUrl` is `null`, picked, dropped and pasted images stay on the client:

| `saveFormat` | Resulting `src` | Survives save/reload? | Notes |
| --- | --- | --- | --- |
| `'Blob'` (default) | `blob:https://app/...` object URL | **No** - valid only in the current page | Small HTML; object URLs created by the dialog are revoked when the editor is destroyed. Use only for previews or when you replace sources yourself before saving. |
| `'Base64'` | `data:image/png;base64,...` | Yes | Self-contained but large HTML (about 1.33x file size). Good for small images or no-server setups. |

For persistent content in production, set `uploadUrl` (+ `imageUrl`) so the document stores server URLs.

Note: if `imageUrl` is set but `uploadUrl` is not, a file picked in the dialog is inserted as
`imageUrl + fileName` (the editor assumes the file is already hosted there).

### Image quick toolbar

Clicking an image selects it and shows the image quick toolbar.

Default `quickToolbarSettings.image`:
`['AltText', 'Caption', '|', 'Align', 'Display', 'WrapText', '|', 'Dimension', 'Replace', 'Remove']`

| Item | Action | Command raised |
| --- | --- | --- |
| `AltText` | Dialog to set the alt text | `altText` |
| `Caption` | Adds/removes a caption below the image | `caption` |
| `Align` | Dropdown: Align Left / Center / Right | `setAlignImage` |
| `Display` | Dropdown: Inline / Break | `inlineImage`, `breakImage` |
| `WrapText` | Dropdown: Wrap Left / Wrap Right | `setWrapTextImage` |
| `Dimension` | Dialog to set width and height | `dimensionImage` |
| `Replace` | Dialog to replace the source (raises `fileRemoving` first) | `replaceImage` |
| `Remove` | Deletes the image | `removeImage` |
| `'|'` | Separator | - |

```tsx
const quickToolbarSettings: RichTextEditorUIModel['quickToolbarSettings'] = {
    image: ['AltText', 'Caption', '|', 'Align', '|', 'Replace', 'Remove']
};
```

### commands().image() reference

All methods return the builder; finish with `apply()` (returns `Promise<CommandExecutedEventArgs>`). Except
`insertImage` / `updateImage` with `target`, they act on the selected image.

| Method | Arguments | Command name |
| --- | --- | --- |
| `insertImage(payload)` | `ImageInsertCommand` | `imageInsert` |
| `updateImage(payload)` | `ImageUpdateCommand`: `target?: { src?: string; id?: string }`, `src`, `alt`, `title`, `width?: number \| null`, `height?: number \| null`, `display`, `attributes` (`null` width/height clears) | `imageUpdate` |
| `altText(alt)` | `string` | `altText` |
| `caption()` | - (toggles) | `caption` |
| `align(value)` | `'left' \| 'center' \| 'right' \| 'none'` | `alignImage` |
| `display(mode)` | `'block' \| 'inline'` | `displayImage` |
| `wrapText(value)` | `'left' \| 'right' \| 'none'` | `wrapTextImage` |
| `dimension(width?, height?)` | `number \| null`, `number \| null` | `dimensionImage` |
| `replace(src)` | `string` | `replaceImage` |
| `remove()` | - | `removeImage` |

```tsx
editorRef.current?.commands().image().altText('Team photo').apply();
editorRef.current?.commands().image().align('center').apply();
editorRef.current?.commands().image().dimension(320, 240).apply();
editorRef.current?.commands().image().updateImage({ target: { src: '/old.png' }, src: '/new.png', alt: 'New' }).apply();
```

Note: `commands().image().replace()` replaces directly; it does not raise `fileRemoving` (only the Replace dialog does).

### Image resize and resize events

With `imageSettings.resize: true`, a selected image shows handles (aspect ratio is preserved; `minWidth` /
`minHeight` are honored). Image and video resizing raise the component events below. The editor resize grip
(`resizeExtension`) raises the same events, so check `args.element`.

| Event | Args type | Fields |
| --- | --- | --- |
| `resizeStart` | `ResizeStartEventArgs` | `element`, `width`, `height`, `cancel` (set `true` to stop) |
| `resizing` | `ResizingEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |
| `resizeStop` | `ResizeStopEventArgs` | `element`, `width`, `height`, `originalWidth`, `originalHeight` |

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, ResizeStartEventArgs, ResizeStopEventArgs, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Image', 'Video'] };

const resizeStart = (args: ResizeStartEventArgs) => {
    // Lock resizing of images marked as logos.
    if (args.element.closest('img[alt="logo"], [data-locked]')) {
        args.cancel = true;
    }
};

const resizeStop = (args: ResizeStopEventArgs) => {
    console.log(`Resized from ${args.originalWidth}x${args.originalHeight} to ${args.width}x${args.height}`);
};

function App() {
    return (
        <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings}
            resizeStart={resizeStart} resizeStop={resizeStop} />
    );
}

export default App;
```

Table column resizing does not raise these events.

## Video

Load `videoExtension` and add `'Video'`. The Insert Video dialog (button or Ctrl+Alt+V / Cmd+Option+V) accepts a
browsed file, a file dropped on the dialog, or a link. **Insert** is enabled only when a file is staged (within
`maxFileSize`) or the link is accepted by the editor's video node. Dropping or pasting video files directly into the
editing area is **not supported**.

Embedded players (YouTube): `VideoPlaybackOptions.start` is documented in source as "Start time in seconds for
YouTube", so YouTube links are handled by the video node. The exact accepted URL formats are decided by the headless
editor's `insertVideo` check and could not be verified from this package; the dialog's Insert button tells the user
whether a link is accepted. Generic `<iframe>` embeds are not supported (the sanitizer strips `iframe`).

### videoSettings reference

Source: `src/richtexteditor-ui/model/video-settings.ts`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `allowedTypes` | `string[]` | `['.mp4', '.mov', '.wmv', '.avi', '.webm', '.ogv']` | Extensions accepted when selecting or uploading. |
| `maxFileSize` | `number` | `30000000` | Maximum size in bytes. |
| `uploadUrl` | `string \| null` | `null` | POST endpoint for video files. |
| `removeUrl` | `string \| null` | `null` | Endpoint the dialog's uploader calls to remove an uploaded file. |
| `videoUrl` | `string \| null` | `null` | Public base URL; final `src` = `videoUrl + fileName`. |
| `saveFormat` | `VideoSaveFormat` = `'Blob' \| 'Base64'` | `'Blob'` | Local source format when there is no `uploadUrl`. |
| `display` | `VideoDisplayMode` = `'inline' \| 'break'` | `'inline'` | Default display of new videos. |
| `dimension` | `VideoDimensionOptions` (same shape as `ImageDimensionOptions`) | `{ width: 'auto', height: 'auto', minWidth: 0, maxWidth: null, minHeight: 0, maxHeight: null }` | Default size (pixel values only) and resize minimums. |
| `resize` | `boolean` | `true` | Shows resize handles on a selected video. |
| `playback` | `VideoPlaybackOptions` | `{ controls: true, autoplay: false, loop: false, muted: false }` | Default playback for inserted videos. |

`VideoPlaybackOptions`: `controls?`, `autoplay?` (subject to browser autoplay policy; usually needs `muted`),
`loop?`, `muted?`: `boolean`; `start?: number | null` (seconds, YouTube; `null` resets to 0). `start` is not applied
from `videoSettings.playback` at insertion; set it with `commands().video().playback({ start })` or the Playback
Settings dialog.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, videoExtension, VideoSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, videoExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Video'] };
const videoSettings: VideoSettingsModel = {
    allowedTypes: ['.mp4', '.webm'],
    maxFileSize: 50000000,
    uploadUrl: 'https://example.com/api/videos/upload',
    videoUrl: 'https://cdn.example.com/videos/',
    display: 'break',
    dimension: { width: 640, height: 360 },
    playback: { controls: true, muted: true }
};

function App() {
    return (
        <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings}
            videoSettings={videoSettings} />
    );
}

export default App;
```

### Video quick toolbar

Default `quickToolbarSettings.video`:
`['Caption', '|', 'Align', 'Display', 'WrapText', '|', 'Dimension', 'Replace', 'PlaybackSettings', '|', 'Remove']`

`PlaybackSettings` opens a dialog with Controls, Autoplay, Loop and Muted (one undo step). `Replace` changes only the
source and keeps size, alignment, caption and playback; it raises `fileRemoving` first (`source: 'Video'`).

### commands().video() reference

| Method | Arguments | Command name |
| --- | --- | --- |
| `insertVideo(payload)` | `VideoInsertCommand`: `src` (required), `sourceType?`, `title?`, `display?: 'inline' \| 'block'`, `width?`, `height?`, `controls?`, `autoplay?`, `loop?`, `muted?` | `videoInsert` |
| `updateVideo(payload)` | `VideoUpdateCommand`: `src?`, `title?` | `videoUpdate` |
| `caption()` | - | `captionVideo` |
| `align(value)` | `'left' \| 'center' \| 'right' \| 'none'` | `alignVideo` |
| `display(mode)` | `'block' \| 'inline'` | `displayVideo` |
| `wrapText(value)` | `'left' \| 'right' \| 'none'` | `wrapTextVideo` |
| `dimension(width?, height?)` | `number \| null` | `dimensionVideo` |
| `replace(src)` | `string` | `replaceVideo` |
| `playback(options)` | `VideoPlaybackCommand`: `controls?`, `autoplay?`, `loop?`, `muted?`, `start?: number \| null` | `playbackVideo` |
| `remove()` | - | `removeVideo` |

Note: the video and audio builder methods are tagged `@hidden` in source (not in the generated API reference),
but they are public, used by the UG, and work.

```tsx
editorRef.current?.commands().video().insertVideo({ src: 'https://example.com/intro.mp4', width: 640 }).apply();
editorRef.current?.commands().video().playback({ controls: true, autoplay: false, loop: true, muted: true }).apply();
```

## Audio

Load `audioExtension` and add `'Audio'`. The Insert Audio dialog (button or Ctrl+Shift+A / Cmd+Shift+A) accepts a
browsed file, a file dropped on the dialog, or a link. Audio has no dimension and no resize handles. Dropping or
pasting audio files into the editing area is not supported (no upload handler is registered for audio).

### audioSettings reference

Source: `src/richtexteditor-ui/model/audio-settings.ts`.

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `allowedTypes` | `string[]` | `['.wav', '.mp3', '.m4a', '.wma']` | Extensions accepted. |
| `maxFileSize` | `number` | `30000000` | Maximum size in bytes. |
| `uploadUrl` | `string \| null` | `null` | POST endpoint for audio files. |
| `removeUrl` | `string \| null` | `null` | Endpoint the dialog's uploader calls to remove an uploaded file. |
| `audioUrl` | `string \| null` | `null` | Public base URL; final `src` = `audioUrl + fileName`. |
| `saveFormat` | `SaveFormat` = `'Blob' \| 'Base64'` | `'Blob'` | Local source format when there is no `uploadUrl`. |
| `layoutOption` | `DisplayLayoutOptions` = `'Inline' \| 'Break'` | `'Inline'` | Default layout. Note the capitalized values (images/video use lowercase `display`). |
| `playback` | `AudioPlaybackOptions` | `{ autoplay: false, loop: false, muted: false }` | Default playback. |

`AudioPlaybackOptions`: `autoplay?`, `loop?`, `muted?`: `boolean`; `preload?: 'none' | 'metadata' | 'auto'`;
`start?: number | null`. Only `autoplay`, `loop` and `muted` are applied at insertion; set `preload` / `start` with
`commands().audio().playback({...})`.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, audioExtension, AudioSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, audioExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Bold', 'Italic', '|', 'Audio'] };
const audioSettings: AudioSettingsModel = {
    allowedTypes: ['.mp3', '.m4a'],
    layoutOption: 'Break',
    uploadUrl: 'https://example.com/api/audio/upload',
    audioUrl: 'https://cdn.example.com/audio/'
};

function App() {
    return (
        <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings}
            audioSettings={audioSettings} />
    );
}

export default App;
```

### Audio quick toolbar and commands

Default `quickToolbarSettings.audio`:
`['Caption', '|', 'Align', 'Display', 'WrapText', '|', 'Replace', 'PlaybackSettings', '|', 'Remove']`
(no `Dimension`). `PlaybackSettings` opens Autoplay / Loop / Muted.

| Method | Arguments | Command name |
| --- | --- | --- |
| `insertAudio(payload)` | `AudioInsertCommand`: `src` (required), `title?`, `display?: 'block' \| 'inline'`, `autoplay?`, `loop?`, `muted?` | `audioInsert` |
| `updateAudio(payload)` | `AudioUpdateCommand`: `src?`, `title?` | `audioUpdate` |
| `caption()` | - | `captionAudio` |
| `align(value)` | `'left' \| 'center' \| 'right' \| 'none'` | `alignAudio` |
| `display(mode)` | `'block' \| 'inline'` | `displayAudio` |
| `wrapText(value)` | `'left' \| 'right' \| 'none'` | `wrapTextAudio` |
| `replace(src)` | `string` | `replaceAudio` |
| `playback(options)` | `AudioPlaybackCommand`: `autoplay?`, `loop?`, `muted?`, `preload?`, `start?` | `playbackAudio` |
| `remove()` | - | `removeAudio` |

```tsx
editorRef.current?.commands().audio().insertAudio({ src: 'https://example.com/podcast.mp3', title: 'Episode 1' }).apply();
editorRef.current?.commands().audio().playback({ preload: 'metadata', start: 30 }).apply();
```

## Uploading to a server

Set `uploadUrl` (POST endpoint) and the matching public base URL (`imageUrl` / `videoUrl` / `audioUrl`), or let the
server tell the editor the final URL (see [How the final src is built](#how-the-final-src-is-built)).

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, basicExtension, imageExtension, ImageSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [basicExtension, imageExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Image'] };
const imageSettings: ImageSettingsModel = {
    uploadUrl: 'https://example.com/api/images/upload',
    removeUrl: 'https://example.com/api/images/remove',
    imageUrl: 'https://example.com/uploads/'
};

function App() {
    return (
        <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings}
            imageSettings={imageSettings} />
    );
}

export default App;
```

### Two upload paths

| | Dialog path (image, video, audio) | Paste / drop path (images only) |
| --- | --- | --- |
| Trigger | Browse or drop a file on the Insert/Replace dialog | Paste or drag image files into the editing area (also local images inside pasted HTML) |
| Uploader | Syncfusion `Uploader` inside the dialog (`@syncfusion/ej2-inputs`), uploads as soon as a file is selected | Editor's own `XMLHttpRequest` pipeline |
| Insertion | After a successful upload the user clicks **Insert** | Image inserted at once with a preview and a progress badge, `src` swapped to the server URL on success |
| Events | `fileSelected` → `beforeFileUpload` → `fileUploading` → `fileUploadSuccess` / `fileUploadFailed`; `fileRemoving` when a file is removed from the dialog's list | `beforeFileUpload` → `fileUploading` → `fileUploadSuccess` / `fileUploadFailed` (no `fileSelected`) |
| `beforeFileUpload` cancel | Upload does not happen; Insert stays disabled | Upload skipped; the image is kept **locally** (Blob/Base64 by `saveFormat`) |
| `fileUploading` cancel | Upload cancelled | Upload aborted |
| Validation failure | Uploader marks the file invalid; not staged | `fileUploadFailed` raised with `statusText` such as `'Image type not allowed: image/tiff'` or `'Image size exceeds 5000000 bytes.'`; image not inserted |

Without `uploadUrl`, the paste/drop path still validates `allowedTypes` / `maxFileSize` but raises no upload events
on success. SVG images are never accepted from paste or drop (they can carry script).

### Request format and expected response

- Method `POST`, `multipart/form-data`, file in the form field **`UploadFiles`** (verified for the paste/drop path;
  the dialog's ej2 `Uploader` also uses `UploadFiles` by default).
- Extra form fields: add them through `args.customFormData` in `beforeFileUpload` / `fileUploading`
  (array of `{ key: value }` objects).
- Success: any HTTP 2xx status. Anything else raises `fileUploadFailed`.
- Response body: not required when you set `imageUrl` / `videoUrl` / `audioUrl`. Otherwise return JSON with the
  public address, for example `{ "url": "https://cdn.example.com/img/abc123.png" }`
  (see the next section for which paths read it).

No ASP.NET Core or Node handler sample ships with the React UG; any server that accepts a multipart field named
`UploadFiles`, stores it, and answers 2xx (optionally with the JSON above) works.

### How the final src is built

On success the editor computes the source in this order:

1. If `imageUrl` (`videoUrl`, `audioUrl`) is set: `baseUrl + args.file.name`. `file.name` is the **client** file
   name unless you change `args.file.name` in `fileUploadSuccess`.
2. Otherwise: `args.file.fileSource`.
   - Paste/drop path: pre-filled from the JSON response property `url`, `fileSource`, `location` or `link`
     (must start with `http://`, `https://` or `/`).
   - Dialog path: the editor does not parse the response; set `args.file.fileSource` yourself in `fileUploadSuccess`.
3. If neither gives a value, `fileUploadFailed` is raised with the message
   `'imageUrl is not configured for the uploaded image.'` (or the video/audio equivalent).

### removeUrl

`removeUrl` is handed to the dialog's `Uploader` (`asyncSettings.removeUrl`). It is called when the user removes an
already uploaded file from the dialog's file list; the Uploader raises `fileRemoving` first. It is **not** called
when an image/video/audio is deleted from the document (quick toolbar `Remove`, Backspace, `remove()` command) or
replaced. Clean up orphaned server files yourself, for example by diffing media URLs in the saved HTML on the server.

## File events

All args types are exported from `@syncfusion/ej2-react-richtexteditor-ui`. Every args object has
`source?: string` = `'Image'`, `'Video'` or `'Audio'`.

| Event | Args type | Cancelable | Raised |
| --- | --- | --- | --- |
| `fileSelected` | `FileSelectedEventArgs` | yes (`cancel`) | Dialog path: a file was picked or dropped on the dialog |
| `beforeFileUpload` | `BeforeFileUploadEventArgs` | yes | Before the POST to `uploadUrl` |
| `fileUploading` | `FileUploadingEventArgs` | yes | Just before sending; add headers / form data here |
| `fileUploadSuccess` | `FileUploadSuccessEventArgs` | no | Server answered 2xx |
| `fileUploadFailed` | `FileUploadFailedEventArgs` | no | Upload error, validation failure, or missing base URL |
| `fileRemoving` | `FileRemovingEventArgs` | yes | Before Replace changes a media source (`src` = old source), and before the dialog uploader removes a file via `removeUrl` |
| `beforeFileDrop` | `BeforeFileDropEventArgs` | (declared) | Declared on the component but **not raised** anywhere in v36.1.1 source. Do not rely on it. |

Key fields (the upload args extend the ej2 `Uploader` event args from `@syncfusion/ej2-inputs`):

| Args | Fields you will use |
| --- | --- |
| `FileSelectedEventArgs` | `filesData: FileInfo[]` (`name`, `size`, `type`, `rawFile`, `statusCode`), `cancel` |
| `BeforeFileUploadEventArgs` | `cancel`, `customFormData` |
| `FileUploadingEventArgs` | `fileData: FileInfo`, `customFormData`, `currentRequest` (`XMLHttpRequest`), `cancel` |
| `FileUploadSuccessEventArgs` | `file: FileInfo` (`name`, `fileSource`), `e` (load event; `e.target` is the XHR), `operation` (`'upload'` / `'remove'`), `response`, `statusText` |
| `FileUploadFailedEventArgs` | `file`, `e`, `operation`, `response`, `statusText` (validation message on the paste path) |
| `FileRemovingEventArgs` | `cancel?`, `src?` (old source on Replace), `name: 'fileRemoving'` |
| `BeforeFileDropEventArgs` | `cancel?`, `files: FileList`, `name: 'beforeFileDrop'` |

`fileRemoving` with `args.cancel = true` during **Replace** cancels the whole replacement (the old source stays and
the new one is not applied).

Note (UG vs source): the UG says cancelling `fileRemoving` keeps the file and that `fileRemoving` runs "either by
revoking a Blob URL or by calling `removeUrl`". In source, the editor's own `fileRemoving` is raised only by the
Replace flow (cancel aborts the replace) and, through the dialog uploader, before a `removeUrl` request. Deleting
media from the document does not raise it.

## Common use cases

### Send an auth token with every upload (dialog and paste/drop)

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, FileUploadingEventArgs, ImageSettingsModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Image', 'Video', 'Audio'] };
const imageSettings: ImageSettingsModel = {
    uploadUrl: 'https://example.com/api/images/upload',
    imageUrl: 'https://example.com/uploads/'
};

const getToken = (): string => sessionStorage.getItem('access_token') || '';

const fileUploading = (args: FileUploadingEventArgs) => {
    const xhr = args.currentRequest as XMLHttpRequest | undefined;
    if (xhr && xhr.readyState === XMLHttpRequest.OPENED) {
        xhr.setRequestHeader('Authorization', `Bearer ${getToken()}`);
    } else {
        // Paste/drop path: the request is not opened yet when fileUploading fires,
        // so setRequestHeader would throw. Send the token as form data instead.
        args.customFormData = [...(args.customFormData || []), { access_token: getToken() }];
    }
};

function App() {
    return (
        <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings}
            imageSettings={imageSettings} fileUploading={fileUploading} />
    );
}

export default App;
```

Note: the UG shows `args.currentRequest.setRequestHeader(...)` unconditionally. That works in the dialog path, but in
the paste/drop path `fileUploading` is raised before `xhr.open()`, where `setRequestHeader` throws
`InvalidStateError` and the upload fails. Use the guarded version above, or cookie-based auth.

### Restrict uploads to PNG/JPEG under 2 MB with a friendly message

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, FileSelectedEventArgs, FileUploadFailedEventArgs,
    ImageSettingsModel, ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Image'] };
const MAX = 2 * 1024 * 1024;
const imageSettings: ImageSettingsModel = {
    allowedTypes: ['.png', '.jpg', '.jpeg'], // enforced for dialog, drop and paste
    maxFileSize: MAX,
    uploadUrl: 'https://example.com/api/images/upload',
    imageUrl: 'https://example.com/uploads/'
};

const fileSelected = (args: FileSelectedEventArgs) => {
    const file = args.filesData[0];
    if (file && file.size > MAX) {
        args.cancel = true;
        alert('Images must be smaller than 2 MB.');
    }
};

const fileUploadFailed = (args: FileUploadFailedEventArgs) => {
    // Paste/drop validation failures land here with a readable statusText.
    console.warn(`${args.source} rejected: ${args.statusText}`);
};

function App() {
    return (
        <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings}
            imageSettings={imageSettings} fileSelected={fileSelected} fileUploadFailed={fileUploadFailed} />
    );
}

export default App;
```

### Use the file name the server generated (rename on server)

Leave `imageUrl` unset, have the server return `{ "url": "https://cdn.example.com/img/<generated>.png" }`, and copy
it into `args.file.fileSource` so both paths use it:

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, FileUploadSuccessEventArgs, ImageSettingsModel,
    ToolbarSettingsModel
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];
const toolbarSettings: ToolbarSettingsModel = { items: ['Image'] };
const imageSettings: ImageSettingsModel = { uploadUrl: 'https://example.com/api/images/upload' }; // no imageUrl

const fileUploadSuccess = (args: FileUploadSuccessEventArgs) => {
    if (args.operation !== 'upload') { return; }
    const xhr = (args.e as ProgressEvent | undefined)?.target as XMLHttpRequest | undefined;
    try {
        const body = JSON.parse(xhr?.responseText || '{}');
        if (typeof body.url === 'string') {
            args.file.fileSource = body.url; // editor reads this after the handler returns
        }
    } catch {
        // Non-JSON response: fileUploadFailed will report the missing URL.
    }
};

function App() {
    return (
        <RichTextEditorUIComponent extensions={extensions} toolbarSettings={toolbarSettings}
            imageSettings={imageSettings} fileUploadSuccess={fileUploadSuccess} />
    );
}

export default App;
```

Alternative with `imageUrl` set: assign the server's file name to `args.file.name` in `fileUploadSuccess`; the editor
then uses `imageUrl + args.file.name`.

### Add extra form fields (folder, document id)

```tsx
const beforeFileUpload = (args: BeforeFileUploadEventArgs) => {
    args.customFormData = [{ folder: 'articles' }, { documentId: '42' }];
};
```

### Block uploads while offline (keep pasted images local)

```tsx
const beforeFileUpload = (args: BeforeFileUploadEventArgs) => {
    if (!navigator.onLine) {
        args.cancel = true; // paste/drop: image stays as Blob/Base64; dialog: no upload
    }
};
```

### Handle all media types in one handler

```tsx
const fileUploadSuccess = (args: FileUploadSuccessEventArgs) => {
    switch (args.source) {
        case 'Image': /* ... */ break;
        case 'Video': /* ... */ break;
        case 'Audio': /* ... */ break;
    }
};
```

### Confirm before replacing media

```tsx
const fileRemoving = (args: FileRemovingEventArgs) => {
    if (args.src && !window.confirm('Replace this file?')) {
        args.cancel = true; // the Replace is aborted
    }
};
```

### Disable image paste/drop but keep the dialog

There is no setting for this and `beforeFileDrop` is not raised. Options: intercept `paste`/`drop` events with files on
a wrapper element in the capture phase and call `preventDefault()`, or limit what is accepted with
`imageSettings.allowedTypes` (it also applies to the dialog).

### Video that autoplays silently in a loop

```tsx
const videoSettings: VideoSettingsModel = { playback: { controls: false, autoplay: true, loop: true, muted: true } };
```

## Pitfalls and troubleshooting

- **Button missing**: add `'Image'` / `'Video'` / `'Audio'` to `toolbarSettings.items` and load the extension
  (`imageExtension` / `videoExtension` / `audioExtension` or `standardExtension`).
- **Images vanish after reload**: `saveFormat: 'Blob'` without `uploadUrl` stores `blob:` URLs. Use `'Base64'` or
  upload to a server.
- **"imageUrl is not configured for the uploaded image."**: upload succeeded but no base URL and no
  `args.file.fileSource`. Set `imageUrl`, return JSON `url` (paste/drop), or set `fileSource` in `fileUploadSuccess`.
- **Auth header breaks pasted-image uploads**: see the guarded `fileUploading` example.
- **`maxWidth` has no effect**: not enforced in this version; use CSS.
- **Percent widths ignored on insert**: `dimension.width: '50%'` is not applied; only pixel values are.
- **Audio `display` vs `layoutOption`**: audio uses `layoutOption: 'Inline' | 'Break'` (capitalized); images and
  video use `display: 'inline' | 'break'`; the commands use `'inline' | 'block'`.
- **`beforeFileDrop` never fires**: declared but not raised in v36.1.1.
- **`uploadFile()` method**: exists on the component but is marked `@private`; do not use it.
- **Old API names do not exist**: no `Inject`, `insertImageSettings`, `saveUrl`, `path`, `imageUploadSuccess`,
  `imageSelected`, `imageRemoving`, `beforeImageDrop`, `beforeCommandExecute`/`commandExecuted`, `executeCommand('insertImage')`.
  Use `imageSettings.uploadUrl` / `imageUrl`, the `file*` events, `beforeCommandExecute` / `commandExecuted`
  (command names `imageInsert`, `videoInsert`, `audioInsert`, ...) and `commands().image()`.
