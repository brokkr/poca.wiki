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

### Unicode
The XML file in a linux/posix is obviously fully capable of handling unicode characters. However writing non-latin1 characters ("新闻") using latin1 encoding results in the following error:

```
Traceback (most recent call last):
  File "/usr/bin/poca", line 62, in <module>
    main(paths_dic, args_ns, sets_dic, subs_list)
  File "/usr/bin/poca", line 53, in main
    poco.files.tag_audio_file(sets_dic, entry_dic, sub_dic)
  File "/usr/lib/python2.7/site-packages/poco/files.py", line 111, in tag_audio_file
    id3tag.save(v1=id3v1, v2_version=id3version)
  File "/usr/lib/python2.7/site-packages/mutagen/id3/__init__.py", line 548, in save
    f, 0, old_size, v2_version, v23_sep, padding)
  File "/usr/lib/python2.7/site-packages/mutagen/id3/__init__.py", line 465, in _prepare_data
    for (key, frame) in frames]
  File "/usr/lib/python2.7/site-packages/mutagen/id3/__init__.py", line 600, in __save_frame
    framedata = frame._writeData()
  File "/usr/lib/python2.7/site-packages/mutagen/id3/_frames.py", line 138, in _writeData
    data.append(writer.write(self, getattr(self, writer.name)))
  File "/usr/lib/python2.7/site-packages/mutagen/id3/_specs.py", line 326, in write
    data.append(self.specs[0].write(frame, v))
  File "/usr/lib/python2.7/site-packages/mutagen/id3/_specs.py", line 297, in write
    return value.encode(enc) + term
UnicodeEncodeError: 'latin-1' codec can't encode characters in position 0-1: ordinal not in range(256)
```
Changing encoding to 'utf8' results in no errors and correct tagging.

### Special problems
* Copy/pasting hebrew characters into poca.xml resulted in weirdness probably due to Hewbrew being written right-to-left.

### Combinations
ID3v2.4
* 2.4/latin1: Works with Mp3Tag and VLC but not Windows OS.
* 2.4/utf8: Works with Mp3Tag. Windows correctly represents all Western characters but not non-western ones (chinese)
* 2.4/utf16: Works with Mp3Tag. Tag appears empty/non-existant in Windows OS.
* 2.4/utf16be: As above.

ID3v2.3
* 2.3/utf16: Works with Mp3Tag AND Windows OS
* 2.3/uttf16be: As above.
* 2.3/utf8: Works with Mp3Tag AND Windows OS ??? Chinese and 'gujarati' characters render correctly despite supposed incompatibility. No errors thrown. Mp3Tag confirms that tag is v2.3. The answer seems to be that Mutagen autocorrects: ["Frames that use UTF-8 as text encoding will be saved as UTF-16 instead."] (http://mutagen.readthedocs.org/en/latest/tutorial.html)
* 2.3/latin1: Throws error like above when using non-latin1 characters. Otherwise works in Mp3Tag and Windows OS.

###
Three options:
* Declare each allowed combo and throw error/notice when illegal combos are used.
* Turn encoding setting into: Unicode yes/no. Explain what happens in comments and docs.
* Do what Mp3Tag does and present 3 choices: 2.3/latin1, 2.3/utf16 and 2.4/utf8

I like the second one best. It's in keeping with removeid3v1 (yes/no) and the odd one out - 2.4/latin1 - is a valid combination (VLC accepts it) even if Windows does not. 

As regards writing non-latin1 characters using latin1 encoding... Use a 'Try' and catch the error. Report problem back to user. See if any changes to original header are saved.