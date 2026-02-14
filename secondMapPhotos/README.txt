WHY "IMAGE COULD NOT BE LOADED"?

The snow memory collectibles load photos from this folder. Right now there are no image files here, so the app shows a placeholder.

TO FIX — add your photos here:

1. Put your image files in this folder:
   my-app/public/secondMapPhotos/

   Examples: 1.jpeg, 2.jpeg, winter1.jpg, etc.

2. To set the text (caption) for each photo, edit captions.json in this folder:

   my-app/public/secondMapPhotos/captions.json

   Format: { "filename.jpeg": "Your caption here", ... }
   Add or edit the string for each file; use "" for no caption.
   The API loads this file and returns each photo with its text.

After adding files and updating the list, collect a memory again — the photo will display.
