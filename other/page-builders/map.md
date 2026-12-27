---
description: >-
  Put a map with pins on any page, with Google Maps or OpenStreetMap, in the
  colors of your site.
---

# Map

The **Map** block shows a place, or as many as you like, on a map in your page. Each pin can open a popup with a title, a text and a link.

<figure><img src="../../.gitbook/assets/map-block.png" alt="A gray map of Berlin with four blue pins, a popup over one of them that reads Checkpoint Charlie, A border crossing until 1990, and the zoom buttons in the corner"><figcaption><p>A map with four pins</p></figcaption></figure>

### Add a map

1. Edit a page, click the **+** button and add **Map** from the **Kalium** category.
2. Type an address, press Enter and click the place in the list.
3. To add another pin, click **Add Pin** on the toolbar and search again, or click the spot on the map.
4. Save the page.

Coordinates such as `52.5163, 13.3777` work in place of an address, and so does a link copied from Google Maps, OpenStreetMap, Apple Maps or Bing Maps. A short `maps.app.goo.gl` link doesn't hold the place: open it in your browser and copy the address you get there.

**Skip** starts with a map of the world, without a pin.

<figure><img src="../../.gitbook/assets/map-pins.png" alt="A map of Berlin in the editor with three pins and the second one picked, the toolbar with Add Pin and Use This View, and the Pins panel with the place, title, description and link of Museum Island"><figcaption><p>Edit the pins on the map itself</p></figcaption></figure>

### Choose Google Maps or OpenStreetMap

Pick the **Provider** in the **Map** panel. You can change it at any time. Options the other one doesn't have are hidden and come back when you switch back.

| | OpenStreetMap | Google Maps with a key | Google Maps without a key |
| --- | --- | --- | --- |
| Pins | Any number, in your design | Any number, in your design | One, in Google's design |
| Popups | Yes | Yes | No |
| Styles and colors | Yes | Yes | **Grayscale** only |
| **Map Type** | Road | **Road**, **Satellite**, **Hybrid**, **Terrain** | **Road**, **Satellite** |
| Rotate and tilt | Yes | No | No |
| Street View | No | Yes | No |

A new block starts with Google Maps when your site has a key, and with OpenStreetMap when it has none. The key goes in **Kalium** -> **Settings** -> **Integrations**. See [Integrations](../integrations.md).

Without a key, a map with several pins shows the first one. The **Pins** panel then offers **Add a Key** and **Switch to OpenStreetMap**.

### Edit the pins

The **Pins** panel lists them. Click one to open its fields, or click it on the map. Drag a row by its handle to sort, and use its buttons to duplicate or remove the pin. To move a pin, drag it on the map.

* **Place**: an address, coordinates or a link.
* **Title**, **Description** and **Link**: what the popup shows. A pin with none of them has no popup.
* **Open at Start**: the popup is open when the map loads. One pin can have it.
* **Own Design**: a look of its own for this pin.

Google Maps without a key can't take clicks in the editor. **Pick on Map** opens a window with a map that can.

The look of all pins is on the **Styles** tab, in the **Pins** panel. **Design** is **Pin**, with a **Color** and an **Icon**, or **Image**, with a **Width**. The bottom of the image stands on the place. With **Drop Animation**, on by default, pins fall into place when the map loads.

### Choose what the map shows

In the **View** panel, **Start With** is **Fit to Pins** or **Custom**. **Fit to Pins**, the default, keeps every pin in view, and **Zoom** is for a map with one pin or none.

For a view of your own:

1. Set **Start With** to **Custom**.
2. Drag and zoom the map in the page. On OpenStreetMap, drag with the right mouse button to rotate and tilt it.
3. Click **Use This View** on the toolbar.

Nothing is saved until you click it.

### Style the map

On the **Styles** tab, **Map Style** has a picture of each look: **Default**, which is the provider's own, **Silver**, **Sand**, **Meadow**, **Slate**, **Midnight** and **Theme Colors**, which follows your site's colors.

<figure><img src="../../.gitbook/assets/map-styles.png" alt="The Map Style panel with the pictures of Default, Silver, Sand, Meadow, Slate, Midnight, Theme Colors, Custom and Code, and the Pins panel with Design, Color, Icon and Drop Animation" width="279"><figcaption><p>Map -> Styles</p></figcaption></figure>

* **Custom** starts from the look you had. The **Map Colors** panel then sets the color of the land, water, parks, roads, buildings, borders and labels, and switches **Labels**, **Places of Interest** and **Transit** on or off.
* **Code** takes a style made elsewhere. For Google Maps, paste the JSON of a style from [Snazzy Maps](https://snazzymaps.com/). For OpenStreetMap, paste the address of a MapLibre style, or its JSON. Each provider keeps its own code.

**Height**, in the **Dimensions** panel, is 400 pixels until you change it, and can differ per device. The block also has a border, a radius, a shadow and a margin, and can be as wide as the screen.

### Choose how visitors use it

The **Controls** panel holds the buttons on the map: **Zoom Buttons**, on by default, **Full Screen Button** and **Scale**, **Rotate and Tilt** for OpenStreetMap, and **Map Type Button** and **Street View** for Google Maps with a key.

**Scroll Zoom** is off by default, so the page scrolls past the map and Ctrl or ⌘ with the wheel zooms it. On a touch screen, one finger scrolls the page and two move the map.

Visitors whose browser can't draw the map get a list of your pins, each with an **Open in Maps** link. Screen readers read the same list.

### What a map contacts

A map loads from an outside service, which receives the visitor's IP address. Name the service in your privacy policy.

| Map | Service |
| --- | --- |
| OpenStreetMap | OpenFreeMap (`tiles.openfreemap.org`), or the provider of your **OpenStreetMap Style URL** |
| Google Maps, with or without a key | Google |

The map loads when it comes near the screen. Set **Load** in the **Map** panel to **On Click**, and visitors see a button with the service's name first. Nothing is requested from the service before they click it.

Searching an address in the editor also uses a service: Google, when your key has the Geocoding API, and otherwise Photon (`photon.komoot.io`). Your site sends Photon the text you search. Visitors never contact it.

### For developers

`kalium_map()` prints a map from a template. It's pluggable:

```php
kalium_map( [
	'provider' => 'openstreetmap',
	'style'    => 'silver',
	'pins'     => [
		[
			'lat'   => 52.5163,
			'lng'   => 13.3777,
			'title' => 'Brandenburg Gate',
		],
	],
] );
```

To hold every map until a visitor accepts cookies, return `click` from the `kalium_map_load` filter, and load the maps when your consent plugin says so:

```php
add_filter( 'kalium_map_load', function () {
	return 'click';
} );
```

```js
window.kaliumMaps?.load();
```

`kalium_map_styles` filters the styles, and `kalium_map_providers` the providers.
