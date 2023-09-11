There are several instances on the website where file uploads are required, such as images for member profiles, projects, and events. This section provides an overview of how the upload functionality is implemented and how it can be utilized.

## Contents

- <a href="#file-uploaders">File Uploaders</a>
- <a href="#configuration">Configuration</a>

## File Uploaders

To facilitate the implementation of file uploads across various services without the need for extensive code modifications, we've established a shared abstract class. Each service extends this common class to harness its file upload capabilities. Currently, the class only features a method for image uploads, but its functionality can be further expanded as necessary to include tasks like file deletion.

```kotlin
abstract class FileUploader {
    abstract fun uploadImage(folder: String, fileName: String, image: ByteArray): String

    fun buildFileName(photoFile: MultipartFile, prefix: String = ""): String {
        val limitedPrefix = prefix.take(100) // File name length has a limit of 256 characters
        return "$limitedPrefix-${UUID.randomUUID()}.${photoFile.filenameExtension()}"
    }
}
```

The application operates with a single service, and this decision is determined during startup. Further details on this are elaborated in the [Configuration](#configuration) section.

### Static File Uploader

### Cloudinary File Uploader

## Configuration

