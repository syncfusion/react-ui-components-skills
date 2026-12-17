# File Upload

File upload support in the Modern Rich Text Editor lets users upload images to a server and lets you handle every step of the upload lifecycle.

## Table of Contents

- [Overview](#overview)
- [Basic Setup](#basic-setup)
- [API Reference](#api-reference)

## Overview

This reference covers the event arguments raised across the upload lifecycle: file selection, upload-in-progress, upload success, upload failure, and file removal. For the configuration surface (`imageSettings`, `imageSettings.uploadUrl`, `imageSettings.removeUrl`, `saveFormat`), see [image.md](image.md).

The typed upload pipeline is used by the `Image` feature. Every event-args type carries a `source` field (`'Image'`), so one handler can branch on `args.source`.

1. **Select** a file from the dialog: `fileSelected`.
2. **Per-file decisions**: `beforeFileUpload`, then per-request `fileUploading`.
3. **Outcome**: `fileUploadSuccess` or `fileUploadFailed`.
4. **Removal**: `fileRemoving` when an uploaded image is removed (Blob revocation client-side, or `removeUrl` POST server-side).

`beforeFileDrop` (`BeforeFileDropEventArgs`) is declared, but the current source never raises it. Do not rely on it.

## Basic Setup

Image upload needs `imageExtension`, which is part of `standardExtension` and not part of `basicExtension`. Set `imageSettings.uploadUrl` and bind the upload events as props.

```tsx
import * as React from 'react';
import {
    RichTextEditorUIComponent, standardExtension, ImageSettingsModel,
    FileUploadingEventArgs, FileUploadSuccessEventArgs,
    FileUploadFailedEventArgs, FileRemovingEventArgs
} from '@syncfusion/ej2-react-richtexteditor-ui';

const extensions = [standardExtension];
const imageSettings: ImageSettingsModel = {
    uploadUrl: 'https://api.example.com/images/upload',
    imageUrl: '/uploads/'
};

function App() {
    const onUploading = (args: FileUploadingEventArgs): void => {
        args.currentRequest?.setRequestHeader('Authorization', 'Bearer <token>');
    };
    const onSuccess = (args: FileUploadSuccessEventArgs): void => {
        console.log(args.source, args.file?.name);
    };
    const onFailed = (args: FileUploadFailedEventArgs): void => {
        console.log('Upload failed', args.statusText);
    };
    const onRemoving = (args: FileRemovingEventArgs): void => {
        args.cancel = false; // set true to keep the image
    };
    return (
        <RichTextEditorUIComponent
            extensions={extensions}
            imageSettings={imageSettings}
            fileUploading={onUploading}
            fileUploadSuccess={onSuccess}
            fileUploadFailed={onFailed}
            fileRemoving={onRemoving}
        />
    );
}

export default App;
```

Notes:

- The upload form field name is `UploadFiles`; the server returns the file name, which is combined with `imageSettings.imageUrl`.
- Without `uploadUrl`, no server request is made and `imageSettings.saveFormat` (`'Blob'` or `'Base64'`) creates a local image source.

## API Reference

## FileUploadingEventArgs

**Event Arguments** — Event args for `RichTextEditor.fileUploading`. Extends the ej2 `UploadingEventArgs` with the `source` field that identifies the editor feature the upload is for.

### Properties

#### `cancel` (boolean)
Defines whether the current action can be prevented.

#### `chunkSize` (number)
Returns the chunk size in bytes if the chunk upload is enabled.

#### `currentChunkIndex` (number)
Returns the index of current chunk if the chunk upload is enabled.

#### `currentRequest` (XMLHttpRequest)
Returns the XMLHttpRequest instance that is associated with upload action.

#### `customFormData` ({ [key: string]: Object }[])
Defines the additional data in key and value pair format that will be submitted to the upload action.

#### `fileData` (FileInfo)
Returns the list of files that will be uploaded.

#### `source` (string)
The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.

---
## FileUploadSuccessEventArgs

**Event Arguments** — Event args for `RichTextEditor.fileUploadSuccess`. Extends the ej2 `SuccessEventArgs` with the `source` field that identifies the editor feature the upload is for.

### Properties

#### `chunkIndex` (number)
Returns the upload chunk index.

#### `chunkSize` (number)
Returns the upload chunk size.

#### `e` (object)
Returns the original event arguments.

#### `event` (object)
Returns the original event arguments.

#### `file` (FileInfo)
Returns the details about upload file.

#### `operation` (string)
Returns the upload event operation.

#### `response` (ResponseEventArgs)
Returns the upload event operation.

#### `source` (string)
The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.

#### `statusText` (string)
Returns the upload status.

#### `totalChunk` (number)
Returns the total chunk size.

---
## FileUploadFailedEventArgs

**Event Arguments** — Event args for `RichTextEditor.fileUploadFailed`. Extends the ej2 `FailureEventArgs` with the `source` field that identifies the editor feature the upload is for.

### Properties

#### `chunkIndex` (number)
Returns the upload chunk index.

#### `chunkSize` (number)
Returns the upload chunk size.

#### `e` (object)
Returns the original event arguments.

#### `event` (object)
Returns the original event arguments.

#### `file` (FileInfo)
Returns the details about upload file.

#### `operation` (string)
Returns the upload event operation.

#### `response` (ResponseEventArgs)
Returns the upload event operation.

#### `source` (string)
The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.

#### `statusText` (string)
Returns the upload status.

#### `totalChunk` (number)
Returns the total chunk size.

---
## FileSelectedEventArgs

**Event Arguments** — Event args for `RichTextEditor.fileSelected`. Extends the ej2 `SelectedEventArgs` with the `source` field that identifies the editor feature the upload is for.

### Properties

#### `cancel` (boolean)
Defines whether the current action can be prevented.

#### `currentRequest` ({ [key: string]: string }[])
Set the current request header to the XMLHttpRequest instance.

#### `customFormData` ({ [key: string]: Object }[])
Defines the additional data in key and value pair format that will be submitted to the upload action.

#### `event` (MouseEvent|TouchEvent|DragEvent|ClipboardEvent)
Returns the original event arguments.

#### `filesData` (FileInfo[])
Returns the list of selected files.

#### `isCanceled` (boolean)
Specifies whether the file selection has been canceled

#### `isModified` (boolean)
Determines whether the file list generates based on the modified data.

#### `modifiedFilesData` (FileInfo[])
Specifies the modified files data to generate the file items. The argument depends on `isModified` argument.

#### `progressInterval` (string)
Specifies the step value to the progress bar.

#### `source` (string)
The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.

---
## FileRemovingEventArgs

**Event Arguments** — Event args for `RichTextEditor.fileRemoving`. Raised before a previously-uploaded image is removed (client-side `URL.revokeObjectURL` for `saveFormat: 'Blob'`, or before the `removeUrl` POST is sent for server-side removal). Set `args.cancel = true` to keep the image in place; both the `Blob` revocation and the `removeUrl` POST will be skipped.

### Properties

#### `cancel` (boolean)
Cancels the removal. Both local `URL.revokeObjectURL` and the `removeUrl` POST will be skipped.

#### `source` (string)
The editor feature the sub-component belongs to. Supplied by the caller when the sub-component is created. Undefined for generic sub-components that are not tied to a specific feature.

#### `src` (string)
Source URL of the image being removed.

---
## BeforeFileUploadEventArgs

**Event Arguments** — Event args for `beforeFileUpload`. Extends the ej2 `BeforeUploadEventArgs` with the `source` field.

### Properties

#### `cancel` (boolean)
Defines whether the current action can be prevented.

#### `currentRequest` ({ [key: string]: string }[])
Returns the XMLHttpRequest instance headers.

#### `customFormData` ({ [key: string]: Object }[])
Additional data in key/value pairs to submit to the upload action.

#### `source` (string)
The editor feature the upload is for (e.g., `'Image'`).

---
## BeforeFileDropEventArgs

**Event Arguments** — Event args for `beforeFileDrop`. Raised when files are dropped (or pasted) onto the editable area, before the image module routes them through the typed command pipeline.

### Properties

#### `cancel` (boolean)
Cancels the drop pipeline.

#### `files` (FileList)
Files dropped onto or pasted into the editor.

#### `source` (string)
The editor feature the sub-component belongs to.

---
