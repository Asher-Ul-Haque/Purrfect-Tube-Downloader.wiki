<H1><b> This is The Documentation For The Class 'YoutubeObject' </b></H1>

<i>Last updated: 2 December 2023 </i><br>
<i>App version: 1 </i>

***

<H2><b>Some Information About The Class</b></H2>

* The Code can be found [here](https://github.com/Asher-Ul-Haque/Purrfect-Tube-Downloader/blob/main/Backend/youtube_stream.py)

* This needs the following libraries-
  1. os

* Please note that this was not optimised for general use but for this app. Although optimisation for general use shouldn't take more than 5 minutes of coding.

***

<H2><b>The __init__ Method</b></H2>

* It takes into the following parameters when initialised:
  1. stream: this is the stream to be downloaded.
  2. downloadPath: this is where the stream is to be downloaded

***

<H2><b>Other Class Attributes and Methods</b></H2>

* Here are the other attributes-
  1. title: this is the title of the video
  2. codecs: this is a list of the codecs for the stream
  3. resolution: this is the resolution of the stream
  4. fps: this is the fps of the stream
  5. filesize: this is the filesize of the stream in bytes
  6. url: this is the URL of the stream
  7. mime_type: Multipurpose Internet Mail Extensions. This is to determine the extension of the 
     stream
  8. type: This is whether the stream has audio, video or both

* Here are the other methods-
  1. download: this downloads the stream in the output path. By hard coding this does not skip a existing file of the same name, and gives it a maximum of 3 tries
  2. cancelDownload: there is no way to cancel the download once it has begun except by closing the app entirely. What we will do instead is use the os module to delete the file by force.
  3. getStream: returns the stream
  4. getTitle: returns the title of the video
  5. getCodecs: returns a list of the codecs of the stream
  6. getFps: returns the fps of a string
  7. getFilesize: returns the size of the stream in bytes
  8. getUrl: returns the URL of the stream
  9. getItag: returns the itag of the stream. Itag is used to find the stream in a list of streams.
  10. getMime_type: returns the mime_type of the stream
  11. getAbr: returns the audio bit rate of the stream
  12. getType: returns the type of the stream
  13. getFilesize: returns the size of the file in bytes
  14. getDownloadPath: returns the path of the download file
  15. getDisplayableSize: returns the size of the stream in a GUI-friendly format. If the value 
      is very big, the units will switch from bytes to kilobytes and all the way to gigabytes.
  16. getProgress: returns the progress in a percentage format

***

<H2><b>Example Usage</b></H2>

`videoStream = YoutubeStream(video.best, downloadDirectory).download()`