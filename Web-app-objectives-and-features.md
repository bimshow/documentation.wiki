
# Objective

Let a user share / show an architectural project through the cloud

# Features and status 

## icon meaning
✔️ done and validated
🚧 in progress
🐞 implemented but bug
💡 idea for future
❓ status unknown

## General

<details>
 <summary>🚧 FR/EN translation</summary>
</details>
<details>
 <summary>✔️ choose language</summary>
</details>
<details>
 <summary>❓ cookies</summary>
</details>
<details>
 <summary>✔️ personal menu</summary>
 
 * link to account app
 * link to project list
 * logout, redirecting to login
</details>
<details>
 <summary>❓ help for each object / interaction</summary>
</details>
<details>
 <summary>✔️ log as guest for direct link to project</summary>
</details>

## Project List Interface

<details>
 <summary>list by type</summary>

  * owned
  * public
  * shared with me
</details>

<details>
 <summary>launch project loading</summary>

</details>

<details>
 <summary>create project</summary>

  * name
  * file type
   * ifc
   * collada (experimental)
  * upload local file
</details>

<details>
 <summary>delete project</summary>

</details>

<details>
 <summary>update file project</summary>

</details>

<details>
 <summary>share project</summary>

  * by URL
  * user ID
  * public (everyone can see it from outside)

</details>

<details>
 <summary>display project details</summary>

</details>

## Project loading Features

<details>
 <summary> ❓ splash screen</summary>

 * picture
 * tips
 * progress

</details>

## Loaded Project Features

### Tools
<details>
 <summary> ❓ Toolbar</summary>

 * note
  * link to object / free
  * text
  * type
   * problem
   * ok
  * comments with user ID
 * geolocation
 * transparent mode
 * clipping plane
 * measure mode

</details>

<details>
 <summary> ❓ Navigation Bar</summary>

 * fullscreen
 * game mode
  * free navigation keyboard/mouse
  * display zone name
  * ❓ collision
  * 💡 fix height from detected floor
  * 💡 stabilize view
 * zoom+ / zoom -
 * recenter
 * North orientation

</details>

<details>
 <summary> ❓ Editor Bar (only in editor mode) </summary>

 * IFC tree
   * search/filter
   * display/hide element
   * select object
 * layers
   * display/hide
 * zones
   * search/filter
   * display/hide
   * color
 * notes
   * create
     * free
     * attached to object
 * 2D images
   * upload local image
     * pdf
     * jpg
     * png
  * details
     * scale
     * latitude 
     * longitude
     * display/hide
     * opacity
     * height/width link
     * orientation : vertical/horizontal
     * 💡 replace image
     * [[account| account]]
 * labels
  * create from selected object details
  * list
   * display/hide
   * title
   * text
   * offset x/y/z
   * color
   * photo
   * always show text
  * delete
 * photosphere
  * create/edit
   * name
   * show always / or clic on it to move the user inside
   * position x/y/z
   * radius
   * opacity
   * display/hide
  * delete
  * 🐞 can't take photo inside
 * materials ( each object has a material created by the app, because not in the IFC)
  * new/del/edit config
  * load config
  * for a config
   * material list
    * name
    * texture : set/del
    * color
    * opacity
    * scale
 * photo
  * take
   * save current config for association
  * display preview
  *  delete
 * gallery
  * list
  * select photo to load it
  * replace photo by the current config / location
  
</details>

### Modes (display toolbars and/or features)

<details>
 <summary> default</summary>

 * display navigation bar
 * display toolbars

</details>

<details>
 <summary> presentation</summary>

 * display 'Edit view'

</details>

<details>
 <summary> Editor</summary>

 * display Editor bar

</details>


<details>
 <summary> Project List</summary>

 * display project list features

</details>

### interfaces

<details>
 <summary> Edit view</summary>

 * create view
  * name
 * edit
  * set as default view
  * color header
  * set style
   * style1 (all buttons visible)
   * single title (carousel)
  * add button
   * from image
   * from note
   * manually
   * edit
    * title
    * tooltiptext
    * color text
    * color background
    * onclick action
     * load photo
     * do nothing
     * load note
     * select object
      * GUID
     * download
      * url
     * toggle view gallery
     * Download IFC
     * Download DAE
   * create child button
  * modify button order

</details>

<details>
 <summary> Selected object details</summary>

 * layer
 * texture
 * material
 * associated notes

</details>

<details>
 <summary> Gallery</summary>

 * list photo
   * 🐞 no refresh for new photo with gallery open
 * select photo
  * move user to the spot with associated config 
  * refresh photo
  * details

</details>