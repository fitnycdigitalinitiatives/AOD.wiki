## YOUTUBE AND GOOGLE DRIVE

The key aspect of the AOD theme is that it pulls in/embeds videos/digital objects from YouTube and Google Drive using the ID numbers in their respective systems. The identifiers are entered into the following custom metadata elements: Identifier.YouTube, Identifier.GoogleDrive, Identifier.GoogleDriveForm. These custom elements need to be added as Item Type elements for 'Moving Images'. The YouTube and GoogleDrive identifiers refer to the video itself, one ID for the streaming video on YouTube and one for the master copy saved in Google Drive. The GoogleDriveForm ID refers to any supplementary materials, such as consent forms, power point presentations, infographics, etc. saved with the master video on Google Drive.

The theme's custom.php file includes several functions that take the ID and create either `<iframe>` code or a URL. For instance, the YouTube ID can be used to generate the necessary html to embed streaming video, or create an image tag for a thumbnail of that video for the site's browse pages. The Google Drive content is only linked and is only accessible by the FIT community. 

## CAROUSEL

The homepage of AOD uses jQuery plugin to create slider carousel of featured videos like something one might find on Netflix. The plugin is called [Owl Carousel](http://www.owlcarousel.owlgraphic.com/index.html). The script is loaded in the header.php and it is called in index.php. A custom function `carousel();` creates the necessary html, pulling in the featured videos and the YouTube thumbnails. 

## RELATED VIDEOS

This simple function `related_items` returns a list of 'related' videos by randomly returning 7 video that are in the same category. At some point, this function could probably be improved by introducing different criteria, i.e. return 2 from the same category, 2 from the same channel, and 2 with the same subject.

## RESPONSIVE DESIGN

The site has been styled to be responsive, so that it conforms to whatever viewport the user has. It was built on top of one of the generic Omeka themes, so there is probably room for improvement. It's a future goal to move it to a frontend framework like [Bootstrap](http://getbootstrap.com/). 

## HOMEPAGE BACKGROUND IMAGE

This image should be periodically swapped out to spruce things, perhaps the background itself can be made to rotate like a slideshow. But that might make things too busy with the carousel beneath.

## ADDTHIS SOCIAL MEDIA

AOD use the [AddThis](https://www.addthis.com/) service to embed buttons to post videos on social media, and keeps analytics on this behavior. Sometimes this javascript script slows down the page a bit. It might be worthwhile to investigate replacing with something else.