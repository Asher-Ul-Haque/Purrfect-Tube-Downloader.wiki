<H1><b> This is The Documentation For The Class 'YoutubeObject' </b></H1>

<i>Last updated: 2 December 2023 </i><br>
<i>App version: 1 </i>

***

<H2><b>Some Information About The Class</b></H2>

* The Code can be found [here](https://github.com/Asher-Ul-Haque/Purrfect-Tube-Downloader/blob/main/Backend/youtube_object.py)

* This needs the following libraries-
  1. YouTube from [pytube](https://pytube.io/en/latest/)
  2. requests
  3. os

* This was used as a helper class (I don't know the proper term) for class [YoutubeStream](https://github.com/Asher-Ul-Haque/Purrfect-Tube-Downloader/wiki/_new).

* Please note that this was not optimised for general use but for this app. Although optimisation for general use shouldn't take more than 5 minutes of coding.

***

<H2><b>The __init__ Method</b></H2>

* It takes into the following parameters when initialised:
  1. url: this to take the url of the video.

***

<H2><b>Other Class Attributes and Methods</b></H2>

* Here are the other attributes-
  1. yt: this creates a member of class YouTube
  2. streams: this is a list of all streams available for the video
  3. title: this is the video title
  4. author: this is the name of the video creator
  5. length: this is the duration of the video in seconds
  6. rating: this is the rating of the video. Rating is not the likes of the video
  7. views: this is the number of views on the video
  8. best: this is the best Audio+Video stream by resolution

* Here are the other methods-
  1. getURL: returns video url
  2. getYoutubeObject: returns the object from class YouTube
  3. getStreams: returns a list of all streams for the video
  4. getTitle: returns the title of the video
  5. getAuthor: returns the name of the video creator
  6. getLength: returns the duration of the video in seconds
  7. getRating: returns the rating of the video
  8. getViews: returns the number of views on the video
  9. getThumbnailUrl: returns the url of the thumbnail
  10. downloadThumbnail: downloads the thumbnail of the video in the hardcoded thumbnail 
      directory
  11. getDisplayableTitle: returns a GUI-friendly version of the title
  12. getDisplayableData: returns the creator's name, number of likes and the duration in a GUI-friendly format. If the likes are over 1k, It returns them as 1k, not 1000. Similarly, for millions. If the video is 3 minutes 30 seconds long, it returns them as 3:30 and not as 210s

***

<H2><b>Example Usage</b></H2>

`video = YoutubeObject(url)`
