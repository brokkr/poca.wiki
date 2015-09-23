# Testing
Before hitting 0.2 I want to make sure that mutagen is working correctly. For any id3 issues we need to 
* be able to handle most use cases
* catch/ignore any outlier errors. 
* commuicate problems to the user

## Mutagen
* ~~Test that non-mp3 files don't throw errors, regardless of metadata settings (linux voice has an ogg-podcast)~~ Ogg files download and are not harmed regardless of metadata settings
* Test that creation of id3 headers work properly
* On mp3s without original headers, do the created id3 headers respect version and encoding settings? And can we override the initial title?
* Do all encodings/version combos work? What happens when incompatible ones are used?
* What happens when we try to save non-2.3 frames to 2.3?
* What happens when we try to add frames not in the dictionary?
* How about unicode? 
    * Is the configuration file prepared for accepting unicode overrides?
    * Do any podcasts v2.3/v2.4 use unicode? Can I get hold of something in hebrew or chinese or arabic to test what they use and what happens when we add/alter frames?
    * Alternatively: Import poco, manually set the overrides and settings and use the function on a random mp3.
    * What happens when unicode characters are used in a non-unicode encoding?




